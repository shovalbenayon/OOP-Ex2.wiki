**Welcome to the OOP-Ex2 wiki!**

In this project i developed a data structure, algorithms and GUI(Graphical User Interface). The Project contains the development of a data structure of deliberate weighted graph. In data Structure class i implemented the node data interface which is representing the dots on the graph and Edge Node that connecting between to Data nodes. After implementing those classes, i implementing DGraph which is a weighted graph. the Class Graph_Algo contains DGraph and in this class i implemented a few algorithms .


# Graph_Algo GUI:

example of Graph GUI

``` node_data v1 = new DataNode(1, new Point3D(25,90,0));```

```node_data v2 = new DataNode(2, new Point3D(340,300,0));```

```node_data v3 = new DataNode(3,  new Point3D(24,300,0));```

```node_data v4 = new DataNode(4, new Point3D(68,100,0));```

```node_data v5 = new DataNode(5, new Point3D(500,600,0));```

```graph grap = new DGraph();```


```grap.connect(v1.getKey(), v3.getKey(), 6);```

```grap.connect(v1.getKey(), v4.getKey(), 10);```

```grap.connect(v3.getKey(), v4.getKey(), 9);```

```grap.connect(v4.getKey(), v2.getKey(), 3);```

```grap.connect(v3.getKey(), v5.getKey(), 1);```

```grap.connect(v2.getKey(), v3.getKey(), 5);```

```grap.connect(v2.getKey(), v5.getKey(), 1);```

```Graph_GUI window = new Graph_GUI(grap);```

```window.setVisible(true);```

### The Graph: 

<img width="282" alt="graph" src="https://user-images.githubusercontent.com/57687222/71621338-645cfc80-2bd7-11ea-812f-a24f6fa1fdef.png">