**IsConnected**- A function that checks whether the graph is linked or not (there is a path from every vertecs to the others). 
this implement is simple, first part is to run bfs algorithem from random vertex (for the example lest call him "origin node") and count every vertex. in the end of this part if the counter != the number of nodes in the graph so return false. if the counter = number of nodes it continu to the second part.

![](https://github.com/hananell123/ex2/blob/master/src/gameClient/Graphic/algo1.gif)





in thr second part the algorithem start from the same node as the first part but now run BFS backwords - by using the "pont_on_me" structure that contain all the edges that lead **to** him- and count again the number of nodes. if counter != number of node so its inticate that there is a vertex without path to the origin node and the graph not connected.
the buttom line - if there is a path from the origin to all the othen node and from all the other nodes to the origin so there is a path from every node to every node.

![](https://github.com/hananell123/ex2/blob/master/src/gameClient/Graphic/algo2.gif)