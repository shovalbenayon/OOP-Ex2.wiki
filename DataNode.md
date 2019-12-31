The Class Data Node is represent a Dot on the graph.The class implements the interface node_data.

 the class have the Following fields:

* `private int Key;` - node id

* `private double Weight;` - node weight

* `private Point3D Location;` - node Point on the graph

* `private String Info;` - info to help us to know if node is visited or no

* `private int tag;` - tag (for ShortestPath)

Every Node have constructors and Getters & Setters.

### Example of a Node:
`node_data nd = new DataNode(1 ,  11 , new Point3D(1, 2) , "firstNode" , 0);`


