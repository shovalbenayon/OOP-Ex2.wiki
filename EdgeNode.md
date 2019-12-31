This class represent an Edge that connects 2 DataNodes. The class implements the interface edge_data.

this class have the following fields:

* `private int Source;` - the id of the source node

* `private int Destination;`- the id of the destination node

* `private double Weight;` - the weight of the edge

* `private String Info;` - info string

* `private int Tag;` - tag of the edge

The class have constructors and Getters & Setters.

### Example of Edge Node:

`edge_data ed = new EdgeNode(int source , int dest , double weight, String info , int tag);`