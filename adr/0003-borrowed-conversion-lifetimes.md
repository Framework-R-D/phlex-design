# ADR 0003: Borrowed Conversion Lifetimes

Date: 2026-11-20

Status: Proposed

## Context

A conversion can return an object that owns its backing storage or a view that
refers to the input product's storage. Owning the returned view object or
sharing its data-cell index does not keep the input data alive.
[Phlex #1002](https://github.com/Framework-R-D/phlex/pull/1002) at `d423ab52`
records `owned` or `borrowed` without enforcing it. The explicit node in
[Phlex #1003](https://github.com/Framework-R-D/phlex/pull/1003) at `c5ce994b`
does not retain the input store for the lifetime of the result. Neither open PR
makes a borrowed conversion safe after its input is released.

## Proposed Decision

Require the registrant to declare whether the result owns its storage or
borrows from the input. For a borrowed result, the output store retains shared
ownership of the entire input store for as long as the result can be used. A
chain of borrowed conversions retains the backing stores transitively. For an
owned result, do not retain the input store for the result's data lifetime.
The declaration does not protect unrelated storage captured by a callable and
does not describe provenance. Inherited metadata must have a valid lifetime
even when an owned result does not retain its input store.

## Consequences and Alternatives

Conditional whole-store retention supports zero-copy views without retaining
inputs for every conversion. It can pin unrelated products in the same store,
and a chain can keep several stores alive. Always retaining inputs would make
unrelated lifetimes longer even for owning results; requiring an owning copy
would disallow views. Finer-grained retention could reduce memory use but would
require the framework to know which storage backs each result.

Before calling this implemented, verify that borrowed results survive release
of the caller's input reference, owned results do not pin the input, and a chain
keeps and releases its backing stores as expected. This draft preserves Decision
6 of the [translator OpenSpec design](../openspec/changes/translator-type-conversion/design.md)
without depending on that planning artifact.
