**edge**
**edge**
An implement of edge_data
Represent an directed weighted edge between two vertex in the graph.
the constructore are in the "connect" mathod in DWGraph_DS that requierd source & destenation vertex and weight for the edge.
Each vertex contains:
1. src & dest (int) - the source and the destenation of the edge

2. w - represent the weight of the edge

3. Info(String) -allows you to remember information and helps implement algorithms on the graph.

4. Tag(Int) -  is mainly used to implement algorithms (you can mark a edge with it).

6. getters & setters that allow to get and set the info,tag. the src & dest are constant and cannot be change. 
in addition to the interface we add setEdge_weight that enable to change the wieght of the adge without create new edge  with the same src & dest.