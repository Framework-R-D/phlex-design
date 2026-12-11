Translators
===========

A translator function translates an object of one :term:`concrete data-product type <Concrete data-product type>` into an object of a different concrete type that models the same :term:`data-product concept <Data-product concept>`.
A translator node runs such a function in the computational graph.

A single data-product concept may have multiple concrete representations (e.g. different language bindings, GPU- and CPU-friendly layouts).
Conversely, a single concrete type may model multiple data-product concepts. For example, a :cpp:`double` alone does not tell the framework whether a value represents protons on target or an energy measurement.

Translator nodes are automatically inserted into the graph as necessary, based on the concepts and concrete types of the requested and available products.
