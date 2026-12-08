Data Organization
=================

This section provides a conceptual overview of *data products*, *data cells*, *data layers*, and *data-layer hierarchies*, as defined in :need:`DUNE 85` :need:`DUNE 86` :need:`DUNE 87` :need:`DUNE 88`.
In addition, we discuss *data-product families* and *data-cell families*.
This section aims to establish a mental model for how all of these concepts facilitate scientific workflows without delving into implementation specifics.

:term:`Physical data products <Physical data product>` are real-world entities like raw detector readouts, calibration information :need:`DUNE 40`, or derived physics quantities, such as collections of hits.
:term:`Data-product concepts <Data-product concept>` are abstractions that capture the computationally-relevant aspects of physical data products.
:term:`Concrete data products <Concrete data product>` are programming-language objects that represent physical data products; :term:`concrete data-product types <Concrete data-product type>` are the types of these objects.
:numref:`data-product-relationships` shows how each of these aspects are related to each other for a real-world collection of hits.
A single data-product concept may have multiple concrete representations (e.g., different in-memory layouts or language bindings).


.. graphviz:: data-products.gv
   :caption: The data-product terminology for the physical data product "hits", and the relations between the terms.
   :name: data-product-relationships

A :term:`data layer` is an experiment-defined level of aggregation of data products.
Some example data layers are `Run`, `Subrun`, `Spill`, and an interval of validity for some flavor of calibration.
Each Phlex job includes a `Job` data layer at the top of the data-layer hierarchy.
A data cell is a collection of concrete data products, associated with a data layer.
A data-cell family is a family of data cells that are in the same data layer.
The `Job` layer always includes a single data cell.
:numref:`data-organization` illustrates the relationships between all of these.

.. graphviz:: data-organization.gv
   :caption: The data organization corresponding to part of :numref:`workflow`.
             The framework-provided `Job` data layer and three different user-defined (not special to the Phlex framework) data layers are shown: `Run`, `Spill`, and `APA`.
             Rectangles with labels :math:`\textsf{Run}_i`, :math:`\textsf{Spill}_{i,j}`, and :math:`\textsf{APA}_{i,j,k}` represent data cells.
             The pale green rectangles show two data-cell families; these are identified as families because they are the result of executing the :mathfunc:`unfold(into_apas)` node shown in :numref:`workflow`.
             A solid line from one data cell to another data cell represents a logical association between the two data cells.
             Each dashed line between a data product and a data cell (e.g., between :math:`\textsf{Waveforms}_{1,1,1}` and :math:`\textsf{APA}_{1,1,1}`) indicates that the data product is logically contained by the data cell (see text).
             Each pale purple rectangle indicates the data-product family created by unfolding each :product:`SimDepos` object as shown in :numref:`workflow`.
   :name: data-organization

In :numref:`data-organization`, the `Run` data layer exists, but as no algorithm in :numref:`workflow` requires any data products from a `Run` data cell, the framework does not create any data-cell families corresponding to the `Run`.

Data Products
-------------

Data products are entities that encapsulate processed or raw data, of all kinds, separate from the algorithms that create them :need:`DUNE 110`.
They serve as the primary medium for communication between algorithms, ensuring seamless data exchange across processing steps :need:`DUNE 111`.
They are associated with (rather than containing) metadata and provenance information that describe how the data products were created :need:`DUNE 121`.
They are not tied to specific hardware or algorithm implementations, ensuring independence and reproducibility :need:`DUNE 63`.
They are also not tied to any specific IO back end, but must support reading and writing with both ROOT :need:`DUNE 74` and HDF5 :need:`DUNE 141`.
They enable the framework to present data produced by one algorithm to subsequent algorithms, supporting iterative and chained processing workflows :need:`DUNE 20`.

Structure and Representation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The in-memory layout of a data product is determined by its type in the specified programming language.
Phlex does not require that the in-memory representation of a data product shall be the same as its persistent representation :need:`DUNE 2`.
In general, a single conceptual data product can be represented by multiple programming language types.
This includes representing a single conceptual data product in multiple supported programming languages.

The framework provides the ability to determine the memory footprint of each data product :need:`DUNE 154`.

Defining Data Product Types
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Data product types are not defined by the framework.
Framework users are expected to define their own data product types :need:`DUNE 85`.


Data Layers, Data Cells, and Families
-------------------------------------

