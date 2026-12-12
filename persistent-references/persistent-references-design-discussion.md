# Persistent references in Phlex: what should the first DUNE workflow support?

Team pre-read · 11 December 2026 · Discussion draft, not a design decision

Consider a track reconstructed for a spill from hits in several APA data cells. A later algorithm wants to follow the track back to those hits. It needs each reference to name the same hit the track finder used. It also needs the hit collections to be available when it runs. Naming a hit solves the first problem, not the second.

Phlex needs to support relationships like this across data cells. The question for this meeting is where to start: **which relationship does a first DUNE workflow need to follow, and what should a reader be able to do with it after the job writes a file?**

## Why the Art interface does not transfer directly

An Art module can use the event to get products or make a `Ptr`. A Phlex algorithm receives the inputs it registered and returns its outputs; there is no event object to ask for another product. A hit finder must therefore be able to say “the hit I am returning came from this wire” before Phlex has assigned the new hit collection its identity.

A Phlex data cell groups products logically; it does not keep them all in memory. Experiments define the hierarchy, so `APA 0` in one spill is not `APA 0` in another. Even with the right address, a spill-level algorithm could ask for an APA's hits before they are ready or after they have been released. Deciding when to run the algorithm and what to keep alive is the framework's job.

Experiments also own their physics types. A hit need not have the same representation in C++, in another language, and on disk. The reference must identify the hit independently of its memory or ROOT layout. If a translation reorders the collection, it must preserve the correspondence: “the fourth hit” is no longer sufficient.

## The proposed division of responsibility

The current proposal makes three working choices. They let us test a design; they are not a commitment to a particular interface or file format.

- **The producer describes the relationship.** The hit finder returns its hits and a separate wire–hit association, optionally with a match quality for each pair. It names the input wire and the hit it is returning; Phlex completes the new hit's reference when it receives the output. A later producer can pass on the same reference without changing which hit it names. This does not require adding a framework member to the experiment's `Hit` type.
- **The framework delivers the targets.** A consumer declares which products its associations may refer to. Phlex waits for them, resolves the references, and keeps the products alive while the algorithm runs. The algorithm can copy a result or forward a reference; it cannot count on a pointer to a hit remaining usable after it returns.
- **The writer must check what it writes.** An association may go straight to output without any algorithm following it. The proposal therefore requires validation of every reference before writing, not just of references someone happened to follow. That is a requirement for the persistence work, not an existing guarantee. A hit being present now also does not tell us where a reader will find it later.

### What an algorithm author would write

This same-cell example uses the experimental C++ API. Assume `wire`, `hit`, `reconstruct_hit`, and `record_pair` are experiment code. The producer returns two products: the new hits and the wire–hit pairs.

```cpp
namespace px = phlex::experimental;
using wire_hits_t = px::association<wire, hit>;

auto find_hits(phlex::handle<std::vector<wire>> wires)
  -> std::tuple<std::vector<hit>, wire_hits_t>
{
  std::vector<hit> hits;
  wire_hits_t pairs;
  for (std::size_t i = 0; i < wires->size(); ++i) {
    hits.push_back(reconstruct_hit((*wires)[i]));
    pairs.add(px::ref_to(wires, i), px::local<hit>(hits.size() - 1));
  }
  return {std::move(hits), std::move(pairs)};
}

void inspect_hits(px::resolved_association<wire, hit> const& pairs)
{
  for (auto const& pair : pairs) {
    record_pair(*pair.left, *pair.right);
  }
}
```

`ref_to` names a wire in the input collection; `local` names the hit just appended to the output collection. Phlex fills in the new collection's identity when the producer returns. In this example, the producer registers its outputs as `hits` and `wire_hits`; the consumer declares the association and the two collections it points to:

```cpp
g.observe("inspect_hits", inspect_hits, phlex::concurrency::serial)
  .input_family(phlex::resolve<wire_hits_t>(
    {.creator = "find_hits", .layer = "event", .suffix = "wire_hits"},
    {.creator = "input", .layer = "event", .suffix = "wires"},
    {.creator = "find_hits", .layer = "event", .suffix = "hits"}));
```

