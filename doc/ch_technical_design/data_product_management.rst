Data Product Management
=======================

.. todo::
   - Data cell definitions
   - Data family definitions
   - Data product definitions
   - Describes what data products should be used/created by an algorithm
   - Describes how the :math:`\textit{label}` operator can be used (as described in :numref:`ch_conceptual_design/supported_hofs:Supported Higher-Order Functions`)


Specifying Families
-------------------

As discussed in :numref:`ch_conceptual_design/registration:Framework Registration`, the input family to a HOF is specified via a :cpp:`family(...)` clause, where the ellipsis is replaced by a *family specification*.
One of the specifications provided is :cpp:`product_selector{.suffix = "good_hits", .layer = "spill"}`, which indicates that a family should be formed from data products labeled :cpp:`"good_hits"` from each :cpp:`"spill"` data layer.

Input Family Specification
--------------------------

A family specification contains one or more *product specifications* and zero or more *resource specifications*, expressed in EBNF grammar [Wiki-EBNF]_ as:

.. productionlist::
    input_family_spec : `input_product_specs` | `input_products` "," `resources`
    input_product_specs : Product | Product "," (`input_product_specs` | `resources`)
    input_products : Product | Product "," `input_products`
    resources : Resource | Resource "," `resources`

where :cpp:`Product` and :cpp:`Resource` specify a single product and a single resource, respectively.

In the code examples that follow, the bracketed term `<input_family_spec>` will refer to any specification allowed in the :cpp:`family(...)` clause.
The specifications for :cpp:`Product` and :cpp:`Resource` depend on the computing language of the algorithm and are defined elsewhere.

.. todo::

    Where will be define the :cpp:`Product` and :cpp:`Resource` specifications, and what are they?

Output family specification
---------------------------

.. productionlist::
    output_family_spec : ProductOutputSpec | ProductOutputSpec "," `output_family_spec`



Semantics and lookup policy for `product_selector`
--------------------------------------------------

The C++ :cpp:`product_specification` holds the creator, suffix, and type used as an exact key within a product store.
The complete identifying context also includes the layer and data-cell context and the processing stage.
The creator is required; the suffix is either explicitly empty or named. An unspecified type is an exact value, not a wildcard.
The textual form is ``creator/suffix``, including the slash in ``creator/`` for an empty suffix. The type is not serialized by that text form.

A :cpp:`product_selector` is a set of matching criteria, not an exact product key.
An omitted suffix criterion accepts any suffix, :cpp:`.suffix = ""` matches only an empty suffix, and a named suffix matches only the same name.

.. _selector-creator-matching:

Creator matching
^^^^^^^^^^^^^^^^

Proposed ADR 0004 for `Phlex #1094 <https://github.com/Framework-R-D/phlex/issues/1094>`_ would match a supplied creator criterion against the whole :term:`node name` of the :term:`product creator` recorded in the product specification, not the name of a node that only reconstitutes the product.
For example, ``reco:find_hits`` identifies a qualified creator; ``find_hits`` identifies only the unqualified creator of that name.
Omitting the creator criterion imposes no creator filter, but omitting a plugin label within a supplied name does not act as a wildcard.
Explicit wildcard matching is deferred.
The merged baseline described by the issue matches either name component; the proposal would replace that behavior without a fallback.
An inspected framework checkout contains uncommitted work toward exact matching; this is not evidence that the proposal has been merged.

Layer and ambiguity
^^^^^^^^^^^^^^^^^^^

An omitted layer criterion imposes no layer filter where omission is supported. That does not guarantee that a provider with an unresolved input layer will receive indices from all layers: the current unresolved route receives no concrete indices. See `Phlex #1082 <https://github.com/Framework-R-D/phlex/issues/1082>`_.

The current producer catalog rejects competing matches that differ in producer node name, suffix, or structurally compared type. It can accept several candidates with the same node name, suffix, and type, whose layers may differ.
Adding a criterion can resolve some ambiguities, but ADR 0004 does not change layer filtering, routing, or lookup precedence.
The broader concept-aware policy in the `Phlex #391 agreement <https://github.com/Framework-R-D/phlex/issues/391#issuecomment-4034321916>`_ is a design target, not a claim about the current catalog; the `#506 meeting notes <https://github.com/orgs/Framework-R-D/discussions/506#discussioncomment-16522667>`_ contrast an absent-layer query presenting any matching products with treating multiple matches as ambiguous.
How these sources apply to layer and path ambiguity remains open, including how to distinguish product matches from routes and cell associations.
The `Phlex #398 agreement <https://github.com/Framework-R-D/phlex/issues/398#issuecomment-4048454395>`_ on a transform result associated with every unrelated input layer is unchanged.
Separate inputs may intentionally select the same product; this does not mean one input can silently choose among ambiguous matches.

Proposed ADR 0005 separately describes a future exact concrete-type identity and matching contract; it is not the accepted structural :cpp:`type_id` equality of ADR 0001 or an implemented change.

Data-layer semantics for transforms
-----------------------------------

If a transform algorithm receives input data products from unrelated data layers (data layers in different hierarchy paths) , the data product created by the algorithm will be associated with every input data layer.

Identifier restrictions in product specifications
--------------------------------------------------

A Phlex :term:`identifier` starts with an ASCII letter and contains only ASCII letters, digits, or underscores after that. C++ and Python keywords are allowed.
This rule applies to each named component of a :term:`node name` (:term:`plugin label` and :term:`algorithm name`), a non-empty suffix, a stage name, and a data-layer name element. An absent plugin label and an explicit empty suffix are not identifiers.
A qualified node name is ``plugin_label:algorithm_name``; an unqualified node name is ``algorithm_name``. See ADR 0001 for the distinction between construction, validation, and matching.

``CURRENT`` is lexically valid and can stand for the current stage in selectors and explicit provider output declarations.
It is reserved rather than a valid name for the running stage or a stage advertised by an implicit provider.

Borrowed conversion results
---------------------------

A borrowed conversion result refers to storage owned by the input product. Keeping the result object or its data-cell index alive does not keep that storage alive.
The conversion record's declaration alone does not retain the source. The explicit path under review does not extend source lifetime on behalf of a borrowed result.
Proposed ADR 0003 would retain the input store only for borrowed results, including across chains of borrowing conversions. This would be a lifetime guarantee, not a provenance field.

.. only:: html

   .. rubric:: References

.. [Wiki-EBNF] https://en.wikipedia.org/wiki/Extended_Backus-Naur_form
