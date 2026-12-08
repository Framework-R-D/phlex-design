Program Startup
===============

At program startup, the application reads a configuration document that specifies the workflow to be executed.
The configuration document specifies the modules and sources to be loaded, and provides configuration parameters for each.
Optionally, the configuration document also specifies which data products are to be written to the output.
Optionally, the configuration document also specifies what input file or files are to be read, including both physics data files (e.g. ROOT or HDF5 files in the framework's format) and ancillary data files (e.g GDML files specifying a geometry).
The configuration document also specifies the configuration of a *driver*, which determines which data cells will be processed by the program.
[#incomplete-config-list]_

Loading each module creates one or more *computational* nodes.
Computational nodes are the nodes that do physics reconstruction or simulation tasks, as opposed to the reading and writing of data.
Loading each source creates one or more *provider* nodes to be assembled into the data-flow graph.
Provider nodes are the nodes that either read data products or create data products from an input that is only a data cell index.
Once the computational and provider nodes have been created, the graph assembly begins.

The following sequence describes the target design for concept-aware matching and automatic translator insertion, not a capability of the explicit translator path under review.
That path already supplies an explicitly registered node to the ordinary catalog; the graph builder does not yet use concept conversion records to satisfy an unmatched input.
See :ref:`translator-node-execution` for the distinction.

First, computational nodes whose output data products satisfy the input requirements of other computational nodes are connected forming a graph.
For each input port on each computational node, a search for a matching output port on another computational node is performed.
Each input port has an associated :term:`product creator`, product suffix, data layer, concrete data-product type, and data-product concept.
For a successful match, there must be a match for the product creator, product suffix, data layer, and data-product concept.
If the concrete data-product type of the output matches the input, then the ports are connected.
If the concrete types do not match, then a translator node can be inserted to convert the output concrete type to the required input concrete type.

Next, any input ports that remain unsatisfied after this initial connection step are resolved by connecting them to provider nodes.
A similar matching process is performed to connect the remaining input ports to the output port of each configured provider node.

For any input port that still remains unconnected, the framework determines whether a provider that reads from IO (possibly in combination with a data-product translator) can supply the required product.
If so, the necessary provider and translator nodes are created and added to the graph.
If no means of satisfying a required input port can be found, program startup fails, as the data-flow graph cannot be made complete.

Finally, for any created data products that the configuration specifies should be written to the output, a preserver node is created.
The preserver node is connected to the computational node that produces the data product, and is configured to write that data product to the output.

Graph assembly and startup-time matching
----------------------------------------

1. The program startup design will connect output ports and input ports by an edge when the input-port `product_selector` matches the data product of the output port.
2. The framework must be able to detect cycles among computational nodes.
3. User-friendly error messages must be provided for misconfigurations.

Independent input resolution
----------------------------

Under proposed ADR 0004, each node's :term:`input resolution` would depend on the available products and the applicable lookup rules, not on the results of resolving other nodes' inputs.
For example, if two products compete to satisfy an input, it remains ambiguous even if another node has already selected one of them.
When an input reaches implicit-provider lookup, every configured source would be queried for that input, even if another input has already caused a provider to be created.
After independent resolution, inputs may share a provider for the same source, product metadata, and exact concrete type; products from different sources must not be conflated merely because their advertised metadata agree.
Repeated source queries must be safe and stable, and the source is responsible for equivalent callable behavior and consistent concurrency for the same product.
This is a proposed requirement, not a guarantee of the current implicit-provider implementation.
Layer and index-routing behavior, multi-path provider workflows, and lookup precedence between tiers remain unchanged; layer/path ambiguity is a separate open design question.

.. rubric:: Footnotes

.. [#incomplete-config-list] This list does not describe all the configuration options.
