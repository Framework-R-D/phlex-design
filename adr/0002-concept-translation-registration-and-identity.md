# ADR 0002: Concept Translation Registration and Product Identity

Date: 2026-11-20

Status: Proposed

## Context

A data-product concept can have several concrete representations, and a
concrete type can model several concepts. The [agreement in Phlex #404](https://github.com/Framework-R-D/phlex/issues/404#issuecomment-4033698987)
calls for automatic insertion of translator nodes between distinct concrete
types modeling the same concept. [Discussion #535](https://github.com/orgs/Framework-R-D/discussions/535)
records the goals of sharing a node for the same required translation and
discovering suitable translators without loading every translator plugin. Those
sources do not settle exact product metadata or what the catalog stores.

The current PRs are separate experiments. [Phlex #1002](https://github.com/Framework-R-D/phlex/pull/1002)
at `d423ab52` stores a name, an unchecked callable payload, and an owned or
borrowed declaration per ordered pair within a concept. It rejects same-type,
nonmember, and duplicate-pair registrations. [Phlex #1003](https://github.com/Framework-R-D/phlex/pull/1003)
at `c5ce994b` adds an explicit one-input, one-output node using the ordinary
consumer and producer catalogs. The node does not consult those records or
enforce concept membership. It reuses the input's data-cell index and message
identifier, but advertises the translator as creator and uses the registered
output suffix and its own execution stage. It records no separate translator
provenance. These open PRs are evidence of the alternative in code, not
acceptance of this proposal.

## Proposed Decision

Separate registration of a translation function from construction and placement
of a translator node. Register a name, a typed one-input, one-output callable,
and a result storage declaration against a named concept. Derive the ordered
pair from the callable's input and result types. Require distinct types and
prior membership of both in the concept. Reject a duplicate ordered pair rather
than selecting a translator by module load order. The reverse pair is independent.
Registration creates neither a graph node nor a producer catalog entry and does
not take an input selector or output suffix.

Enforce distinct types, prior membership, and non-duplication at the single
`data_product_concept` chokepoint so `translator_node` does not re-check those
invariants; typed registration also rejects identical source and target types at
compile time.

Treat a translation as another representation of the same logical product, not
as a new algorithmic origin. Preserve the input creator, suffix, cell and layer,
and stage; change the concrete type. Record the translator identity separately
as provenance, and do not record a non-owning reference to the input product
(stores own products by `unique_ptr`, so product-level sharing across stores is
not representable; data lifetime is handled at store granularity by
[ADR 0003](0003-borrowed-translation-lifetimes.md)). The translator node still
needs its own execution identity. As specified in
[ADR 0001](0001-naming-and-product-specification-invariants.md), the creator is
required; it may be plugin-unqualified, and the suffix may be empty.

## Consequences and Alternatives

An explicitly registered producer can use existing routing and catalog rules,
but its new product identity forces downstream selectors to name the translator
or its output. The proposed identity lets consumers ask for the original
product in the concrete representation they need. In return, any catalog that
supports these outputs must distinguish the execution node used for graph edges
from the original product's recorded creator and stage used for product matching.

Requiring prior membership makes module load order sensitive if a translator
plugin loads before the module that registers its concrete types with the
concept. Failures must report the concept name and the offending type so the
cause is unambiguous; if ordering proves burdensome in practice, whether
translator registration should add missing types can be revisited.

Verify registration and direct-node execution separately before integrating
automatic placement. One translation record per type pair does not deduplicate
runtime nodes: sharing a node also depends on which input product is bound.
Callable erasure and node construction, catalog and discovery formats, the
physical location of provenance metadata ([Phlex #879](https://github.com/Framework-R-D/phlex/issues/879)),
and persistence are follow-up decisions. The proposed lifetime rule is separate:
see [ADR 0003](0003-borrowed-translation-lifetimes.md).
