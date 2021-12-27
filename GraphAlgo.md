## class GraphAlgo:

In this class you can find methods that work on the graph. In this class you can see a number of different algorithms that help this class.


### get_graph(self) -> GraphInterface:

This method returns the underlying graph of which this class works


### load_from_json(self, file_name: str) -> bool:

This method loads a graph to this graph algorithm.

if the file was successfully loaded - the underlying graph

of this class will be changed (to the loaded one), in case the

graph was not loaded the original graph should remain "as is".

file - file name of JSON file

return true - if the graph was successfully loaded.



### save_to_json(self, file_name: str) -> bool:

Saves this weighted (directed) graph to the given

file name - in JSON format

fle - the file name (may include a relative path).

return true - iff the file was successfully saved




### shortest_path(self, id1: int, id2: int) -> (float, list):

We will explain in two parts

**float:**

This method computes the length of the shortest path between src to dest

if no such path --> returns -1

src - start node

dest - end (target) node

Method uses Dijkstra's algorithm The explanation of the algorithm can be seen on The main page

List shortestPath(int src, int dest)

**_list:_**

This method computes the the shortest path between src to dest - as an ordered List of nodes:

src--> n1-->n2-->...dest

if no such path --> returns null;

src - start node

dest - end (target) node






### TSP(self, node_lst: List[int]) -> (List[int], float):


The travelling salesman problem (also called the travelling salesperson problem or TSP) asks the following question: "Given a list of cities and the distances between each pair of cities, what is the shortest possible route that visits each city exactly once and returns to the origin city?" It is an NP-hard problem in combinatorial optimization, important in theoretical computer science and operations research.

The travelling purchaser problem and the vehicle routing problem are both generalizations of TSP.Learn more

This method Computes a list of consecutive nodes which go over all the nodes in cities.

the sum of the weights of all the consecutive (pairs) of nodes (directed) is the "cost" of the solution .

The function checks for each vertex where it is best to go. This is a greedy method

node_lst - list

The method returns an orderly list of vertices and the sum 

### centerPoint(self) -> (int, float):

The center of a graph is the set of all vertices of minimum eccentricity, that is, the set of all vertices u where the greatest distance d(u,v) to other vertices v is minimal. Equivalently, it is the set of vertices with eccentricity equal to the graph's radius. Thus vertices in the center (central points) minimize the maximal distance from other points in the graph.

This method Finds the NodeData which minimizes the max distance to all the other nodes.

return the Node data to which the max shortest path to all the other nodes is minimized.

The method goes through each and every vertex and checks which distance is the shortest



### plot_graph(self) -> None:

This function draws the directed graph with vertices and sides
Which uses matplotlib