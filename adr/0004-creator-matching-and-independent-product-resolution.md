# ADR 0004: Creator Matching and Independent Product Resolution

Date: 2026-12-01

Status: Proposed

## Context

[Phlex #1094](https://github.com/Framework-R-D/phlex/issues/1094) asks whether a
product selector should match a product creator's plugin label, algorithm name
component, or whole node name. Matching either component makes `reco` match
`reco:find_hits`, `other:reco`, and unqualified `reco`. (In the updated domain
vocabulary, **node name** is the whole `algorithm_name` or
`plugin_label:algorithm_name`, whereas **algorithm name** refers specifically to
the required unqualified component rather than the whole node name.) A separate
problem arises when an implicit provider that was created for one input is used
to satisfy another input without resolving that request independently.

The [Phlex #391 agreement][issue-391] treats multiple resolved products as a
graph-initialization error, whereas the [#506 meeting notes][discussion-506]
say that any products matching a selector with no layer criterion are presented
to the node, explicitly contrasting this with multiple matches being ambiguous.
The implications for layer and path ambiguity remain open, not a decision of
this proposal.

## Proposed Decision

- In C++, `product_selector::creator` is to be an
  `std::optional<phlex::experimental::node_name>`. If omitted, it imposes no
  creator filter. If supplied, it compares by whole-name equality against the
  product's recorded **product creator**:
  - For a product created by a computational node, the product creator is that
    node's **node name**.
  - For a brand-new product introduced by a provider (not reconstituted from a
    prior Phlex stage), the provider supplies the product creator (for example,
    through `.output_product(creator, ...)` or `provider_bundle::spec`);
    providers themselves do not have graph node names ([Phlex #1183][pr-1183]).
  - A provider that reconstitutes a persisted product from a file is *never* its
    creator; it preserves the product's recorded creator.
  An unqualified node name (`algorithm_name`) has no plugin label; it does not
  match any qualified node name (`plugin_label:algorithm_name`), and the
  consumer's plugin label is not inferred. The `product_specification`
  invariants of [ADR 0001][adr-0001]—including the required **product creator**
  and exact specification equality—are unchanged.
- Apply the same meaning in C++, configuration, and Python, without falling back
  to matching either component. For example, a consumer that meant the creator
  `reco:find_hits` must now name it explicitly. If it meant any creator under
  `reco`, there is no equivalent creator criterion in this decision. Report whole
  candidate product creators in lookup diagnostics where available.
- Preserve the `product_store` creator invariant across provider execution. All
  products in a single `product_store` share the same `(product creator, stage,
  data_cell_index)`, and `product_store::source()` (a legacy C++ accessor name
  for the product creator) must report that original product creator (providers
  do not have execution node names or generated collision-fallback names after
  [Phlex #1183][pr-1183]).
  Multiple `product_store` messages in a job may share the same `(product
  creator, stage, data_cell_index)` when distinct products of one original
  creator are reconstituted independently by separate providers; those products
  must remain distinguishable by product suffix, concrete data-product type, or
  both, and assembling a graph whose providers would yield indistinguishable
  products must fail with a meaningful diagnostic.
- Resolve every input independently. Given the same available products and
  applicable lookup and ambiguity rules, resolving another input first must not
  change the result. When an input reaches implicit-provider lookup, query every
  configured source independently for that input; do not substitute a previous
  provider or the selector that first caused its creation for source lookup.
- After independent resolution, inputs may share an implicit provider only when
  they resolve to the same source and the same product metadata (creator, suffix,
  layer, and stage) and exact concrete type. Equal advertised metadata from
  different sources does not establish common provenance or justify sharing.
  Preserve the existing layer and index-routing behavior and multi-path provider
  workflows; sharing must not discard routes required by an input.
- Repeated source queries must be safe and stable for the same input and
  available source state. For the same source and product, the source is
  responsible for returning equivalent provider callable behavior and consistent
  concurrency limits across queries, even if the callable objects differ.

For example, if one observer requests `reco:find_hits` and another omits its
creator criterion, the second observer must still report ambiguity if both
`reco:find_hits` and `other:find_hits` are competing matches under the applicable
lookup rules. The result is the same whichever observer is resolved first.

Comparing two product selectors is not the same as resolving an input against
available products. Considering only the `creator` field, a selector that omits
`creator` matches every creator matched by a selector that supplies one, but not
the reverse; two selectors that each supply a `creator` field match the same
creators if and only if their `creator` fields are equal. That comparison must
not stand in for resolving an input against the products' recorded metadata.

### Scope and current limitations

This proposal changes neither layer/path ambiguity policy nor lookup precedence
between computational and provider products. It does not prescribe rejecting
multiple paths, filtering layers earlier in lookup, or restricting a provider to
one path. The [Phlex #398 agreement][issue-398] associates a transform result
with every unrelated input layer; this proposal does not reinterpret that
agreement or decide whether those associations are separate lookup candidates.

The merged baseline at Phlex `a3ea361c` matches either creator component
(`phlex/core/product_selector.cpp`); uncommitted work in the inspected checkout
already changes that behavior. Neither the worktree nor this ADR establishes a
merged implementation of the proposal. The baseline's implicit-provider reuse
can bypass source lookup for later inputs (`phlex/core/make_computational_edges.cpp`).

## Deferred Questions

Explicit wildcard matching may be added later. It must distinguish a creator with
**no plugin label** from a selector that accepts **any plugin label**. Upstream
renamed `phlex::experimental::algorithm_name` to `node_name`; whether selector
or observer types should be split further remains deferred. Resolving the redundant creator storage in `product_store` (between
`product_store::source()` and per-entry `product_specification::creator()`,
[#1144][issue-1144]) and aligning the C++ `source()` accessor name with
**product creator** ([#1143][issue-1143]) are also deferred to separate issues.
Layer/path ambiguity, including how #391 and #506 fit together, and unresolved
provider index routing ([#1082][issue-1082]) require separate design. FORM
product-layer discovery is also deferred.

The current FORM source can use different names to read a stored product and to
advertise it in the graph (`form/form_source.cpp`): this alias is an existing
limitation, not evidence that the stored creator is preserved. This ADR does not
assume it has been fixed or prescribe a migration for such configurations.
Ultimately the writer should preserve each product's creator and stage and
support multiple independently provided `product_store` messages sharing a
`(product creator, stage, data_cell_index)` without requiring a single `write()`
call per cell (`form/form_module.cpp`, `form/form/form_writer.cpp`,
[#1145][issue-1145]). Neither
that deferred FORM work nor the source alias limitation changes `phlex::core`'s
distinction between a product's creator and a provider that reconstitutes it.

Exact concrete-type matching and immutable complete specifications are separate
future goals in [proposed ADR 0005][adr-0005], not changes to the accepted
type rules of ADR 0001 in this issue's scope.

[adr-0001]: 0001-naming-and-product-specification-invariants.md
[adr-0005]: 0005-exact-concrete-product-type-identity.md
[issue-391]: https://github.com/Framework-R-D/phlex/issues/391#issuecomment-4034321916
[issue-398]: https://github.com/Framework-R-D/phlex/issues/398#issuecomment-4048454395
[issue-1082]: https://github.com/Framework-R-D/phlex/issues/1082
[issue-1143]: https://github.com/Framework-R-D/phlex/issues/1143
[issue-1144]: https://github.com/Framework-R-D/phlex/issues/1144
[issue-1145]: https://github.com/Framework-R-D/phlex/issues/1145
[pr-1183]: https://github.com/Framework-R-D/phlex/pull/1183
[discussion-506]: https://github.com/orgs/Framework-R-D/discussions/506#discussioncomment-16522667
