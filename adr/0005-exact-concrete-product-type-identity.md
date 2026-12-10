# ADR 0005: Exact Concrete Product Type Identity

Date: 2026-12-02

Status: Proposed

## Context

The [accepted ADR 0001](0001-naming-and-product-specification-invariants.md)
allows `product_specification` to be constructed with an unspecified type and
to have its type set, replaced, or cleared. Its equality and hash use normal
`type_id` equality, which compares structural information: distinct concrete
C++ types can therefore compare equal. These are accepted rules, not merely
implementation accidents.

For safe product lookup and provider sharing, the intended future identity must
distinguish concrete types even when their structural descriptions agree. This
proposal explicitly conflicts with those parts of ADR 0001. It is not accepted,
does not supersede or change ADR 0001's accepted status, and is not part of the
implementation scope of [ADR 0004](0004-creator-matching-and-independent-product-resolution.md)
or [Phlex #1094](https://github.com/Framework-R-D/phlex/issues/1094).

## Proposed Goals

- A supplied concrete C++ type selector matches only the same concrete type.
  Specifications with otherwise identical identifying fields but different
  concrete types compare unequal. Equality, ordering, and hashing must agree
  with this exact identity, not structural `type_id` equality.
- A complete `product_specification` requires a known concrete type at
  construction, and its identity-bearing fields cannot subsequently be changed.
  Partial configuration and name text can omit the type, but must remain a
  separate incomplete description until type resolution constructs a complete
  specification. The current `creator/suffix` text is not a lossless typed
  specification.
- Until future concept-only selection is designed, resolve registered graph
  inputs by their concrete type, normally derived from the registered callable,
  even when the initial configuration omits it. This does not decide the future
  concept matching or automatic translator placement described in
  [ADR 0002](0002-concept-translation-registration-and-identity.md).
- Validate at the type-erased provider boundary that the supplied product value
  has the declared concrete type; mismatches must be reported rather than
  entering the product store under a misleading specification.
- Prefer `concrete_product_id` (`std::type_index`) for in-process concrete-type
  identity. Its use is not a persistent naming scheme: portable, durable type
  naming and cross-process or file compatibility are deferred.

## Type State and Migration

Unknown concrete type and a known concrete type without a valid structural
`type_id` are different states. In the inspected framework revision `a3ea361c`,
`type_id{}` has no recorded RTTI; `make_type_id<T>()` can record RTTI for an
unsupported non-aggregate class while `valid()` is false. Thus `valid()` alone
cannot distinguish those states, and calling `exact_type()` or `exact_compare()`
on an unknown type dereferences absent RTTI. A future representation or API
must make concrete-type presence explicit and check it before use; a known type
must not become a wildcard solely because its structural description is invalid.
See `../srcs/phlex/phlex/model/type_id.hpp` and
`../srcs/phlex/phlex/model/data_product_concept.hpp` from the repository root.

Adoption would require a separate decision and coordinated migration of parsers,
registration, selectors, stores, providers, and tests. In particular, callers
currently relying on type mutation or incomplete specifications must retain a
partial description until the concrete type is known. No persistent format,
compatibility policy, or implementation schedule is chosen here.
