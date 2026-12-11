# Gate 1 Runtime-Contract Review: 2026-11-30

## Scope and disposition

An independent read-only `implementation-reviewer` audited [the runtime-contract draft](runtime-contract-2026-11-30.md) against the original README gate 1, the November review, and the materialized framework prototype at `219e0b48`. The reviewer inspected source and tests but ran no commands, changed no files, and did not independently verify the Git/worktree assertions or external source citations. The main coordinator separately checked the cited routing source before updating the draft.

Initial disposition: revise one material source claim before using the document as an agreed boundary. The initial review found that the draft preserved Option C, distinguished proposed contracts from implemented behavior, and did not falsely claim team adoption, gate completion, persistence evidence or new test results. The fixes below are documentation/acceptance clarifications; no runtime defect is declared fixed.

## Findings and handling

### High: repeated selectors are a routing limitation

The six-parameter/sixteen-port/eleven-distinct-product arithmetic is correct, but identical untyped left-target selectors route to the first matching port. The ordinary `objects` port is typed; association target ports are not. The repeated left targets therefore map to port 2 rather than distinct occurrences at 2, 5, 8, 11 and 14.

Evidence: [message.cpp](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/message.cpp), lines 30–39 (`std::find`); [multilayer_join_node.hpp](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/multilayer_join_node.hpp), lines 188–195; [make_computational_edges.cpp](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/make_computational_edges.cpp), lines 201–212; and [registration_api.hpp](../../worktrees/persistent-references-2026-11-30/phlex/phlex/core/registration_api.hpp), lines 101–120, together with ordinary-port typing in `reference_resolution.hpp`. This is a source-derived execution consequence, not a reproduced failure or a newly passing regression.

Handling: the contract's Section 2.3 now names the limitation; RT-3 requires a regression and occurrence-aware delivery or equivalent correctly mapped dependency expansion. README D18 records the open implementation defect. The five-association sketch remains a required representative case, not one to weaken to accommodate the prototype.

### Medium: forwarding acceptance must check values and payloads

The initial RT-1 specified identity preservation but did not explicitly demand expected endpoint values and unchanged payload values. Count-only navigation cannot substitute for those assertions.

Handling: RT-1 now requires endpoint-value assertions through the complete producer → forwarder → consumer chain and exact payload preservation for the payload case; the no-payload case checks endpoint values and relationship membership without inventing payload data. These are future test acceptance requirements, not tests executed in this gate.

## Human decisions at review time

- D1: accept the identity/lifetime contract with an explicit namespace boundary. Tokens contain no job/data-set discriminator; independently produced jobs must not be assumed to share one globally unique namespace.
- D5/D14: choose bounded whole-row/both-endpoint/one-product-per-side runtime evidence first, or require finite multi-product and/or selective resolution now. Neither broader capability is closed by the bounded choice.
- Persistence: settle output-target accessibility and enforced validation before the FORM backend writes when preparing gate 3; that implementation is not a prerequisite to bounded gate 2 evidence.

## Acceptance assessment

Identity/full-path and ancestor semantics, target dependencies versus user-visible selectors, selective-resolution deferral, invocation-borrowed access, pre-write validation boundaries, and finite same-cell multi-target limitations were assessed as coherent proposed contracts. The initial five-association evidence boundary was partial because of the omitted routing limitation; its documentation and acceptance cases were revised as above. Runtime retention, compilation, full-suite results, current coverage and experimental sign-off remain unverified or pending.

Those decisions were pending at review time; the subsequent user choices are recorded below. Nothing in this audit authorizes runtime implementation, adoption, commits, publication, promotion, or worktree cleanup.

## Follow-up disposition

The same independent reviewer reread the revised contract, this review record, and relevant paired README/proposal passages. It confirmed that the repeated-selector documentation blocker and forwarding acceptance clarification were addressed, with no new material inconsistency in that narrow follow-up. Disposition: **ready for design-lead review as a draft**, not agreed or implemented. Identity-namespace, next-prototype scope and persistence-target policy decisions remain pending.

## Subsequent working-scope decision

The user explicitly selected “Accept working contract” and “Bounded evidence first (Recommended)” on 2026-11-30. [Contract Section 6](runtime-contract-2026-11-30.md#6-recorded-gate-1-decisions) records the accepted one-logical-job-hierarchy identity namespace, invocation-borrowed lifetime, identity-preserving forwarding, later comprehensive pre-write validation obligation, and bounded runtime evidence-first scope. Gate 1 is complete for that working boundary, not normative team adoption. Broader selective/multi-target requirements and persistence-target policy remain open; the scope question expressly did not authorize gate 2 implementation or publication.

## Documentation validation

The main coordinator ran `markdownlint-cli2` on the contract, review record, README and current proposal using the existing framework `.markdownlint-cli2.yaml`, which disables MD013 as the project requires. All four files passed. A pre-existing PODIO table-alignment issue was corrected with one padding space, without changing its content. `git diff --check` passed. Framework and original-checkout status checks confirmed no framework source edits and preservation of the original design checkout's unrelated `AGENTS.md` modification. This is documentation/worktree validation, not new C++ test or coverage evidence.
