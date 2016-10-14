This page provides a manual for the visualizations currently available in networkcube and associated projects (e.g. Vistorian, Connectoscope). For explanations on how to create your own visualizations using networkcube, look [here](Creating Visualizations).

A usual visualization consists of the 3 following parts: 

* **interactive visual representation**, e.g. node-link diagram, map
* **time slider**: allows filtering data according to time by moving the range slider (left and right handles)
* **Visualization parameters**: adapting visual appearances in the visualization and provide general control

For each visualization, we post the URL that can be used to embed this visualization into your project.

## Node-Link Visualization

![Nodelink](https://networkcube.github.io/networkcube/figures/nodelink.png)

Node-link diagrams show nodes in the network as points (dots) and (multiple) relations between nodes as straight lines. Moving the time slider on the top of the visualization filters links between nodes according to their presence in time.

###Visual Encodings

**Layout = Connectivity:** The node-link diagram uses the simple default [force-directed layout](http://en.wikipedia.org/wiki/Force-directed_graph_drawing), implemented in [D3](http://bl.ocks.org/mbostock/4062045). Nodes with many common neighbors are drawn closer to each other, while nodes with few connections are drawn at the periphery of the layout.

**Node size = Number of connections:** Larger nodes indicate nodes with more connections, smaller nodes have less connections ([node degree](http://mathworld.wolfram.com/VertexDegree.html))

**Multiple lines = multiple relations:** Multiple straight lines between two nodes indicate multiple links, e.g. different letters or different types of relationships. 

**Line thickness = relation weight:** lines of different thickness indicate relations of different strength (or weight). 

**Line color = relation type:** Different colors mean different types of relation. A color legend is presented in the Browser (see below).

###Interaction

* **Zoom:** Move mouse wheel (or use the specific zooming gesture on your device)
* **Pan:** Drag on the empty plane with the mouse
* **Show node label** by hovering over a node
* **Fix or hide the node label** by clicking on the node
* **Hide/show relation type** by clicking onto the colored circle in the legend. The circle is filled if relations of that type are shown in the visualization and empty (white) when the relations of this type are not shown.

###Visualization Parameters

* `Link Opacity`: visual link transparency
* `Node Size`: visual size of nodes
* `Edge Gap`: the visual gap between multiple links between the same node pair.
* `Labeling`: defines the strategy node labels are shown or hidden.   
    * `automatic`: node labels are shown for most important nodes only. Adapts with zoom level.
    * `Hide All`: no labels shown
    * `Show All`: usually causes node label overlap
    * `Neighbors`: shows a node's neighbors' labels when hovered with the mouse.

### Embed Visualization

* **local url**: `networkcube/visualizations/nodelink`
* **global url**: `https://networkcube.github.io/networkcube/visualizations/nodelink` 




## Matrix Visualization

![Nodelink](https://networkcube.github.io/networkcube/figures/matrix.png)

## Dynamic Ego Network Visualization

![Nodelink](https://networkcube.github.io/networkcube/figures/ego.png)


## GeoMap Visualization

![Nodelink](https://networkcube.github.io/networkcube/figures/map.png)


## LinkWave Visualization


## Node-Link Visualization


## 3D-Brain  Visualization

## Bookmark Browser

![Nodelink](https://networkcube.github.io/networkcube/figures/browser.png)


**url**: `networkcube/visualizations/bookmarkbrowser`