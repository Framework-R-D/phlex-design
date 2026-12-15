# Persistent References: Step-Zero Working Contract

Status: **working contract; the design lead's decisions of 2026-12-15 are recorded in Section 6**. It turns the [December 14 outcomes and December 15 positions](README.md#2026-12-14--team-discussion-step-zero-and-the-written-association-contract) into a contract that could be implemented and tested. The team has not reviewed it, and nothing in it had been built or run when it was written. On 2026-12-15 the design lead authorized implementing its whole work order (Section 9) ahead of team review.

## 1. Evidence boundary

Every claim about current behavior comes from reading source at these revisions; no build or test was run for this document.

- Phlex [`persistent-refs-implementation`](https://github.com/Framework-R-D/phlex/tree/persistent-refs-implementation) at [`f8772838`](https://github.com/Framework-R-D/phlex/commit/f8772838cebdade62f3604d54a1e7be35ee508ea), three commits on `main` at `32fc7cab`.
- `phlex-examples` `main` at [`02bfe6d8`](https://github.com/Framework-R-D/phlex-examples/tree/02bfe6d82c6eeb384be5448593ef5382b757cf0d/migration/gauss_hit_finder), hit-finder designs 0 through 5.

Paths below are relative to the Phlex repository unless they start with `gauss_hit_finder/`.

## 2. Scope

Step zero covers one association, `association<recob::Wire, recob::Hit>`, with or without a payload, produced by the Gauss hit finder: design 0 first, design 5 second. Each side refers to elements of one collection that lives in the association's own cell or in an ancestor cell. The association is written to a file and read back in a fresh process.

Outside step zero: targets in descendant or sibling cells, several target products on one side, whole-product references in a written association, row selection, fold and unfold algorithms that consume resolved associations, references embedded in user types, and Python access.

## 3. What a reader may rely on

This is Candidate C with the December 15 refinements, stated as observable behavior. "Supplied" means that some source in the reading job provides the target product, from the same file or another one.

| Reader asks for | Hits and wires supplied | Hits supplied, wires not | Neither supplied |
| --- | --- | --- | --- |
| Payload and identities only | every `D` value and both identities per pair | the same | the same |
| The hit side | hits reachable from every pair | hits reachable from every pair | job fails before any algorithm runs |
| Both sides | wires and hits reachable | job fails before any algorithm runs | job fails before any algorithm runs |
| `D` in bare ROOT | readable | readable | readable |

Writing never fails because a target is absent from the output. A failure caused by an absent target should say whether the input file that holds the association also lacks that product, without treating the file's contents as the last word: another file may supply it.

## 4. What the code does today

1. **One product becomes one container.** The output module forwards each product in a store as a label, an address and a `std::type_info` (`form/form_module.cpp`, `save_data_products`). Nothing splits one product across containers.
2. **Class types need a ROOT dictionary to be written.** The TTree container rejects a class without one and writes fundamental types directly (`form/root_storage/root_tbranch_write_container.cpp`, `setup_write`). The RNTuple field container was not traced beyond its dictionary check in streamer mode.
3. **The reading source builds one product from one container, for registered types only.** The built-in registrations are vectors of the fundamental types and of `std::string`; other types are registered by a plugin (`form/form/form_source_type_registry.cpp`).
4. **Identity survives a file only if the reading job is configured to match.** The source advertises the creator given by its `creator` parameter and the stage given by `stage`. When `plugin` and `algorithm` are also given, the creator read from disk differs from the one advertised (`form/form_source.cpp`); `test/form/form_gaussian_read_test.jsonnet` does this. A `creator` of the form `plugin:algorithm` alone makes the two equal. Nothing compares either name with the file.
5. **Each file already lists what it holds.** The writer stores a product dictionary with product name, creator and stage (`form/persistence/navigation_naming.hpp`), and the reader loads it (`form/persistence/navigation_catalog.cpp`).
6. **A token has no job or data-set discriminator.** It holds the cell coordinate, creator, suffix, stage and optional element index (`phlex/model/reference_token.hpp`).
7. **Resolution is both sides or nothing.** A resolved input occupies three ports. A declared target that no source provides fails graph construction with "No provider found" (`test/resolved_association_test.cpp`, RT-4), which is the same failure as a mistyped selector.
8. **An unresolved association is already an ordinary input.** An algorithm can take `association<L, R, D> const&` and read payloads and tokens without any target (`test/resolved_association_test.cpp`, RT-1).
9. **`ref_to(handle, index)` does not check the index,** although the handle gives access to the collection (`phlex/model/reference_token.hpp`).
10. **Only transforms bind local references.** `bind_local_references` is called from `phlex/core/transform_node.hpp`. `phlex/core/fold_node.hpp` rejects resolved inputs but not unresolved ones. The point where a fold's accumulated result becomes a product was not traced.
11. **Design 0 does not receive a handle or keep the wire index.** Its registration takes `std::vector<recob::Wire> const&`, and it collects hits from nested `parallel_for` loops into concurrent vectors before copying them out (`gauss_hit_finder/find_hits_with_gaussians_design0.cpp`).
12. **Hit order is not reproducible.** The example sorts hits before comparing them with the art reference (`gauss_hit_finder/print_hits_to_file.cpp`).

## 5. Proposed contract

### 5.1 File layout

Write one association as several containers whose types the reading source already registers as built in, so that no association-specific dictionary is needed:

| Container | Type | Content |
| --- | --- | --- |
| left index | `std::vector<unsigned long long>` | element index of each pair's left end |
| right index | `std::vector<unsigned long long>` | element index of each pair's right end |
| payload | `std::vector<D>` | one value per pair; absent when there is no payload |
| targets | `std::vector<std::string>` | for each side: creator, suffix, stage, cell coordinate, and the guard value of Section 5.5 |

The three per-pair containers have equal length and the same order. A fundamental `D` needs no dictionary; a class `D` needs one, as any user product does. Container names derive from the association's suffix and must survive FORM's naming rules; the exact names are not chosen.

The writer rejects, with an error naming the association, any association that step zero cannot represent: an unbound local reference, a whole-product reference, or two different target products on one side.

Because the output module sees only an address and a type, something must expose the columns without knowing `L`, `R` and `D`. Two ways:

- **A. The association stores columns and exposes them through a non-template interface.** The model type changes from a vector of rows to parallel vectors. The same arrays are what a Python algorithm would want.
- **B. A per-type adapter is registered,** as the reading source already requires for user types. The model type is unchanged, and every association type needs a registration.

Decision (design lead, 2026-12-15): A. It removes a per-type step that users would otherwise have to remember, and it makes the in-memory and on-file shapes the same. The candidate model type's vector-of-rows interface changes accordingly.

### 5.2 Reading

The reading source assembles an `association<L, R, D>` from the containers when a consumer asks for that type. The assembled product keeps the written creator, suffix, stage and cell, and its tokens are rebuilt from the index containers and the target description.

In bare ROOT the payload is a plain `std::vector<D>` branch or field. The index containers are plain too, so a user could follow links by hand when the target collection is in the file. Step zero promises the payload, not hand navigation.

### 5.3 Identity through a file

A product read back from a file is advertised under the creator and stage recorded in that file's product dictionary unless the job explicitly renames it. A renamed product is not a target for references written against the original name.

### 5.4 Per-side resolution

A consumer chooses one of three forms when it registers:

| Form | Declares | Receives | Targets required |
| --- | --- | --- | --- |
| Unresolved (exists) | the association | payloads and both tokens | none |
| One side (new) | the association and one target | payloads, both tokens, and a pointer to the chosen side's element | that side only |
| Both sides (exists) | the association and both targets | payloads, tokens and both pointers | both |

The one-sided form needs its own view type, so that the absent side cannot be dereferenced, and two ports instead of three. Only the declared side's tokens are checked. Tokens for the other side can still be copied into a new association.

The form is fixed in the job configuration, not chosen at run time (design lead, 2026-12-15). A job that declares a side nothing supplies fails during graph construction, as now. The message should add whether the association's own file lists that target.

### 5.5 Wrong-file guard

The guard must reject a product that has the right creator, suffix, stage and cell but was made by a different job. Three mechanisms:

| Mechanism | Catches | Cost |
| --- | --- | --- |
| Record the target collection's size | a different number of elements only | one integer per association; no FORM change |
| Record an origin: each writing job stamps its output files with an identifier, products read back carry it, and the association stores its targets' origins | any product from another job, including a rerun with the same configuration | file-level metadata in FORM and an origin carried with each product read from a file |
| Record a digest of the target's content | any difference in content | a pass over every target and a serialization that is stable across platforms |

Decision (design lead, 2026-12-15): the origin stamp, with the size recorded as well because it is free. The origin sits in the association's target description, not in every token, so tokens keep their current form. It is the job or data-set discriminator that [Gate 1 §4.1](runtime-contract-2026-11-30.md#41-identity-readme-d1) deferred.

A product copied unchanged into a later file keeps its origin, so references to it still resolve.

### 5.6 Where validation happens

| Point | Check |
| --- | --- |
| Minting from a handle | the index is within the collection |
| Binding a local reference (exists) | the output exists, has the right type and contains the index |
| Writing | every reference is bound; the association fits the layout of Section 5.1 |
| Resolving a declared side | the target is supplied, its origin matches, and every index is in range |

No check requires an undeclared or unwritten target to be present. This replaces the [accepted obligation](runtime-contract-2026-11-30.md#45-validation-and-the-persistence-boundary) to validate every endpoint before FORM writes; the design lead accepted the replacement on 2026-12-15. A forwarded token is trusted until someone resolves it.

### 5.7 Fold outputs (design 5)

The per-ROI transform emits its hits and an association whose right ends refer to those per-ROI hits. The fold takes both as ordinary inputs, appends the hits, and adds each pair to its own output association with a local reference to the hit's new position. The framework binds those references when the fold's result is published, as it does for a transform.

## 6. Recorded decisions

The design lead resolved these questions on 2026-12-15. They are design-lead decisions, not team agreements.

| # | Question | Decision |
| --- | --- | --- |
| 1 | What exposes an association's columns to the output module? | The association itself, through a non-template interface (Section 5.1, option A). |
| 2 | May step zero refuse to write whole-product references? | Yes. The writer rejects them; in-memory use is unaffected. |
| 3 | When is the resolution form chosen? | At registration (Section 5.4). |
| 4 | Which wrong-file guard? | An origin stamp, with the target collection's size recorded as well (Section 5.5). |
| 5 | Do staged checks replace validating every endpoint at write? | Yes (Section 5.6). |
| 6 | Which consumer follows wire–hit pairs? | A checking observer added to the hit-finder example, which verifies that each pair's hit channel equals its wire channel. |
| 7 | Which ROOT backends does step zero cover? | Both: TTree first, then the file cases repeated on RNTuple. |

### 6.1 Open questions and what they block

The design lead considered these on 2026-12-15. Leaving a question open was an accepted answer; the last column records the work that waits while it stays open.

| Question | State on 2026-12-15 | Blocked while it stays open |
| --- | --- | --- |
| What is the release test? | Interim answer: the hit-finder example's five spills and art reference files. A fresh process must recover the same pairs, checked by channel, and the same sorted hits. No DUNE sample, tolerance or number of associations is named. | Time and memory measurements at a realistic scale (README gate 4); the list of older files SZ-10 must read; any statement that the feature is ready for release. Work-order steps 1 to 9 are not blocked. |
| What do Python algorithms need from an association? | Open. Wim is to be consulted; layout work proceeds on columns meanwhile. | Any Python access to associations. The column layout of Section 5.1 may need rework once the requirement is known. |
| Does the team confirm the 15 December decisions? | Open until the next team meeting. Prototype work proceeds on the experimental branch meanwhile. | Promotion into `../doc`, entries in `../design_agreements.md`, and pull requests to `main`. Work built on a decision the team reverses would be redone. |
| The unverified points of Section 8 | Open; each is settled when the work order reaches it. | Whether both writers accept the container types blocks step 2; assembling one product from several containers blocks step 3; the two fold points and the per-ROI wire handle block step 8; what RNTuple needs blocks step 9. The content of the art reference files affects only how step 7 compares its results. |

Authorization: on 2026-12-15 the design lead authorized the whole work order of Section 9, including the hit-finder changes in `phlex-examples`. Changes stay uncommitted until a commit is requested.

## 7. Evidence cases

These are proposed tests, not results. Each file case uses a fresh process to read. The file cases run on TTree first and are repeated on RNTuple before step zero is complete.

| ID | Case |
| --- | --- |
| SZ-1 | Design 0 in memory: the hit finder returns hits and the wire–hit association; a checking observer added to the example finds, for every pair, that the hit's channel equals the wire's channel. |
| SZ-2 | Write hits, wires and the association; read all three; the same pairs and payloads are recovered and SZ-1's check passes. |
| SZ-3 | Write hits and the association without wires; read that file alone. The unresolved form returns every payload and identity, the hit-side form follows every pair, and a job declaring the wire side fails before any algorithm runs with a message that the file does not hold the wires. |
| SZ-4 | Read SZ-3's file together with the wire file: both sides resolve and SZ-1's check passes. |
| SZ-5 | Read SZ-3's file with wires written by a different job under the same identity: resolution is rejected before the consumer runs. |
| SZ-6 | Read the payload of SZ-3's file with ROOT alone, without Phlex or FORM libraries. |
| SZ-7 | Minting a reference with an out-of-range index fails in the producer. |
| SZ-8 | Writing is rejected for an unbound local reference, a whole-product reference, and mixed targets on one side. |
| SZ-9 | Design 5: after the fold, the association resolves to the folded hits and SZ-1's check passes. |
| SZ-10 | An older file layout or a changed payload type: either a passing read or a documented statement of the missing migration contract. |

Because hit order differs between runs, no case compares indices from two runs. Comparison with the art reference uses sorted hit content, as the example does now.

## 8. Not verified

- Whether a fold whose accumulator contains an association compiles, and whether a fold accepts an unresolved association as input.
- Where a fold's result is published, and therefore where binding would be called.
- Whether a per-ROI transform can also take the spill's wire handle in the example; ancestor inputs are tested in the framework generally.
- What the RNTuple containers need beyond a dictionary for class types.
- Whether both writers accept every container type in Section 5.1; the reading source registers them, and that is the only evidence here.
- How the reading source would assemble one product from several containers; today's registry maps one container to one product.
- Whether the art reference files contain the fields SZ-1's check needs; the hit printout includes the channel.

## 9. Proposed order of work

Each step is separately testable; none has started.

1. Bounds check when minting from a handle (SZ-7).
2. Association layout and writer support (SZ-8, the write half of SZ-2).
3. Reading and identity through a file (SZ-2).
4. One-sided resolution and the not-written message (SZ-3, SZ-4).
5. Guard (SZ-5).
6. Bare ROOT check (SZ-6).
7. Hit-finder design 0 with the association and the checking observer, in `phlex-examples` (SZ-1 on real types).
8. Fold-output binding and design 5 (SZ-9).
9. The file cases repeated on RNTuple.
10. Layout evolution (SZ-10).
