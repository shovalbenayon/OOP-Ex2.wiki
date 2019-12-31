This class represent a weighted graph. the class implements the interface graph.

### The class have the following fields:

* `private HashMap<Integer , node_data> Nodes_Map = new HashMap<>();` - saving the Nodes of the graph

* `private HashMap<Integer , HashMap<Integer , edge_data>> Edges_Map = new HashMap<>();` - saving the Edges of the graph the edges is saving by the id of the source nodes and in the values is the list of the neighbors of the source id node.

* `private int NM_size;` - size of the nodes

* `private int EM_size;` - size of the edges

* `private int MC;` - saving the number of changes in the graph

### the class have the following methods:

* `public node_data getNode(int key)` 

* `public edge_data getEdge(int src, int dest)`

* `public void addNode(node_data n) ` - add node to the graph

* `public void connect(int src, int dest, double w)` - connect between 2 nodes , crate an edge

* `public Collection<node_data> getV()` - get the collection of the Data nodes

* `public Collection<edge_data> getE(int node_id)` - get the collection of the neighbors of source node id.

* `public node_data removeNode(int key)` - remove node and remove the edges that connected to the node

* `public edge_data removeEdge(int src, int dest)` - remove edge between src and dest

* `public int nodeSize()`

* `public int edgeSize()`

* `public int getMC()`

### Example of DGraph:
`DGraph dg = new DGraph();`

`node_data nd1 = new DataNode(1 , 7 ,  new Point3D(1,2,0) ,"firstNode" , 0);`

`node_data nd2 = new DataNode(2 , 3 ,  new Point3D(35,7,0) , "second node" , 0);`

`dg.addNode(nd1);`

`dg.addNode(nd2);`

`dg.connect(nd1.getKey() , nd2.getKey());`