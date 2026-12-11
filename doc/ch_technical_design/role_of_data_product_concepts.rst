The Role of Data Product Concepts
=================================

A :term:`data-product concept <Data-product concept>` names an abstraction, not a particular in-memory representation of a data product.
A concept can be modeled by several concrete types, and a concrete type can model several concepts; these types are called members of the concept.
The concrete type alone therefore does not uniquely identify a concept.

Concept registration
--------------------

The framework provides an owning registry keyed by the immutable, non-empty name of each concept.
An existing concrete type can be associated with a concept without changing that type's definition.

A second call to the registration interface using the same name adds the new concrete types to the existing concept rather than replacing it.
Redundant additions of the same concrete type to a given concept are ignored.
Membership queries name the concept explicitly. There is no reverse lookup that chooses a preferred concept for a type.

Registry operations synchronize access made through the registry, not access through a concept pointer after lookup returns.
Callers must coordinate such access with registry writes and other mutation of the concept.

Translation records
-------------------

Translation records belong to the data-product concept whose concrete types they connect.
Each record contains the translation name, the payload for the translation function, and a declaration of whether the result owns or borrows its storage.
The record is keyed by the ordered pair of source and target concrete types. These types must be distinct and must both already model the concept.
A concept allows at most one record for each ordered pair; a translation in the reverse direction has its own record.
Duplicate concept registration merges concrete types, not translation records.

See :ref:`translator-node-execution` for how translator nodes execute translations.

.. todo::
   - Describe how IO uses and persists data-product concepts.
   - Describe how the IDL and code generation support data-product concepts.
   - Define the behavior when there is an attempt to register multiple translation functions for the same translation task.
