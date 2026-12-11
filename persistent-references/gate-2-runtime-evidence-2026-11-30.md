# Gate 2 Runtime Evidence: 2026-11-30

Status: **Gate 2 acceptance criteria met on 2026-12-10 for the bounded runtime experiment**. This is the evidence-backed completion disposition for the user's requested Gate 2 work under [the accepted Gate 1 contract](runtime-contract-2026-11-30.md#6-recorded-gate-1-decisions), not a claim of subsequent human review or normative team adoption. Gates 3–5 remain unapproved. No commit, push, PR, merge, rebase or persistence implementation is authorized by this completion.

This ledger preserves the December 10 acceptance evidence before branch integration. The [December 11 checkpoint](README.md#2026-12-11--implementation-branch-published-team-discussion-pending) records the published integration branch, its separate 172-test result, and the current PR dispositions.

## 0. Current checkpoint — 2026-12-10

The implementation worktree remains on `persistent-references-gate2-2026-11-30`, based on `5542be60`; upstream has not been merged. Final post-format verification passed the complete normal suite **171/171** in `19.78 sec` and the independently configured GCC coverage/FORM suite **171/171** in `47.89 sec`. Both runs use arm64 image `cef34af082d2`, explicit `/entrypoint.sh` activation, GCC 15.3.0 and CMake 4.4.4. Scoped hooks pass. Five compile controls/rejections pass, including a valid two-output tuple fixture; the public unfold probe rejects in existing constructor reflection before the dedicated node guard. The optional `cppyy` version remains below the configured minimum and is not represented by the configured test inventory.

The final revision corrects the independently reviewed output-domain and filter-slot defects rather than weakening the examples. Producer metadata reports actual or unknown output layers, never the consumer's requested layer. Unknown domains with potentially colliding publishers are diagnosed explicitly. Per-edge filter adapters preserve input ordinals; actual joined stores are checked for duplicate full-cell/creator/suffix/stage locators. The positive distinct-layer case additionally exposed qualified-handle metadata and missing producer-layer checks: cv/ref qualifiers are now normalized before handle unwrapping, and known producer/query layer mismatches are excluded. Six qualified-handle forms and both same-type/different-type run/event publisher variants pass, with exact endpoint values and producer/linker/consumer execution counts. Stage-overlap, actual-store collision, unknown-domain conflict and whole-product wrong-type regressions also pass. The final independent source audit found the prior blockers closed and no new blocker in the reviewed deltas; it did not itself execute the tests.

The normal build is `build-gate2`; the independent coverage build is `build-gate2-coverage-20261210.LXLZIkjT`. Before the final coverage run, the reviewed reset script removed only **229 generated `.gcda` counters** inside that build, preserving compiled artifacts. XML export succeeds with explicit `CMAKE_BINARY_DIR` and `PROJECT_SOURCE_DIR`; the earlier missing-environment cleanup failure is retained as historical evidence. Final global coverage is **88.6% lines (43156/48683), 91.2% functions (12345/13538), and 46.6% branches (20100/43120)**. The existing gcovr policy reports ignored negative-hit warnings in `products.hpp` and the filter's static output-only query initialization; no coverage flags were weakened to suppress them. Physical executable-line inspection gives token `.cpp` **67/67**, token `.hpp` **64/64**, binding `.cpp` **12/12**, binding `.hpp` **52/53**, resolution **122/124**, borrowed view **27/28**, filter implementation **73/74**, and `type_id.hpp` **57/58**. These counts and the test coverage demonstrate the bounded cases, not completeness for every scheduling or persistence requirement.

Compile-probe and issue-body artifacts are in `/var/folders/38/jpqj8dkn323_ws87lqngy9340000j6/T/kilo/persistent-refs-negative.MapktbDz`. The user chose to defer generic filtered cross-layer scheduling with a clear graph-finalization diagnostic; ancestor-resolved predicates and unfiltered transforms feeding same-cell summaries are demonstrated. Fresh upstream source inspection verified `ad00618ae968c09ff0e66fc905a55c5c2cfca3b7` and the latest published release `v0.4.3`; the raw-ID barrier remains in the inspected sources, but an upstream end-to-end reproduction has not been run. [Framework issue #1157](https://github.com/Framework-R-D/phlex/issues/1157) records the ordinary scalar run/event regression and integration obligation, distinct from same-cell issue #1156. The issue is projected into Brian's dashboard; publication is verified, while the global dashboard validator reports an unchanged, pre-existing final-newline defect in `Session reconciliation.md`.

No commit, push, PR, merge, rebase, stash, persistence implementation or normative adoption has occurred. Upstream integration must revisit the scheduler question and rerun #1157. Inherited declared-output filtering and late-second-predicate metadata retention are separate follow-ups, not claimed fixed. Sections 1–4 and the cutoff handoff preserve historical 2026-11-30 evidence; Sections 5–7 record the current completion and remaining boundaries.

### Historical cutoff handoff — 2026-11-30

The ordinal correction is implemented and locally validated: both graph delivery paths use registered ordinals, layer/accepted-cell checks capture the same ordinal, legacy query-based subclass hooks remain, ambiguous legacy fallback is rejected, and actual sender/receiver pairs are deduplicated without collapsing logical filter slots. Process `bgp_22edd3760001EAAu2s1lS9ABdB` completed the build and passed **8/8** selected tests (`repeated_input_ports`, `core_misc`, `fold`, `unfold`, `filter`, `framework_graph`, `index_router`, `transform_node`), total CTest time `0.17 sec`. The original four failing cases now pass; added cases cover independent acceptance on repeated ports, legacy fallback/bounds, and distinct products sharing a filtered sender. An initial new-fixture compile error was corrected by using the supported multi-output `std::tuple` instead of single-product `std::pair`; original regression expectations were not weakened.

**After that successful build, unvalidated partial integration edits were made** to `phlex/core/input_arguments.hpp`, `phlex/core/registration_api.hpp`, `phlex/model/fwd.hpp`, `phlex/model/type_id.hpp` and `test/mock-workflow/types.hpp`. They add offset-aware retrieval, heterogeneous input declarations/resource partitioning, association concept metadata and replacement of the mock association placeholder. The transform/observer/predicate nodes still use logical parameter count as message-port count; reference integration is not complete, so do not describe the current working tree as build-verified. The seven foundation files remain outside explicit CMake source/install lists. No full suite, new coverage, scoped hooks or final implementation audit has run.

`test/reference_token_test.cpp` and `test/reference_resolution_test.cpp` exist as untracked drafts. Their writer task `ses_dd1245c78ffe7bUz33wAQXNY7j` failed at 23:58:40 UTC with “Session too large to compact — context exceeds model limit”; it is no longer active. Its final review/verification result is unavailable. Inspect and recover those files with a fresh bounded task or inline work; do not assume completeness or compiled validity.

Resume by reviewing the five partial integration files and the two draft tests, changing transform/observer/predicate message/join widths to `number_ports_for<input_product_types>` while invoking once per logical parameter and preserving trailing resources. Integrate local output binding before publication, add borrowed-view output rejection and explicit fold/unfold resolved-input exclusion, register foundation sources/headers/tests in CMake, then configure/build with `. /entrypoint.sh` and run the foundation tests. Complete forwarding/predicate/five-association/lifetime and negative graph tests, full configured suite, scoped hooks, coverage including D16, and independent alignment review before any Gate 2 acceptance claim. Preserve every worktree and uncommitted file; no Git history mutation or publication was performed. The earlier sections below describe historical checkpoints and are superseded by this section's current state.

## 1. Durable worktrees and integration decision

The preserved Gate 1 framework worktree remains `../phlex` at `219e0b48b2137844c8c993993df0f1dae576be32`. Its newer-main counterpart contains substantial input-port, consumer, resource-registration, join/completion and identity-domain changes. Replaying the old integration patch would risk restoring obsolete behavior.

Gate 2 therefore uses a second durable framework worktree: `/Users/greenc/work/cet-is/sources/phlex/worktrees/persistent-references-2026-11-30/phlex-gate2`, branch `persistent-references-gate2-2026-11-30`, without tracking, starting from `5542be6016f9dcc3c43a832a051bbf94ecebc7f3`. All implementation changes belong there. The design worktree remains the sibling `phlex-design` on `persistent-references-runtime-contract-2026-11-30`. Original checkouts and stack-recovery worktrees are not implementation targets.

The main coordinator verified that the only mutation before the model-correct reassessment was creation of this Gate 2 worktree; source edits had not yet been applied. After reassessment, the feature is being semantically ported rather than cherry-picked. This is not an implementation or validation result by itself.

## 2. Independent integration reassessment

A read-only `implementation-reviewer` checked the proposed integration against the contract and both materialized framework versions. It ran no commands, changed no files, and did not independently verify Git commit identities. The following requirements guide implementation:

- Preserve `consumer.port(query)` and its existing query-based subclass virtual hook. Add a separately named non-pure ordinal hook and bounds-checked entry; built-in nodes must implement genuine ordinal dispatch, and an ambiguous legacy fallback must not silently select the first occurrence. This preserves ordinary subclass source compatibility, not demonstrated binary compatibility.
- Carry the input ordinal through both unfiltered edge construction and filtered downstream delivery, including the layer/accepted-cell wrapper. Keep retrievers, expanded selectors and `join_participant.input_ordinal` in the same order.
- Preserve the filter data map's per-occurrence slots. It already fills each matching unfilled slot from one product store; deduplicating logical dependencies would destroy the expanded layout. Repeated sender-to-shared-collector edge registration needs separate evidence and, if needed, pair-level deduplication rather than slot deduplication.
- Keep current `consumer` inheritance, `join_registration`, resource ordering/access and invocation/completion infrastructure. Distinguish logical parameters from expanded message ports; a resolved association contributes three ports but one algorithm parameter.
- Preserve current suffix/creator domains: explicitly empty `suffix_t`, absent plugin via `std::nullopt`, validated nonempty identifiers, and coordinates constructed without default-constructing identifiers.
- Port D16 association concept classification while retaining concrete representation checks. Concept equality is not exact C++ compatibility or element correspondence.
- Reject known borrowed resolved-view outputs, including supported tuple output forms, without falsely claiming that arbitrary C++ pointer escape can be statically prevented. Owned association/token forwarding remains valid.
- Do not claim arbitrary cross-layer conditional consumers are supported merely because same-cell filters and ancestor-resolved predicates pass; their scheduling requires distinct evidence.

These are reviewed hazards and proposed mechanisms, not tested fixes. The bounded requirements and deferred scopes in the Gate 1 contract remain unchanged.

## 3. Draft implementation checkpoint

Seven previously absent reference foundation files have been drafted under `phlex-gate2/phlex/model` and `phlex-gate2/phlex/core`: `association.hpp`, `reference_token.hpp/.cpp`, `resolved_association.hpp`, `reference_resolution.hpp`, and `bind_local_references.hpp/.cpp`. They are not yet registered with the build or integrated into the typed nodes. The coordinator corrected draft suffix handling, optional-plugin hashing and coordinate construction to respect current identity domains. These files remain uncompiled drafts.

`test/repeated_input_ports_test.cpp` defines four regression cases: repeated transform inputs, repeated ancestor inputs, filtered repeated inputs, and repeated predicate inputs. They assert values, alias consistency and mandatory invocation counts. After the unchanged current-main baseline completed, the file was registered in `test/CMakeLists.txt`, compiled and run before any routing fix. **All four Catch2 cases failed: 11 of 17 assertions failed, and CTest reported 1/1 test failed.** Each affected consumer had zero invocations rather than the expected count. The ancestor case also reported an unfilled cached product. This reproduces D18 on current main; it does not resolve it.

The only tracked implementation-worktree edit so far is the CMake regression registration. Runtime routing and feature integration code are still unchanged; the seven foundation files remain unregistered drafts. The baseline completed before this registration and retains its current-main attribution.

## 4. Build environment and baseline command

The cached native arm64 image is `cef34af082d2` (`localhost/phlex-dev:2026-11-12-aarch64`). Its normal shell lacks the configured devcontainer's activation hook. System GCC 13/CMake 3.28 are not the validation toolchain. The activated image exposes GCC 15.3.0, CMake 4.4.4, `gcovr`, `prek` and the `/opt/spack-environments/phlex-ci` environment. These versions were inspected rather than hard-coded as project-wide assumptions.

The user explicitly requires sourcing `/entrypoint.sh` before configuring or building. Every subsequent container configuration/build shell must do that. The baseline command already uses the explicit source:

```bash
podman run --rm --env PHLEX_DEFAULT_COMPILER=gcc \
  --volume "/Users/greenc/work/cet-is/sources/phlex/worktrees/persistent-references-2026-11-30/phlex-gate2:/workspaces/phlex" \
  --workdir /workspaces/phlex cef34af082d2 bash -lc \
  '. /entrypoint.sh && cmake --preset default -B build-gate2 -G Ninja -DCMAKE_BUILD_TYPE=Debug && bash scripts/verify.sh --build-dir build-gate2 --tests "^(transform_node|filter|index_router|framework_graph)$"'
```

Configuration and the full **721-step baseline build completed with FORM enabled**. The listed and executed baseline selection passed **4/4 tests**: `filter`, `framework_graph`, `index_router` and `transform_node`, with total CTest time `0.09 sec`. This is current-main baseline evidence, not integrated reference-feature evidence or a full-suite run. The retained process is `bgp_22ec618b7001AwQwJ9VNOH0oUp`; its captured final output was checked at lines 758–783 of `/Users/greenc/.local/share/kilo/tool-output/tool_22ecbb671001sn6dfzxoDaWnLp`. `build-gate2` is in the durable implementation worktree, not volatile storage.

Configuration reported the cached `cppyy` module below the configured minimum. That optional test-coverage gap must remain visible in subsequent results; no package change was made to suppress it.

The failing D18 regression was compiled and run with the same image and source mount, using the shell command `. /entrypoint.sh && bash scripts/verify.sh --build-dir build-gate2 --tests "^repeated_input_ports$" --verbose`. Process `bgp_22ecddac4001fh9xLFVYCMMJwh` retains the failure output. Its CTest selection was nonempty, the executable ran, all four cases failed, and total CTest time was `0.17 sec`. The failure is an implementation defect, not a missing compiler, compilation failure, or empty test selection.

## 5. Acceptance evidence ledger

| Requirement | Final evidence, 2026-12-10 | Boundary or remaining work |
| --- | --- | --- |
| RT-1 forwarding values/identity/payload | Payload and no-payload producer → resolved forwarding transform → resolved consumer chains pass; exact tokens, endpoint values, payloads and relationship membership checked. | No persistence round-trip or arbitrary nested reference discovery claimed. |
| RT-2 resolved transforms/predicates | Same-cell and ancestor-cell resolved transforms/predicates pass with nonzero exact invocation counts and filtered same-cell downstream summaries. | Filtered cross-layer resolved consumers receive the agreed diagnostic; generic scheduler extension deferred to #1157. |
| RT-3 repeated delivery/five associations | D18 regressions pass; six logical parameters, sixteen ports, five associations/shared left target, empty/repeated inputs and actual current/old-stage edge assignment checked. | Logical slots are never deduplicated; broader gather scheduling remains deferred. |
| RT-4 pre-dispatch failures and D16 | Incompatible association concepts fail at graph finalization; concrete-type, cell, creator, suffix, stage, bounds, missing/ambiguous and unbound-token failures precede affected consumer invocation. Actual-store and publisher-domain collisions are tested. | Unknown-domain publisher conflicts are diagnosed rather than guessed; tokens remain scoped to one logical job. |
| RT-5 local output binding | Valid slot/type/bounds inference passes; invalid element/whole-product types, slots, ambiguity and bounds prevent publication, including an ordinary downstream hits observer. | Binding from fold/unfold and comprehensive validation of already-bound endpoints before writing remain outside this gate. |
| RT-6 borrowed lifetime | Source/endpoint/payload aliasing is checked inside callbacks; weak payload ownership releases after graph teardown; direct/tuple view-output compile rejection passes. | No arbitrary C++ pointer-retention safety claim; unfold exclusion is observed through earlier constructor reflection. |
| RT-7 two-product boundary | Same-side references to two target products fail the bounded declared-target check. | One target product per side retained; no multi-target gathering or selective resolution added. |
| RT-8 full suite/hooks/coverage | Final post-format normal and reset coverage/FORM suites each pass 171/171; XML export, five compile controls, scoped hooks and independent source audit pass; D16 coverage remeasured. | Optional cppyy unavailable; configured gcovr warnings and nonnormative/old-base status remain explicit. |

## 6. Resume point and boundaries

Gate 2 is complete for the bounded runtime experiment. The next substantial feasibility gate is the separately authorized Stage 1 FORM persistence spike: new association write → separate-process read → resolution, payload/no-payload and schema-evolution evidence. Existing FORM compatibility tests do not establish that new reference products persist correctly. Before integration or promotion, fetch the relevant remotes, adapt to the current graph/identity APIs, and rerun the ordinary #1157 regression; no such merge or upstream execution is claimed here.

Remain at one target product per side, all rows/both endpoints, same-cell/ancestor-cell scope and one logical-job hierarchy. No global store, grouped multi-target gathering, selective resolution, reference-enabled fold/unfold binding or FORM pre-write validation is included. Preserve the Gate 1 prototype and all uncommitted work; Gate 2 completion neither promotes the candidate model/core design nor authorizes Gates 3–5.

## 7. Final command and review receipts

Inside image `cef34af082d2`, with the Gate 2 worktree mounted at `/workspaces/phlex`, the final validation sequence was:

```bash
. /entrypoint.sh
export CMAKE_BUILD_PARALLEL_LEVEL=4 CTEST_PARALLEL_LEVEL=4
export CMAKE_BINARY_DIR=/workspaces/phlex/build-gate2-coverage-20261210.LXLZIkjT
export PROJECT_SOURCE_DIR=/workspaces/phlex
bash scripts/verify.sh --build-dir build-gate2
python3.12 /tmp/contract/reset_coverage_counters.py
bash scripts/verify.sh --build-dir build-gate2-coverage-20261210.LXLZIkjT
cmake --build build-gate2-coverage-20261210.LXLZIkjT --target coverage-xml
python3.12 /tmp/contract/check_compile_contract.py
```

`/tmp/contract` is the read-only mount of the invocation-unique scratch directory above. The tuple rejection fixture was subsequently corrected to declare both output suffixes, and all five probes passed again without source changes. The retained validation container `persistent-refs-gate2-MapktbDz-final-formatted` exited `0`. Normal-run output is retained in `/Users/greenc/.local/share/kilo/tool-output/tool_26162f945001PokMYmrF3fA5UB`; later coverage/compile completion is in that container's retained logs. The updated XML is `phlex-gate2/build-gate2-coverage-20261210.LXLZIkjT/coverage.xml`.

Final source hooks ran with `git ls-files --modified --others --exclude-standard -z | xargs -0 prek run --files`, followed by `git diff --check`. Markdown validation uses the existing Phlex `.markdownlint-cli2.yaml`, whose disabled MD013 preserves the required one-physical-line-per-paragraph style; no lint configuration was changed. The final independent `implementation-reviewer` audit classified the corrected source as ready for bounded old-base Gate 2 verification, closed the earlier blockers, and explicitly distinguished its read-only source inspection from the executed validation recorded here.