As illustrated in :numref:`data-organization`, data products are organized into user-defined data cells, families, layers, and hierarchies, supporting varying levels of granularity :need:`DUNE 86` :need:`DUNE 87` :need:`DUNE 88`.
They can be unfolded into finer-grained units, enabling detailed analysis or reprocessing at different scales :need:`DUNE 43`.
This provides the ability to process data too large to fit into memory at one time :need:`DUNE 25`.

.. admonition:: Logical vs. in-memory containment

    From a mathematical perspective, data cells *logically* contain data products.
    It is from this mathematical viewpoint that a data product equivalently *belongs to*, *is associated with*, *is contained by*, *is in*, or *is a member of* one or more data cells.

    This does not mean, however, that the framework must represent a given data cell as an object that keeps all of its logically-contained data products in memory at one time.
    The framework program owns the in-memory instances of data products rather than data-cell objects or user-defined algorithms.

    The framework program, therefore, controls the in-memory lifetimes of data-product instances and may retain in memory only those instances necessary for performing a particular task (see :numref:`ch_conceptual_design/data_organization:Data Product Management`).
    This has two consequences:

    - a data product may logically belong to a data cell even if it does not reside in memory, and
    - data products that logically belong to the same data cell may be released from memory at different times, according to the downstream work that requires each data product.


Data Product Management
-----------------------

For Phlex to appropriately schedule the execution of operators and manage the lifetimes of data products, all data products returned by algorithms are managed by the framework (see :numref:`ch_conceptual_design/algorithms:Return types`).
Read-only access to input data products is provided to algorithms :need:`DUNE 121` :need:`DUNE 130`.
Read-only access to a data product must not mutate it.
Data products that are intended to be written out are sent to the IO system as soon as they are created :need:`DUNE 142`.

Data products are removed from memory as soon as possible after they are no longer needed for writing or by any remaining downstream work in the data-flow graph :need:`DUNE 142`.
In particular, the framework retains a data product while it is needed by a scheduled or executing algorithm, or by a preserver that is writing it.
To illustrate, consider the data product :math:`\textit{GoodHits}_{3,5,9}` created by the `PulseHitFinder` transform node in :numref:`workflow`.
The data product is used by five downstream nodes:

- the `OverlapAwareTrackFinder` window node,
- the `SpillEnergyAccumulator` fold node,
- the `HighEnergyHitSelector` filter node,
- the `HitQAMonitor` observer node, and
- the `preserve(GoodHits)` preserver node.

The `HighEnergyHitSelector` filter examines :math:`\textit{GoodHits}_{3,5,9}` to determine whether to propagate it to the `HitQAMonitor` observer node.
If it does, the framework retains the data product until `HitQAMonitor` has completed.
After the remaining downstream nodes have completed execution, the framework releases :math:`\textit{GoodHits}_{3,5,9}` from memory.
The mechanism by which this happens is described in :numref:`ch_technical_design/data_product_management:Data Product Management`.

Data Product Identification
---------------------------

Each data product is associated with a specific set of metadata describing the algorithms and configurations used in their creation.
These metadata allow that creation to be reproducible :need:`DUNE 122`.
The metadata are stored along with the data in the framework output file, and the IO interface allows access to the metadata :need:`DUNE 121`.

The data products created by an algorithm are associated with metadata that identify the algorithm that created them.
Such metadata include:

- the :term:`product creator`, the :term:`node name` recorded as the origin of the data product
- an identifier for the *data cells* with which the data product is associated (e.g. `Spill`, `Run`, `Calibration Interval`, or other experiment-defined layer)
- the *stage name*, which identifies the producing Phlex processing stage and distinguishes its products from otherwise identically labeled products of other stages
- an individual *suffix* for the data product (which may be empty), to distinguish between multiple products of the same type created by the same algorithm.

In addition to these metadata, a data product is also specified by its *type*.
The stage name labels product provenance, not an individual execution attempt; equivalent retries of the same stage can use the same stage name.

The metadata are stored in the framework output file, and the IO interface allows access to the metadata :need:`DUNE 121`.

The metadata are also used in data product lookup, to specify which data products are to be provided as inputs to an algorithm.
Lookup uses the recorded creator; it does not assign a new name. Retrieving a stored product does not change who created it.
The algorithms are configured to identify the inputs in which they are interested by selecting on  any of the metadata defined above, as well as by the programming language types of their inputs.
