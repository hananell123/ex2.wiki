**DWGraph_Algo**
An implement of directed weighted_graph_algorithem
In this class, The implemented algorithms are   allow us to check the graph, and extract importend data like: connectivity, pathes between vertex ect'

**INIT** - builds a GRAPH ALGO that contains the data (shallow) of the given graph, so that we can run the algorithms it is necessary to perform the INIT operation first.

**Copy**- makes a deep copy of the graph and returns the same graph but at a new address

**Save/load** - You can save the given graph to memory and load previous saved graphs, this mathod use google json (Gson) seve/load format.

**getGraph** - return the Load graph as a DWGraph_DS