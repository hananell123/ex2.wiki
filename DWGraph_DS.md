**DWGraph_DS**
An implement of directed weighted_graph
The graph is built on the HASHMAP structure that stores and retrieves each vertex according to its key. The structure is optimal so that it is possible to add and delete vertices & edges with a **minimum** of operations.

**Structure:**
1. Nodes - an HashMap that contain all of the vertex int the graph by <Node_key,NodeData> use to find Node by hes key in o(1).

2. Edges- an HashMap of <src_node_key,<des_node_key,edge>> each node have HashMap that contain al his neighbers and the edge between them.

3. point_on_me - HashMap of <Node_key,<neighber_key>> beacous its a DIRECTED and vertex can be connect to other vertex but the other vertex isn't connect to him. so when we want to remove node and we need to remove **all** the edge that leading to him and from him. insted run all over the edges O(n) and remove the relevant, we can remove all the edges in O(K) k= the edges from him + the edges to him.

4. mc - an vaireble that count all the add & remove action that performed on the graph.

5. edge_size - count the number of edges. 

**geoLocation**
implement of geo_location 
represent location by 3 cordinate (x,y,z).
This class has constructore that get 3 cordinate, getters for al the cordinate and distance mathod that get another geo location and clculate the distance between them



**graph methods**
The graph methodes enable to create remove and change the graph by;
1. copy constructor that copy all the structure to a new graph.

2. addNode - adding new node to the graph o(1).

3. connect - create new edge (or update weight if there is already edge) between 2 vertex.

4. removeEdge - remove edge by given src & dest vertex.

5. removeNode - remove the given node and all the edge that connect to him and from him.

by find all the vertices associated with him on  "Edges" & "point on me".

6 getters - enable to get structers and info like number of vertex/edges, collection of all the graph vertex, collection of all edge the go **from** given vertex.
