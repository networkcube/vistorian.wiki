This page provides a manual for the visualizations currently available in networkcube and associated projects (e.g. Vistorian, Connectoscope). For explanations on how to create your own visualizations using networkcube, look [here](Creating Visualizations).

A usual visualization consists of the 3 following parts: 

* **interactive visual representation**, e.g. node-link diagram, map
* **time slider**: allows filtering data according to time by moving the range slider (left and right handles)
* **Visualization parameters**: adapting visual appearances in the visualization and provide general control

Each visualization has a URL to embed this visualization into your project `https://networkcube.github.io/networkcube/visualizations/<visualization-name>` 

Here are URLs to the current visualizations: 

* Node-link: `https://networkcube.github.io/networkcube/visualizations/nodelink`
* Matrix: `https://networkcube.github.io/networkcube/visualizations/matrix`
* Dynamic ego network: `https://networkcube.github.io/networkcube/visualizations/dynamicego`
* Map: `https://networkcube.github.io/networkcube/visualizations/map`
* Browser: `https://networkcube.github.io/networkcube/visualizations/bookmarkbrowser`

## Node-Link Visualization (_Nodelink_)


![Nodelink](https://networkcube.github.io/networkcube/figures/nodelink.png)

Node-link diagrams show nodes in the network as points (dots) and (multiple) relations between nodes as straight lines. Moving the time slider on the top of the visualization filters links between nodes according to their presence in time.

### Visual Encodings

**Layout = Connectivity:** The node-link diagram uses the simple default [force-directed layout](http://en.wikipedia.org/wiki/Force-directed_graph_drawing), implemented in [D3](http://bl.ocks.org/mbostock/4062045). Nodes with many common neighbors are drawn closer to each other, while nodes with few connections are drawn at the periphery of the layout.

**Node size = Number of connections:** Larger nodes indicate nodes with more connections, smaller nodes have less connections ([node degree](http://mathworld.wolfram.com/VertexDegree.html))

**Multiple lines = multiple relations:** Multiple straight lines between two nodes indicate multiple links, e.g. different letters or different types of relationships. 

**Line thickness = relation weight:** lines of different thickness indicate relations of different strength (or weight). 

**Line color = relation type:** Different colors mean different types of relation. A color legend is presented in the Browser (see below).

### Interaction

* **Zoom:** Move mouse wheel (or use the specific zooming gesture on your device)
* **Pan:** Drag on the empty plane with the mouse
* **Show node label** by hovering over a node
* **Fix or hide the node label** by clicking on the node
* **Hide/show relation type** by clicking onto the colored circle in the legend. The circle is filled if relations of that type are shown in the visualization and empty (white) when the relations of this type are not shown.

### Visualization Parameters

* `Link Opacity`: visual link transparency
* `Node Size`: visual size of nodes
* `Edge Gap`: the visual gap between multiple links between the same node pair.
* `Labeling`: defines the strategy node labels are shown or hidden.   
    * `automatic`: node labels are shown for most important nodes only. Adapts with zoom level.
    * `Hide All`: no labels shown
    * `Show All`: usually causes node label overlap
    * `Neighbors`: shows a node's neighbors' labels when hovered with the mouse.



## Matrix Visualization (_Matrix_)

![Nodelink](https://networkcube.github.io/networkcube/figures/matrix.png)

Adjacency matrices (or simply _matrices_) are table representations of network. Nodes are represented both as rows and columns, connections are shown as marks in the corresponding cells at the intersection of row and column. Contrary to node-link representations, matrices do not suffer from visual clutter if the network is dense (i.e. contains many links). Matrices help you exploring dense networks that would look too cluttered with node-link diagrams.

The above picture shows a cluster of connections of the same type (red). The first row in the matrix, featuring cells of different types (colors), indicates a highly connected node.

Node labels are shown for rows and columns. A small overview on the left shows the entire matrix and the currently visible part when panning and zooming. 

### Visual Encodings

* **Squared cells = connections**: Squared cells indicate connections with a positive weight. If no connection weight is specified in the data, the default  weight is set to 1.

* **Diamond cells = connections with negative weight**: e.g. to show negative correlation between brain regions.

* **Split cells = multiple connections between nodes**: some squared matrix cells are split into vertical bars. This means that more than one connection exists between the two nodes represented by the row and column.

* **Cell color = connection type**: Different colors mean different types of relation. A color legend is presented in the Browser (see below).

### Interaction 

* **Zoom** :mouse wheel
* **Pan**: drag and drop on matrix
* **Show connection weight**: hover cell


### Parameters

* `Label Ordering`: Defines the ordering of rows and columns
    * `Alphanumerical`: by name
    * `Reverse alphanumerical`: by name, reversed
    * `Node degree`: according to number of connections, descending
    * `similarity`: groups nodes with similar connectivity to reveal patterns in the matrix.
 


## Dynamic Ego Network Visualization (_Dynamicego_)

![Nodelink](https://networkcube.github.io/networkcube/figures/ego.png)

An dynamic ego network shows a node in a network (_ego_) and its immediate neighbors (_alters_), as well as connections between the alters. A dynamic ego network shows these connections over time. The above pictures shows a timeline running from left to right. Rows represent the nodes in the network and arcs represent connections between them. Adapting the time slider on the top of the visualization adapts the time range visible in the visualization.

Clicking a node label sets this node the current _ego_ node and removes all nodes from the visualization that are not connected to the _ego_ node. 


### Visual Encoding

**Arc colors**: Different colors mean different types of relation. A color legend is presented in the Browser (see below).

**Numbers in brackets at node labels**: Node degree (number of connections).

### Interaction 

* **Set ego node**: click node label. Clicking the _ego_ node label twice brings in all previously removed nodes.
* **Scroll**: rotate mouse wheel 


## GeoMap Visualization (_Map_)

![Nodelink](https://networkcube.github.io/networkcube/figures/map.png)

The map visualization shows a dynamic network with nodes having geographic node positions. This requires that nodes have geographic coordinates associated with them in the data model. Every dot-node on the map represents a position of an actual node in the network. In other words, for every geographical position that one node occupies during its lifetime, there is one node rendered on the map. Hovering a node on the map, shows all the nodes belonging to the same node in the network. For example, if a person in a social network moves between _three_ different positions over time, there will be _three_ nodes rendered on the map and highlighted if one of them is hovered. 

All locations that are occupied by some node over time, are rendered as black transparent squares. Hovering, reveals the location's name as well as the names of the present nodes. 

Nodes without any geographic position (_free nodes_) will be placed as close as possible to all their connected neighbors. Free nodes are rendered transparent, which can be adjusted using the corresponding slider on the top of the map visualization.

One common problem with geographic positions is, that multiple nodes are present at the same location. The map visualization allows to specify an offset between these nodes (slider on the top of the visualization) that nodes at the same geographical position slightly apart. 

The visual encoding of the network is otherwise the same as for the [node link visualization](#nodelink). 


### Visual encodings

* **Node Transparency**: Transparent nodes are _free_, i.e. they do not have geographic positions associated with them.

## Browser

If you have multiple types of links, the browser contains a legend for each type of link. You can hide and recolor links. 

The browser has also a search option.

![Nodelink](https://networkcube.github.io/networkcube/figures/browser.png)


**url**: `networkcube/visualizations/bookmarkbrowser`