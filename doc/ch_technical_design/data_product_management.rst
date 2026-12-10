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

1. Only the data-product concept will be unconditionally required, and that could be calculated by the framework.
2. It is a framework-graph initialization error if the `product_selector` object resolves to multiple data products.
3. Ambiguities can be resolved by specifying additional fields.
4. This implies that a working Phlex job may fail once a user adds another data product whose specification matches an existing `product_selector`.
5. Duplicate specifications, as resolved from `product_selector` objects, of the same input data product will be allowed.
6. A `product_selector` with an absent layer specification implies that any data products matching the query will be presented to the node.
7. The data layers of data products processed by an algorithm do not necessarily need to be known before forming the data-flow graph.
8. If the fields in the `product_selector` are sufficient to unambiguously connect one node to another, the data layer does not need to be known ahead of time.
9. The user must specify a product's data layer, or equivalent disambiguating information using other `product_selector` fields, to guarantee that only products associated with that layer will be processed.

Data-layer semantics for transforms
-----------------------------------

If a transform algorithm receives input data products from unrelated data layers (data layers in different hierarchy paths) , the data product created by the algorithm will be associated with every input data layer.

Identifier restrictions in product specifications
--------------------------------------------------

A Phlex :term:`identifier` starts with an ASCII letter and contains only ASCII letters, digits, or underscores after that.
This rule applies to each named component of a :term:`node name` (:term:`plugin label` and :term:`algorithm name`), a non-empty suffix, a stage name, and a data-layer name element. An absent plugin label and an explicit empty suffix are not identifiers.
A qualified node name is ``plugin_label:algorithm_name``; an unqualified node name is ``algorithm_name``. See ADR 0001 for the distinction between construction, validation, and matching.

``CURRENT`` is lexically valid and can stand for the current stage in selectors and explicit provider output declarations.
It is reserved rather than a valid name for the running stage or a stage advertised by an implicit provider.

.. only:: html

   .. rubric:: References

.. [Wiki-EBNF] https://en.wikipedia.org/wiki/Extended_Backus-Naur_form
