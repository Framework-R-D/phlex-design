# Persistent references in Phlex: what the wire–hit round-trip proved

Team discussion follow-up · 19 December 2026 · Prototype evidence, not an adopted design

The dashed file path in [Figure 1 of the December pre-read](persistent-references-design-discussion.md#what-an-algorithm-author-would-write) now works: a fresh job read back the same 18,783 wire–hit pairs that the Gauss hit finder wrote, without rerunning reconstruction.
The useful result is not just that the pairs survived: a job that had only the hits could follow the hit end, while a job supplied with the *wrong* wires failed rather than silently following them.
**The decision now is whether this is the right contract for a first DUNE workflow, and what evidence would justify supporting it.**

## What we decided to test

1. **Use the Gauss hit finder as the first producer; prove the relationship in both designs 0 and 5.**
   The team chose the example on December 14; the design lead specified the two variants the next day.
   Design 0 runs one transform on a spill's wires and returns the spill's hits.
   Design 5 unfolds a spill into regions of interest (ROIs), finds hits per ROI, then folds those hit collections into one spill collection.
   A reference that works before that fold can still point to the wrong collection afterward; that is why we needed both designs.
2. **Start with one collection per side, in the same cell or an ancestor.**
   Defer the spill track whose hits span several descendant APA cells, or targets spread across siblings.
   Design 5 tests an ROI using its spill's wires and a fold publishing new spill products; it does *not* test a later consumer gathering arbitrary ROI products.
3. **Permit a file to contain an association without its targets.**
   Unlike either write policy in Figure 3 of the pre-read, the writer need not reject the file or name an external dataset that promises to supply the missing product.
   The identities and any per-pair payload, such as a match quality, must remain readable even if a link cannot be followed (the meeting's *Candidate C*).
   Following a link when another configured input supplies its target, and reading the payload with ROOT alone, were subsequent design-lead refinements.

The [discussion record](README.md#2026-12-14--team-discussion-step-zero-and-the-written-association-contract) distinguishes those outcomes from the [December 15 working choices](step-zero-contract-2026-12-15.md#6-recorded-decisions).
The pre-read's third question, a release test, remained open: the five spills and art reference files became the prototype's correctness check, not a DUNE release benchmark.

## From the pre-read sketch to a working interface

The [ten-step work order](step-zero-contract-2026-12-15.md#9-proposed-order-of-work) was a feasibility test: could an algorithm name an element it was about to return, and could another job later recover *that element*, without putting framework pointers in the experiment's `Wire` or `Hit` classes?

- **1–3: Create, write and read a pair.** `ref_to(handle, i)` checks bounds; Phlex binds local output indices.
  FORM writes left and right index columns, an optional payload column and a target description, without needing a ROOT dictionary for each association type.
  On read it must advertise the logical creator named by the reference, not the physical writer that stored the product.
- **4–6: Resolve only the requested side and reject impostors.** A producing-job stamp and target size distinguish the right collection from a same-named rerun; an unchanged copy retains its origin.
  A [separate weighted test](https://github.com/Framework-R-D/phlex/blob/395203d872cb791160c6c6116626fac7a19de347/test/form/root_association_payload.cpp) read all seven weights with ROOT alone, without wires or Phlex/FORM libraries.
- **7–8: Bind the real producers' outputs.** Design 0 preserves each hit's original wire index through parallel processing.
  Design 5 forwards the wire reference but creates a **new** local reference to the hit's position in the folded output; Phlex binds it once the final collection exists.
- **9–10: Check the storage boundary.** The file cases pass on both TTree and RNTuple.
  The [migration note](https://github.com/Framework-R-D/phlex/blob/395203d872cb791160c6c6116626fac7a19de347/form/README.md#experimental-association-compatibility) distinguishes the association layout from the payload type: no migration is promised for the unpublished layout or a changed payload type.
  The pre-1.0 cross-check with `main` covers ordinary products, not old association files.

The pre-read's producer pattern still works: `ref_to(wires, i)` names an input, and `local<Hit>(j)` (spelled `ref<Hit>::local(j)` in the example) names an output not yet published.
The two-sided `resolve<Assoc>(pairs, wires, hits)` still gives the consumer borrowed objects for the duration of the call.
The [hit-only reader](https://github.com/Framework-R-D/phlex-examples/blob/858af4c1e01f6e8eaa663d973d722d5997779197/migration/gauss_hit_finder/register_wire_hit_form.cpp#L118-L139) instead registers `resolve<Assoc, association_side::right>(pairs, hits)`: the view retains both identities but has **no wire pointer**.
FORM needs the concrete association type registered for readback and the collection types stated on resolved target selectors; the pre-read's in-memory sketch did not show that setup.

The substantive departure is **when validity is checked**.
Phlex checks indices when minting and binding; FORM refuses unbound, whole-product or mixed-collection endpoints rather than fetching omitted targets at write time.
The resolver checks identity, origin, size and bounds on the sides requested before calling the algorithm.
A bare forwarded token is not proof of origin; forwarding the bound reference preserves its guard.
This split is what allows a writer to omit wires without promising that any later wire collection will do.

## The end-to-end test, and what changed from `main`

In [`phlex-examples` upstream `main` at `5288cf04`](https://github.com/Framework-R-D/phlex-examples/tree/5288cf044662246ba27b096eb4c97e2ca1ceb29b/migration/gauss_hit_finder), both designs already reconstruct hits and compare sorted output with art; neither returns a wire–hit association.
The [prototype example](https://github.com/Framework-R-D/phlex-examples/tree/858af4c1e01f6e8eaa663d973d722d5997779197/migration/gauss_hit_finder) branched from `02bfe6d8`; upstream's intervening header and naming changes are not part of the association experiment.
The prototype preserves the physics check and adds a second product and a consumer that checks which wire each hit came from.
In design 0 the registration takes a wire handle and pairs each retained wire index with its final hit index; the Gaussian fit itself does not need to know about references.
In design 5 the [fold](https://github.com/Framework-R-D/phlex-examples/blob/858af4c1e01f6e8eaa663d973d722d5997779197/migration/gauss_hit_finder/register_fold.cpp#L19-L35) consumes the per-ROI association as an ordinary input, not a resolved view.
Forwarding the ROI hit token unchanged would name the old hit, even if the new spill hit had identical values.

For the last test, [Phlex made its FORM registration headers available to downstream modules](https://github.com/Framework-R-D/phlex/commit/395203d872cb791160c6c6116626fac7a19de347).
The example supplied ROOT dictionaries for the real wire and hit collections, including sparse waveform ranges and geometry IDs, registered the collections and their association, and gave stored products explicit suffixes so the reader could select the folded rather than the per-ROI outputs.
No new association format or runtime change was needed for this last test.

A writer ran reconstruction on five spills and recorded its pair identities and guards (origin and size); separate reader processes ran **without reconstruction or the original wire inputs**.
Parallel reconstruction need not order hits the same way twice, so the [test](https://github.com/Framework-R-D/phlex-examples/blob/858af4c1e01f6e8eaa663d973d722d5997779197/migration/gauss_hit_finder/verify_wire_hit_form.cmake) compared identities with the **same writer run** and sorted hit content with the independent art references.

| Reader inputs | Required and observed result, for both designs on both backends |
| --- | --- |
| Complete file, or hits/association and wires in separate files from the same job | All 18,783 pairs matched, with one pair per hit and matching wire and hit channels; all five sorted hit outputs and the serialized wire waveforms matched byte-for-byte on Linux. |
| Hits and association, no wires | An unresolved read recovered both identities; a hit-only read reproduced the five art outputs; declaring the missing wire side failed at graph construction. |
| Hits and association plus same-named, same-sized wires from another job | The origin mismatch was diagnosed before the resolved consumer ran. |

The suites passed **207/207** in Phlex and **69/69** in the examples, including 32 real-type cases.
The real wire–hit association was **payload-free**; the ROOT-only payload result came from the separate weighted fixture, not from reading real wire–hit links with ROOT alone.

## Decisions for the next session

The [design plan](README.md#8-next-design-and-prototyping-gates) separates agreeing on behavior from choosing a production implementation.
Gates 1–2 established the bounded in-memory contract; Gate 3 now has the fresh-process evidence that was missing at the last meeting.
The following judgments, not another backend demonstration, determine what happens next:

1. **What should become a supported contract?**
   Ratify or amend the staged validation and registration-time choice of sides: a missing *declared* product fails, an *undeclared* side stays an identity, and matching name and size do not establish origin.
   Decide whether a readable ROOT payload is enough, or whether users actually need link navigation in bare ROOT, whole-product references on disk, row selection, or a migration guarantee.
   The recommendation is to adopt the observable behavior for the bounded case, without freezing the column layout or C++ spellings; ask an experiment author whether explicit target-type registration is an acceptable cost.
2. **Which DUNE workflow defines success?**
   Name a producer, consumer, sample, expected physics result and tolerance, realistic pair multiplicity, and time and memory budgets.
   Use those to measure resolution and product retention and choose the candidate implementation (Gate 4); five spills establish correctness, not cost at scale.
   If the chosen workflow needs a spill track to reach hits in several APAs, commission the separate Gate 5 design for when all targets are ready and how long they must live; an identity is not a scheduling policy.
3. **What must an experiment or a Python author be able to express?**
   Ask Wim and a workflow author for one concrete Python consumer: are arrays of indices and payloads sufficient, or does it need typed endpoints and a lifetime guarantee?
   Likewise, identify a real product that needs *embedded* references before commissioning adapters or a schema language; the demonstrated separate association required neither a change to the physics types nor a new language.

Leave the meeting with a recorded contract, a named workflow and benchmark owner, and a decision on which additional use cases block the first release.
Only then promote the agreed algorithm, scheduler and storage guarantees into the design document and review the corresponding implementation for integration.
The published prototype branches are evidence for those decisions, not a supported feature on `main`.
