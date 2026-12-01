# ADR 0004: Creator Matching and Independent Product Resolution

Date: 2026-12-01

Status: Proposed

## Context

[Phlex #1094](https://github.com/Framework-R-D/phlex/issues/1094) asks whether a
product selector should match a creator's plugin label, algorithm component, or
both. Matching either component makes `reco` match `reco:find_hits`, `other:reco`,
and unqualified `reco`. A separate problem arises when an implicit provider that
was created for one input is used to satisfy another input without resolving
that request independently.

## Proposed Decision

- In C++, `product_selector::creator` is to be an
  `std::optional<phlex::experimental::algorithm_name>`. If omitted, it imposes no
  creator filter. If supplied, it compares by whole-name equality against the
  product's recorded creator. This is the `algorithm_name` of the node that
  created the product, not a separate name assigned for lookup. A provider that
  creates a new product is its creator; a provider that only retrieves an existing
  product does not replace its creator. An unqualified name has no plugin label;
  it does not match any qualified name, and the consumer's plugin label is not
  inferred. The required creator and exact product-key rules of
  [ADR 0001][adr-0001] are unchanged.
- Apply the same meaning in C++, configuration, and Python, without falling back
  to matching either component. For example, a consumer that meant the creator
  `reco:find_hits` must now name it explicitly. If it meant any creator under
  `reco`, there is no equivalent creator criterion in this decision. Report whole
  candidate creator names in lookup diagnostics where available.
- Resolve every input independently. Given the same available products and lookup
  rules, resolving another input first must not change a match, a no-match result,
  or an ambiguity result. Once inputs independently resolve to the same product,
  they may share an implicit provider. A previously selected provider or the
  selector that first caused it to be created is not a reason to choose it.

For example, if one observer requests `reco:find_hits` and another omits its
creator criterion, the second observer must still report ambiguity if both
`reco:find_hits` and `other:find_hits` are competing matches under the applicable
lookup rules. The result is the same whichever observer is resolved first.

Comparing two selector criteria is not the same as resolving a product. On the
creator field alone, an omitted criterion admits everything a supplied criterion
admits, but not the reverse; two supplied criteria admit the same creators only
if equal. That comparison must not stand in for resolving an input against
the product's recorded metadata.

## Deferred Questions

Explicit wildcard matching may be added later. It must distinguish a creator with
**no plugin label** from a selector that accepts **any plugin label**. This ADR
does not choose wildcard syntax or scope. It also does not settle cross-layer
ambiguity, lookup precedence between computational and provider products, or
whether to rename or split `algorithm_name`. The current FORM source can use
different names to read a stored product and to label it in the graph. That is
current implementation behavior, not a separate creator in this design. This
ADR does not prescribe a migration for such configurations.

[adr-0001]: 0001-naming-and-product-specification-invariants.md
