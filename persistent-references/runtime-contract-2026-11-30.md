# Persistent References: Gate 1 Runtime Contract

Status: **working contract and bounded next-prototype scope accepted by the user on 2026-11-30**. [README gate 1](README.md#8-next-design-and-prototyping-gates) is complete for this working scope, not normative team adoption. The recorded choices are in Section 6. The next runtime experiment uses one target product per side, all rows/both endpoints, and same-cell/ancestor-cell inputs, with D18 routing correction required. No gate 2 implementation, publication or promotion is authorized by that scope decision.

## 1. Checkpoint and evidence boundary

The durable workspace is `/Users/greenc/work/cet-is/sources/phlex/worktrees/persistent-references-2026-11-30/`, with sibling `phlex` and `phlex-design` worktrees. Both use branch `persistent-references-runtime-contract-2026-11-30`, without upstream tracking. The framework starts at prototype commit `219e0b48b2137844c8c993993df0f1dae576be32`; the design starts at `648da6dc1eb63bd828f71a2219e93c5f8ba80f3a`. The original framework checkout remains on `main`, and the original design checkout's unrelated `AGENTS.md` modification is untouched.

The framework worktree deliberately preserves the validation prototype, not current `main`: their common base is `ce771e1dbe4afdede2f01c48d5d8fd868189f7dd`, and the checked original `main` at `09e6cd48` has 133 commits absent from the prototype. Integration with newer framework work needs its own review before implementation; no merge or rebase was performed here.

Framework claims below refer to the paired worktree at `219e0b48`. Source and tests were inspected; the October 137/137 CTest result and pre-D16 81.7% coverage are historical, not new verification. This gate changes documentation only. The main coordinator is GPT 6.1-Sol/high; the refreshed routing policy permits it, but does not supply measured comparative reliability.

The [current proposal](persistent-references-explorations-2026-09-30-result.md) supplies the Option C starting point. The [November review](2026-11-06%20draft%20review%20questions%20report.md) adds important constraints: pre-write validation is incomplete, logical identity need not be physically duplicated in every row, metadata is broader than identity, and three user-visible selectors are not an architectural necessity.

## 2. Representative five-association consumer

### 2.1 Verified motivation

The existing art comparison points to the UBXSec pattern. A pinned source inspection at [ubana commit `d66a7cc`](https://github.com/uboone/ubana/blob/d66a7ccbb3ad502cd895fe584f1cdf7e63eb0d6b/ubana/UBXSec/Modules/UBXSec_module.cc#L545-L557) confirms five queries from one `TPCObject` collection to `FlashMatch`, `Track`, `Shower`, `PFParticle`, and `Vertex`. There are also two `CosmicTag` queries immediately afterward; the example below deliberately selects five, not all queries in the module.

Their indexed use is visible at lines 1157–1159, 1216 and 1294 of that same revision. This is a MicroBooNE migration/ergonomics example, not an adopted DUNE requirement or evidence that one association uses multiple target products on a side. The Phlex types, creators, product suffixes and `spill` layer below are illustrative, not a literal port of the experiment's module or a Phlex-owned physics data model.

### 2.2 Algorithm-facing sketch using the prototype interface

Assume user-defined `tpc_object`, `flash_match`, `track`, `shower`, `pf_particle`, and `vertex` types, and an `object_summary` value type with five counts. This sketch is source-checked against the prototype interfaces, not compiled or graph-tested here.

```cpp
using namespace phlex;
using namespace phlex::experimental;

using object_flashes_t = association<tpc_object, flash_match>;
using object_tracks_t = association<tpc_object, track>;
using object_showers_t = association<tpc_object, shower>;
using object_particles_t = association<tpc_object, pf_particle>;
using object_vertices_t = association<tpc_object, vertex>;

std::vector<object_summary> summarize_objects(
  handle<std::vector<tpc_object>> objects,
  resolved_association<tpc_object, flash_match> const& flashes,
  resolved_association<tpc_object, track> const& tracks,
  resolved_association<tpc_object, shower> const& showers,
  resolved_association<tpc_object, pf_particle> const& particles,
  resolved_association<tpc_object, vertex> const& vertices)
{
  std::vector<object_summary> result;
  result.reserve(objects->size());
  for (std::size_t i = 0; i < objects->size(); ++i) {
    result.push_back({flashes.rights_of(objects, i).size(),
                      tracks.rights_of(objects, i).size(),
                      showers.rights_of(objects, i).size(),
                      particles.rights_of(objects, i).size(),
                      vertices.rights_of(objects, i).size()});
  }
  return result;
}
```

The algorithm receives six parameters. It queries by the containing product's identity and element index; it has no product-store lookup, event object or lazy reference resolver. Real reconstruction algorithms would inspect pointed-to values as well; the counts make this example's value-only output and lifetime boundary explicit.

### 2.3 Registration and dependency accounting

The following is the prototype spelling. Each selector must identify one product instance in its supplied message; broadening a selector is not a grouped-target API.

```cpp
auto const objects = product_selector{
  .creator = "make_objects", .layer = "spill", .suffix = "objects"};
auto const flashes = product_selector{
  .creator = "match_flashes", .layer = "spill", .suffix = "flashes"};
auto const tracks = product_selector{
  .creator = "track_reco", .layer = "spill", .suffix = "tracks"};
auto const showers = product_selector{
  .creator = "shower_reco", .layer = "spill", .suffix = "showers"};
auto const particles = product_selector{
  .creator = "particle_reco", .layer = "spill", .suffix = "particles"};
auto const vertices = product_selector{
  .creator = "vertex_reco", .layer = "spill", .suffix = "vertices"};

g.transform("summarize_objects", summarize_objects, concurrency::unlimited)
  .input_family(
    objects,
    resolve<object_flashes_t>(
      {.creator = "link_objects", .layer = "spill", .suffix = "object_flashes"},
      objects, flashes),
    resolve<object_tracks_t>(
      {.creator = "link_objects", .layer = "spill", .suffix = "object_tracks"},
      objects, tracks),
    resolve<object_showers_t>(
      {.creator = "link_objects", .layer = "spill", .suffix = "object_showers"},
      objects, showers),
    resolve<object_particles_t>(
      {.creator = "link_objects", .layer = "spill", .suffix = "object_particles"},
      objects, particles),
    resolve<object_vertices_t>(
      {.creator = "link_objects", .layer = "spill", .suffix = "object_vertices"},
      objects, vertices))
  .output_product_suffixes("summaries");
```

The five resolved inputs occupy **15 ports**; the ordinary `objects` handle makes **16 ports total**, representing **11 distinct product dependencies** in this sketch: five associations, one shared left target, and five right targets. The prototype repeats the left selector rather than deduplicating its port representation. A helper can reduce author burden, but correct delivery to repeated dependencies is also an implementation requirement.

**Known routing limitation:** the sketch is not presently an executable five-association success case. The ordinary handle port becomes typed, while the five association-left target selectors remain identical and untyped. `port_index_for` uses the first equal selector, and edge construction asks for a receiver by selector rather than occurrence. Thus those repeated left-target deliveries select port 2; ports 5, 8, 11 and 14 do not receive their intended inputs. This is a source-derived execution consequence, not a reproduced graph failure. RT-3 requires occurrence-aware delivery or an equivalent correctly mapped dependency expansion before this case can pass. Selector deduplication is therefore not merely an ergonomic optimization.

For the accepted bounded experiment, all rows and both endpoints must be resolved before `summarize_objects` starts. Even an empty association still has its declared target dependencies in this implementation. A later row selection inside the algorithm is **not** selective pre-dispatch resolution: it cannot avoid resolving the other rows or their errors.

## 3. One association, two same-cell target products

Use one `association<wire, hit, double>` in cell `spill/7`, with a single left `wires` product and two compatible right products, `input:hits_a` and `input:hits_b`, in stage `reco`. Producer inputs are handles to all three products. The producer mints each right reference from the appropriate handle; it does not fabricate tokens.

| Row | Left element | Right product | Right element | Right value | Payload |
| --- | --- | --- | --- | --- | --- |
| 0 | `wires[0]` | `input:hits_a` | `0` | `101` | `0.25` |
| 1 | `wires[0]` | `input:hits_b` | `0` | `202` | `0.75` |

The expected result is two distinct right identities and values for one left element, with payloads preserved. Equal element indices do not make the references equal. Add a case with distinct creators and stores in the same cell: a cell coordinate alone is not a sufficient lookup key.

The model can store these rows. The current resolver cannot consume them together: it has one right `resolution_target` per invocation and rejects the other product's token. A selector matching both products in one store fails `unique_match`; it does not collect both. Registering two separate associations would be a workaround, not satisfaction of this example's contract.

This positive multi-target case is deferred by the accepted bounded-first choice. Before extending a later prototype to support it, specify a finite target-family declaration that the framework expands or groups internally. All eligible targets must be ready and retained before dispatch, with a resolver-private index keyed by full cell coordinate and product locator, exact representation checks, deterministic missing/ambiguous-target errors, and one consumer invocation per association instance. No process-wide global store or per-target user-visible port is logically required. This is a proposed extension, not an implemented API.

Keep cross-cell expansion separate. A later fixture should distinguish `run/1/spill/7/apa/0` from `run/1/spill/8/apa/0`, then cover sibling/descendant readiness and completion. The finite same-cell example does not demonstrate gather, dynamic discovery, loading, eviction or cross-job identity.

## 4. Working runtime contracts and deferred extensions

### 4.1 Identity: README D1

Retain the logical identity `element_token{cell_coordinate, product_locator{creator, suffix, stage}, element?}`. The coordinate describes the complete path below the job, not merely the terminal layer and number. An absent element index means a whole-product reference. A repeated ancestor product keeps its original identity; it is not relabeled as a child-cell product.

The accepted identity namespace is **one logical-job hierarchy**. Files or processes referring to that hierarchy must preserve its interpretation; tokens contain no job/data-set discriminator and cannot safely be treated as globally unique across independently produced jobs. Combining such namespaces needs a separately designed discriminator or remapping contract, retained under Stage 5. A shared target table or per-file coordinate table may factor out repeated physical representation, but must reconstruct the same logical token and reject inconsistent rows rather than silently retarget them. Layout choices belong to the FORM spike and measured representation work.

### 4.2 Target scope: README D5

Separate **allowed targets** from **how dependency ports are encoded**. A consumer's registration must identify its logical target families and cell domain sufficiently for the framework to establish availability and lifetime before dispatch. The current three-selector spelling is the bounded one-product-per-side implementation. It is not a proof that grouped or producer-described target scopes are impossible.

The accepted next experiment uses one target product per side per invocation, in the association cell or an ancestor cell. Any expansion to finite multi-product scopes requires the semantics in Section 3 before code. Targets discovered only from runtime association rows additionally need a discovery/retention protocol; metadata by itself cannot recover a product already released.

### 4.3 Selection: README D14 and brief Q9

| Selection dimension | Accepted bounded experiment | Broader contract still to decide |
| --- | --- | --- |
| Which association product | Explicit selector for each input | Grouped registration ergonomics |
| Which endpoints | Both endpoints for every row | Left-only/right-only resolution with a view that cannot dereference the unrequested endpoint |
| Which rows | All rows | A selection available before dispatch, with preserved source-row identity/order and specified treatment of excluded rows |
| Which target products | One instance per side | Finite same-cell multi-product scope, then separately broader cell domains |

The five-association sketch demonstrates association selection and forward navigation. It does not establish that full-association resolution satisfies all DUNE consumers or Q9. Algorithms reading only one endpoint, selected roots, or only payload/identity are legitimate design cases to assess; an endpoint/row filter must specify both what is exposed and which products must be retained.

Recommend keeping whole-association resolution as an explicit bounded mode, not the final meaning of “declare the references required.” Do not introduce a `.left_only()` spelling until its view type, dependencies, validation and forwarding semantics are defined. A row predicate depending on already resolved target values requires a separate computation or an explicitly designed preflight phase; it cannot be assumed to run before those targets are available.

### 4.4 Borrowed access and forwarding

Resolved rows, endpoint pointers, payload pointers, `source()`, and navigation results borrow from the association and target products. The framework must retain all these products throughout the invocation, including any synchronous work completed before return. Copying a handle, view or pointer does not acquire ownership. Deferred work must not outlive the invocation while using these borrowed objects.

The guarantee ends at invocation return; this does not assert that every product is destroyed immediately then. Retaining a pointer is outside the supported contract, and dereferencing it after its referent has been destroyed is undefined behavior. Owning result values and copied `element_token` values can cross the boundary. Returning a new association with copied forwarded tokens and copied payloads is permitted; returning a borrowed resolved view is not.

Forwarding preserves the referenced target's cell, creator, product suffix, stage and element index. It does not change those coordinates to the forwarding algorithm's output identity. Local references name outputs of the minting invocation and receive binding/type/bounds checks before publication. A translator may preserve token identity only when its element correspondence is preserved or an explicit remapping contract exists; equal data-product concepts alone do not guarantee index correspondence.

### 4.5 Validation and the persistence boundary

Distinguish three checks: local output binding, pre-dispatch validation of the consumer's required references, and comprehensive referential-integrity validation before persistence. The prototype implements the first and whole-association form of the second, not the third. `ref_to(handle, index)` does not currently check bounds, and forwarding an aggregate token does not confer trust.

Recommend that all endpoints intended for persistence undergo framework-controlled validation after local binding and before FORM starts the backend write. A validator must be an enforced dependency or integrated write prerequisite, not an unrelated observer. Define whether targets accompany the output, remain accessible in an input data set, or are supported external references; in-memory validity does not settle that policy. Unavailable targets cannot simply be labeled valid.

This all-endpoint persistence check is separate from future selective consumer resolution. Structural validity is not physics correctness. The layout, dictionaries, separately read data, payload evolution and write integration remain to be demonstrated at gate 3/Stage 1; this document does not claim an implementation or settle the external-reference policy.

### 4.6 Identity metadata versus provenance

The prototype exposes endpoint identity through copied tokens and ordinary input identity through handles. Endpoints are pointers, not target handles; general provenance, arbitrary typed metadata, and the concept accessor described in the technical design are not provided by this interface. Payload `D` is pair-specific data, not containing-product metadata.

A later read-only metadata view should identify the containing product and follow the borrowed lifetime contract. It need not expose a product store or global lookup service. Do not make comprehensive metadata management a prerequisite for the bounded gate 2 graph evidence.

## 5. Accepted bounded evidence requirements for gate 2

These are the accepted bounded-scope acceptance cases, not tests added or run here. They extend the existing observer evidence without treating the validation core as production-ready or authorizing its implementation.

| ID | Required evidence for the bounded experiment |
| --- | --- |
| RT-1 | Producer → forwarding transform → consumer, with and without payload; copied endpoint tokens retain identity and resolve to the original products, not the forwarder's output identity. Assert expected endpoint values and exact unchanged payload values through the chain; for the no-payload case, assert endpoint values and relationship membership without inventing payload data. |
| RT-2 | A transform with resolved inputs returns owned values; a predicate with resolved inputs makes the intended decision. Exercise same-cell and ancestor-cell inputs. |
| RT-3 | Add a regression for repeated target selectors and correct delivery to every intended port occurrence, then demonstrate the six-parameter/sixteen-port five-association consumer and its expected groups of results. Fix occurrence-aware routing or equivalent dependency expansion rather than weakening the example. Include empty collections, empty associations, repeated targets and no-payload associations. |
| RT-4 | Wrong cell, creator, product suffix, stage, concrete representation, element bounds, unbound locals, missing and ambiguous targets fail before the affected consumer runs. Preserve D16's earlier graph-finalization rejection; do not claim every token error prevents all upstream execution. |
| RT-5 | Valid local output references bind; invalid/ambiguous output slots and type/bounds failures prevent publication. Distinguish these checks from unchecked already-bound endpoints. |
| RT-6 | Borrowed pointers alias retained products during invocation; only owned values/tokens escape. Review retention paths and, where feasible, test release after all relevant invocations complete without dereferencing expired pointers. |
| RT-7 | The two-product fixture is explicitly reported as unsupported by the bounded mode, not silently collapsed into one target or described as a tested multi-target success. If multi-target support is selected now, replace this boundary case with positive grouped-readiness/retention and missing/ambiguous-target cases. |
| RT-8 | Rerun the full configured build/test suite, scoped hooks, and coverage including D16. Record exact commands, environment, selected tests and results; do not reuse the October figures as current evidence. |

If endpoint/row selection is required now, add positive and negative cases for the selected set, the view's inaccessible endpoints, excluded-row behavior, preserved row/payload identity, and omitted target dependencies. This changes gate 2's scope and must be recorded before implementation.

## 6. Recorded gate 1 decisions

After reviewing the prepared scope, the user explicitly selected **“Accept working contract”** and **“Bounded evidence first (Recommended)”** on 2026-11-30. This is acceptance of a working contract and experiment boundary, not a claim that the team adopted a normative design or that any new runtime tests passed.

1. **Identity/lifetime:** full-path identity within one logical-job hierarchy namespace, invocation-borrowed views, and identity-preserving forwarding are accepted working obligations. There is no global-identity claim across independently produced jobs.
2. **Next runtime scope:** one target product per side, all rows/both endpoints, and same-cell/ancestor-cell cases first. Require the D18 repeated-selector regression/correction, forwarding endpoint-value/payload assertions, resolved-input transforms/predicates, and the rest of RT-1 through RT-8 before claiming the focused runtime evidence complete.
3. **Broader requirements:** finite same-cell multi-target, endpoint/row selection, broader cell domains and experimental requirement confirmation remain open. The MicroBooNE example is supporting evidence, not DUNE sign-off; the bounded choice does not close Q9.
4. **Persistence:** comprehensive pre-write validation is an accepted later FORM obligation. Output-target accessibility policy remains open and must be settled before its implementation at gate 3/Stage 1.

Gate 1 is **agreed for the bounded working scope**. Gate 2 implementation, the FORM spike, promotion to `../doc/`, commits, pushes and PRs were expressly outside the scope-decision question and require a separate request. None was performed here.

## 7. Deferred obligations retained

Nothing here closes D6 descendant/sibling scheduling, D7 embedded-reference/PODIO-versus-adapter evaluation, D9 alternative element containers, D10 fold/unfold support, D11 FORM persistence, D12 conditional outputs/service injection, D14 selective resolution, or D15 lifecycle-wide acceptance. Keep association-payload evolution, old-schema reads, Python access, streaming/dynamic cells and retention, and a real reconstruction-chain golden-output test in the ledger. Measured core representation, registration diagnostics/arity checks, metadata management and translator correspondence remain explicit follow-up work.

The repeated-selector routing limitation is recorded as README D18: documenting it is part of this gate; reproducing and correcting it is required runtime work for RT-3, not a reason to claim gate 2 has already been performed. The [Gate 1 review record](gate-1-review-2026-11-30.md) distinguishes the independently identified defect, the subsequent accepted bounded scope, and the broader decisions still open.

## 8. Source checks and resume point

- [Prototype resolver](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/reference_resolution.hpp), lines 49–87, 95–125, 159–185 and 188–280: three-port encoding, unique target matching, identity/type/bounds checks and whole-association resolution.
- [Prototype view](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/resolved_association.hpp), lines 29–108: borrowed source/endpoint/payload access, token-keyed navigation and non-owning representation.
- [Prototype tokens](../../worktrees/persistent-references-2026-11-30/phlex/phlex/model/reference_token.hpp), lines 34–82 and 121–162, and [handles](../../worktrees/persistent-references-2026-11-30/phlex/phlex/model/handle.hpp), lines 62–113: identity, unchecked handle-index minting, forwarding and non-owning handle members.
- [Local binding](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/bind_local_references.hpp), lines 120–191: output-slot/type/bounds validation for local references.
- [Port lookup](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/message.cpp), lines 30–39, [join receiver selection](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/multilayer_join_node.hpp), lines 188–195, [edge construction](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/make_computational_edges.cpp), lines 201–212, and [registration](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/registration_api.hpp), lines 101–120: repeated-selector first-match routing and ordinary-port typing; source-derived, not reproduced.
- [Graph tests](../../worktrees/persistent-references-2026-11-30/phlex/test/resolved_association_test.cpp), lines 112–235: same-cell, ancestor-cell and D16 mismatch regression; these were inspected, not rerun.
- [Metadata contract](../doc/ch_technical_design/metadata_management.rst), lines 15–31, and the [glossary](../doc/appendices/glossary.rst): intended metadata interface and authoritative vocabulary.

Resume from the paired workspace and the accepted scope in Section 6. Before any separately authorized gate 2 implementation, assess integration with newer framework `main`, then reproduce/correct D18 and collect RT-1 through RT-8 evidence. Keep detailed design and validation records in this directory; Brian holds a concise dated checkpoint and links, not a second copy of the contract.