The consumer uses ordinary `wire` and `hit` objects during its call; the pointers do not keep those objects alive afterward. This example shows creation and use in memory, not writing to disk. The [prototype graph test](https://github.com/Framework-R-D/phlex/blob/aa1d4651bf1988d952167e78dfa29d35f158f3a5/test/resolved_association_test.cpp#L175-L255) shows the full setup, including forwarding the association to another algorithm.

## What we have learned, and what remains to prove

The first draft proposed finding targets through a global registry and generating storage descriptions up front. A registry could say *where* to look, but not *when* a collection was ready or how long it would survive. The revised proposal instead uses the dependencies the scheduler already knows about. It gives each reference an explicit identity within one logical job, so forwarding it from a different cell cannot change its meaning. Starting with separate association products also lets us test storage before deciding whether references embedded in user types need special tooling.

**What works in memory:** the prototype can produce an association, forward it, and deliver both ends of every pair to a consumer when each side names one declared product in the same cell or an ancestor. Several associations can share a collection. That is different from *one* track–hit association whose hits are spread across several descendant APAs: the prototype does not gather those collections. Nor has it written and read back the new associations.

**What comes next:** write a wire–hit association through FORM, Phlex's persistence layer, and read it in a fresh process. The reader should recover the original wires, hits and pairings, including any match qualities. The experiment should also show what happens when a target is missing or an older file is read. If the first DUNE workflow needs hits from several APAs, it needs a separate scheduling test: does the consumer run once all the required hits are ready, with none released too soon?

**What finishing the plan buys us:** a tested storage path for a defined set of associations, time and memory measurements to guide the runtime design, and agreement on what producers, consumers and storage can rely on. That would be a design we can implement for the chosen scope, not yet a supported feature. For release we would also need reviewed, integrated code and a real reconstruction chain that reproduces the expected physics output after write/read, with documented limits and useful errors when those limits are exceeded.

## Decisions to take from the meeting

1. **Choose one producer and one consumer.** Which relationship must they exchange? For a track and its hits, the answer changes if the hits come from several collections, even within one APA, or from several APAs. Does the consumer need every pair, or only some?
2. **Choose what a written association promises.** Suppose we select the track and its associations for output but leave out the hit collection. Must the write fail, or may a reader rely on a named input dataset? Separately, must a user be able to inspect the saved fields in bare ROOT, or actually follow the track to its hits there? Reading through FORM, inspecting fields, and navigating in bare ROOT are three different tests.
3. **Choose the release test.** Name a reconstruction sample, the result that should agree before and after writing, and a realistic number of associations on which to measure time and memory. Identify which file formats and older files the first release must read.

## Optional reading

- **Requirements:** the [retreat decision](https://github.com/orgs/Framework-R-D/discussions/520), the [spill-to-APA use case](https://github.com/Framework-R-D/phlex/issues/75), and the [exploration of framework-independent inputs](https://github.com/Framework-R-D/phlex/issues/74). The [data-organization chapter](https://github.com/Framework-R-D/phlex-design/blob/2742bd70a1274a9395e1c669076e1ee14809aa44/doc/ch_conceptual_design/data_organization.rst) explains cell hierarchies and product lifetimes; the [DUNE bare-ROOT discussion](https://github.com/Framework-R-D/phlex-design/blob/2742bd70a1274a9395e1c669076e1ee14809aa44/dune-req-009-issues.md) distinguishes inspecting data from navigating relationships.
- **Design history and plan:** the upstream [design proposal branch](https://github.com/Framework-R-D/phlex-design/tree/persistent-refs-proposal/persistent-references) and [design PR #80](https://github.com/Framework-R-D/phlex-design/pull/80) collect the early alternatives and the revised proposal. The [working plan](README.md#8-next-design-and-prototyping-gates) calls its evidence checkpoints *gates*: Gate 1 agreed what to test, Gate 2 tested the bounded in-memory case, and Gate 3 is the proposed file experiment.
- **Implementation evidence:** the companion Phlex branch is [`persistent-refs-implementation`](https://github.com/Framework-R-D/phlex/tree/persistent-refs-implementation). The [graph tests](https://github.com/Framework-R-D/phlex/blob/aa1d4651bf1988d952167e78dfa29d35f158f3a5/test/resolved_association_test.cpp) and [Gate 2 evidence record](gate-2-runtime-evidence-2026-11-30.md) document the examples, failure cases, exclusions and test results. The [December 11 checkpoint](README.md#2026-12-11--implementation-branch-published-team-discussion-pending) identifies the tested revision and distinguishes the PR changes included in the prototype from the standalone PRs' status on `main`.
