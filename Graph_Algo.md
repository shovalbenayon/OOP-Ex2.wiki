This class represent a weighted graph that the user can use a few algorithms. the class implements the interface graph_algorithms.

### The class have the following fields:

* ` public void init(graph g)` - init the existing graph with g graph

* ` public int getnodeSize()`

* ` public int getedgeSize()`

* `public void save(String file_name)` - save to file using Serializable

* `public boolean isConnected()` - Returns true if and only if (iff) there is a valid path from EVREY node to each other node. NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).

* `public double shortestPathDist(int src, int dest)` - returns the length of the shortest path between src to dest

* `public List<node_data> shortestPath(int src, int dest)` - returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest

* `public void init(String file_name) ` - init from file using Serializable

* `public List<node_data> TSP(List<Integer> targets) ` - computes a relatively short path which visit each node in the targets List.

* `public graph copy()` - Compute a deep copy of this graph.

* `private DGraph transpose()` - returns a transpose graph

* `private void DFSUtil(DGraph anyGraph, int startNode, Boolean[] vNodes)` - help to check if the graph is connected

* `public int get_Width() ` - width to gui

* `public int get_Height()` - height to gui

### Notes: 
* in the function "shortestPathDist(int src, int dest)" if the user will entered for both integer the same key the function will return 0.
* in the function "shortestPathDist(int src, int dest)" if the user will entered 2 nodes that aren't connected the function will return infinity.
* in the function "shortestPath(int src, int dest)" if the user will entered for both integer the same key the function will return the node himself.
* in the function "shortestPath(int src, int dest)" if the user will entered 2 nodes that aren't connected the function will throws Null Pointer exception.
* As the function TSP use the Function shortestPath , if the user will enter 2 nodes that aren't connected the function will throws Null Pointer exception.
 
### Example of DGraph:

graph dg = new DGraph();

Graph_Algo = new Graph_Algo(dg);

