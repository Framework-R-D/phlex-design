Glossary
========

.. glossary::
    :sorted:

    Algorithm
        A user-defined function registered for execution by the framework.

        Algorithms often serve as operators in a higher-order function.

    APA
        **A**\ node **P**\ lane **A**\ ssembly, a physical far-detector unit comprising thousands of wires as a planar slice.

    Backward compatibility (persisted data)
        The ability to construct the in-memory representation of data from persisted information derived from an earlier in-memory representation of those data.

    CHOF
        *See* :term:`Configured higher-order function`

    Configured higher-order function
        An entity created when registering an algorithm with the framework.

        The registration includes the algorithm's input/output data product requirements, the algorithm's resource requirements, and the higher-order function to which the algorithm serves as an operator.

    Data layer
        A group of data cells each of which has the same data layer label.

        A data layer is one node in a data-layer hierarchy.
        The top layer of the hierarchy is always the `Job`.
        All other layers are defined by the combination of the configuration of the framework job and the layers defined in the input data.
        By contrast, in *art* the data layers are `Run`, `Subrun`, and `Event`.

    Data-layer hierarchy
        A hierarchy of data layers.

        A data-layer hierarchy is an acyclic graph of relationships of logical containment.
        The top layer of the hierarchy is always the `Job`.
        All other layers in the hierarchy are defined by the combination of the configuration of the framework job and the layers defined in the input data.
        In *art*, the data-layer hierarchy is `Run`\ -\ `Subrun`\ -\ `Event`.

    Computational graph
         The portion of the workflow graph that performs the user-facing computations of the framework job.
         This does not include the portion of the workflow graph that performs input and output operations.

    Concrete data product
        An object managed by the framework and for which provenance information is recorded.

        A concrete data product is produced by an algorithm (or is recovered from storage or created by a provider) and can be passed as an input to other algorithms.
        Concrete data products determine the flow of execution of the graph of CHOFs configured in a framework program.

    Concrete data-product type
        The programming-language type of a concrete data product.

    Data-product concept
        An abstraction that captures the computationally-relevant aspects of a physical data product.

        A data-product concept can be modeled by multiple concrete data-product types.
        A physical data product can also be abstracted differently by distinct data-product concepts.

    Physical data product
        A real-world entity like a raw detector readout, some calibration information, or a derived physics quantity, such as a collection of hits.

        A particular physical data product may be represented by multiple concrete data products, possibly of different concrete data-product types.

    Product selector
        A value carrying criteria for matching product specifications. An omitted layer criterion matches any layer; a supplied layer name must be non-empty.

    Product specification
        The complete identifying description of a created data product, including a present, non-empty data-layer name.
        Its identifying metadata may be distributed across the product label and its data-cell context; a partial label alone is not the complete specification.

    Product creator
        The :term:`node name` recorded as the origin of a data product: the creating computational node's :term:`node name`, or the :term:`node name` supplied as creator when a provider introduces a new product.
        A provider that reconstitutes an existing product preserves its recorded creator and is never its creator.

    Input resolution
        Determining which available products satisfy a node's input :term:`product selector` and whether they can be used without ambiguity.

    Data cell
        A grouping of data products that is identifiable by the framework [#data-set]_.

        Each data cell has a data layer label, which indicates the type of the data cell.
        All the data cells of a given data layer are of the same type.
        All the data cells of a given data layer are identifiable by the same type of index, and each is identified by a unique index value.
        In *art*, individual `Run` objects, `Subrun` objects and `Event` objects are examples of data cells.

    .. The framework ecosystem is referenced in one of the requirements, so it's included in the glossary for even the conceptual design

    Framework ecosystem
        The ensemble of software delivered with the application framework.

    Identifier
        A non-empty string beginning with an ASCII letter and containing only ASCII letters, digits, and underscores thereafter; C++ and Python keywords are allowed.

    Node name
        The registered name of a node in a workflow graph: either an :term:`algorithm name` (``algorithm_name``), or a :term:`plugin label` and an :term:`algorithm name` separated by a colon (``plugin_label:algorithm_name``).
        It names the configured graph entity, not the function that implements it.

    Algorithm name
        The required unqualified :term:`identifier` component of a :term:`node name` (``algorithm_name`` in ``algorithm_name`` or ``plugin_label:algorithm_name``) [#algorithm-name]_.

    Plugin label
        The optional first component of a :term:`node name`.
        For a node registered by a configured component, it is the label the configuration gives that component under ``modules`` or ``sources``.

    Index set
        A mathematical set that provides the indexes of an indexed family.

        For the family :math:`a = [a_1, a_2, \dots, a_n] = \family{a}`, the index set :math:`\isetdefault` is the set :math:`\{1,\ 2,\ \dots,\ n\}`.

    Indexed family
        A collection of elements identified by an index from an index set.

        The term family is often used as a shorthand for indexed family.
        In *art* there was no direct representation of families.
        However, the sequence of *Events* processed by a given job is an example of a family of data cells.
        In a single *art* module, the sequence of event data products looked up by the module across all events is an example of a family of data products.

    Metadata
        Data that is ancillary to physics data.

    Module
        A compiled library that is dynamically loadable by the framework.

    Provenance
        A description of how the data were produced.

        Examples include product parentage, job configuration, and library versions.

    Reproducible
        Identical inputs produce identical results.

    Resource
        A non-data software or hardware component managed by the program that can be used by algorithms.

        Examples include:

        - CPU cores
        - CPU memory
        - GPUs
        - Network
        - Thread-unsafe utilities
        - Inference servers
        - Databases

    Translator
        A component that converts an object of one concrete data-product type to an object of another concrete data-product type that models the same data-product concept.

    .. The following definitions are needed for the supporting/subsystem design

    .. only:: not conceptual_design_only

        Algorithmic origin
            The unique identifier, version, and configuration of the algorithm responsible for the creation of a specific data product.

        Ancestral data
            The data used as input to the algorithm that produced the data at issue.

        Configuration canonical form
            The result of a transformation on a configuration that preserves the semantics of the configuration.

            All semantically identical configurations shall have the same canonical form.
            Any given configuration shall have exactly one canonical form (which may be syntactically identical to the original configuration).

        Data model
            A set of mechanisms enabling the definition, creation, identification, and organization of data products, as well as the relationships among them.

            The data model also specifies the mechanism for reading and writing persistable data products.

        Parentage
            The set of unique identifiers of each ancestral datum.

        Persistable data product
            A data product that can be read from and written to persistent storage.

.. rubric:: Footnotes

.. [#data-set] In earlier documentation, the term *data product set* was used for this concept.
.. [#algorithm-name] In earlier documentation, *algorithm name* referred to the entire :term:`node name` rather than only its unqualified :term:`identifier` component.
