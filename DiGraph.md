## class DiGraph

This is the class where the graph is kept
The fields of the class are:
A dictionary of all sides with id key and value is the vertex.
A dictionary of all the ribs entering the vertex with weight.
Dictionary of all sides coming out of vertex with weight.
mc - says all changes were.
size -Says what amount of edges




### v_size(self) -> int:

This method returns the number of vertices (nodes) in the graph.Time O (1)

### e_size(self) -> int:
This method returns the number of edges ( directional graph).Time O (1)

### get_mc(self) -> int:
This method returns the situation count - to check for changes in the graph. Time O (1)

### get_all_v(self) -> dict:

The method return a dictionary of all the nodes in the Graph, each node is represented using a pair
 (node_id, node_data)


### all_in_edges_of_node(self, id1: int) -> dict:

The method return a dictionary of all the nodes connected to (into) node_id ,
each node is represented using a pair (other_node_id, weight)


### all_out_edges_of_node(self, id1: int) -> dict:

The method return a dictionary of all the nodes connected from node_id , each node is represented using a pair
(other_node_id, weight)


### add_edge(self, id1: int, id2: int, weight: float) -> bool:


This method Connects an edge with weight w between node src to node dest.

id1=src - the source of the edge.

id2=dest - the destination of the edge.

weight - positive weight representing the cost (aka time, price, etc) between src-->dest.

A method that examines all the options for adding an edge.Time O (1)

### add_node(self, node_id: int, pos: tuple = None) -> bool:

This method adds a new node to the graph with the given node_data.

node_id - the new node
pos = Location

The method checks if such a vertex does not exist. If it exists it just adds nothin.Time O (1)



### remove_node(self, node_id: int) -> bool:


The method deletes the node (with the given ID) from the graph - and removes all edges which starts or ends at this node.

Time O (k), V.degree = k

return the data of the removed node (null if none).

node_id - Vertex ID number

The method goes over all the ranks of the vertices and deletes them


### remove_edge(self, node_id1: int, node_id2: int) -> bool:

This method checks that it exists and then deletes it from the hash table. Also updates size and mc.Return The deleted edge. Time O (1)

node_id1=src - The source of the vertex

node_id2=dest - Vertex target