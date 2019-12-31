This class represent a weighted graph that the user can use a few algorithms. the class implements the interface graph_algorithms.

### The class have the following fields:

* ` public void init(graph g)`

* ` public int getnodeSize()`

* ` public int getedgeSize()`

* `public void save(String file_name)`

* `public boolean isConnected()`

* `public double shortestPathDist(int src, int dest)`

* `public List<node_data> shortestPath(int src, int dest)`

* `public void init(String file_name) `

* `public List<node_data> TSP(List<Integer> targets) `

* `public graph copy()`

* `private DGraph transpose()`

* `private void DFSUtil(DGraph anyGraph, int startNode, Boolean[] vNodes)`

* `public int get_Width() `

* `public int get_Height()`
 
### Example of DGraph:

graph dg = new DGraph();

Graph_Algo = new Graph_Algo(dg);

