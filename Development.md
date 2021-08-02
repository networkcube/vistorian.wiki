## General Information

* The Vistorian and its modules are written in Typescript (TS) using Node.js.
* The `tsconfig.json` specifies the transpilation process from TS to JS. 
* Then, it uses `rollup` (`rollup.config.js`) to bungle the `src` files into a single `js` file per package. E.g., `vistorian-core.js` for the `vistorian-core` package/git repo. See below for a full list of packages/repositories.
* `package.json` specifies routines
  * `build`: `tsc --pretty false && rollup -c`
  * node dependencies for a package.
* packages are published on [https://www.npmjs.com](https://www.npmjs.com) under their same name.

To learn more about the specific development with each package, check the individual repositories and their Read-me.

## Repositories

  * [`vistorian-core`](https://github.com/networkcube/vistorian-core): core functionality for loading and storing networks, querying the graph, etc. 
  * [`vistorian-web`](https://github.com/networkcube/vistorian-web): a fully implemented web-application using all Vistorian packages. 
  * [`vistorian-nodelink`](https://github.com/networkcube/vistorian-nodelink): an interactive node-link diagram implementation with time-slider and interactive filtering
  * [`vistoeian-matrix`](https://github.com/networkcube/vistorian-matrix): a interactive adjacency matrix with different matrix ordering mechanisms, timeslider, and filtering mechanisms
  * [`vistorian-dynamicego`](https://github.com/networkcube/vistorian-dynamicego): a time-arc visualization to show links over time.
  * [`vistorian-map`](https://github.com/networkcube/vistorian-map): a geographic map visualization with overlaid links and nodes. Nodes can change positions over time.  
  * [`vistorian-bookmarkbrowser`](https://github.com/networkcube/vistorian-bookmarkbrowser): a menu widget that 

## Development resources:

* [Importing data](Importing-Data)
* [Node and Link Schemas](Node-and-Link-Schemas)
* [Graph Query API](Graph-Query-API)
* [Messages API](Messages-API)
* [Widget API](Widget-API)
* [Create Bespoke Visualizations for the Vistorian](../../wiki/Create-Bespoke-Visualizations)
* [Example Application](Example-Application)
