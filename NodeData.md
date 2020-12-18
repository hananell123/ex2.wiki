**NodeData**
An implement of node_data.
Represents a vertex in the graph.
Each vertex contains:
1. Key(Int) - obtained during the construction of the vertex in the graph (there are no 2 vertices with the same key)

3. Info(String) -allows you to remember information and helps implement algorithms on the graph

4. Tag(Int) -  is mainly used to implement algorithms (you can mark a vertex with it)

5. pos (geo location) - an object that contain 3 Coordinates (x,y,z) that represent the location of the vertex.

6. getters & setters that allow to get and set the info,tag,location ect'. the key is final and cannot be changed