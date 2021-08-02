## General Information

* The Vistorian and its modules are written in Typescript (TS) using Node.js.
* The `tsconfig.json` specifies the transpilation process from TS to JS. 
* Then, it uses `rollup` (`rollup.config.js`) to bungle the `src` files into a single `js` file per package. E.g., `vistorian-core.js` for the `vistorian-core` package/git repo. See below for a full list of packages/repositories.
* `package.json` specifies routines
  * `build`: `tsc --pretty false && rollup -c`
  * node dependencies for a package.
  * If you want to use the `npm`-packages for development, make sure the `package.json` is showing the respective version numbers for each vistorian dependency. If you are using your local copy that you may use for development, link those dependencies to `file:../<vistorian-package-here>`.
* packages are published on [https://www.npmjs.com](https://www.npmjs.com) under their same name.

To learn more about the specific development with each package, check the individual repositories and their Read-me.

# Development Scenarios

## a) Fix Issues

Each repository has a list of open issues. Create issues if you find them. If you fix an issue in any of the repositories, create a branch/cloned repo and submit a push request to the respective repo's `main` branch. We will test and create the respective `npm` patch if successful.

## b) Create a new visualization

The aim of Vistorian is to provide a range of out-of-the-shelf visualizations for networks with the following characteristics: 

* different link types
* multiple links between nodes
* link weights
* link direction
* temporal information on links (weight / presence)
* geographical positions attached to nodes that can change over time.

You can create your own visualization by including `vistorian-core`. If you want to share your visualization with other applications and developers writing visualizations with Vistorian, [contact us](vistorian@inria.fr). 

Find [more information of how to create bespoke visualizations](Create-Bespoke-Visualizations).

## c) Build your own application

You can include the core functionality (`vistorian-core`) and its [visualization packages](#repositories)). All you need is to 
* load the `vistorian-core` node module
* load the visualization modules you need
* import your data 
* call a visualization. 

See a full description of an [example application here](Example-Application).


# Repositories

  * [`vistorian-core`](https://github.com/networkcube/vistorian-core): core functionality for loading and storing networks, querying the graph, etc. 
  * [`vistorian-web`](https://github.com/networkcube/vistorian-web): a fully implemented web-application using all Vistorian packages. 
  * [`vistorian-nodelink`](https://github.com/networkcube/vistorian-nodelink): an interactive node-link diagram implementation with time-slider and interactive filtering
  * [`vistoeian-matrix`](https://github.com/networkcube/vistorian-matrix): a interactive adjacency matrix with different matrix ordering mechanisms, timeslider, and filtering mechanisms
  * [`vistorian-dynamicego`](https://github.com/networkcube/vistorian-dynamicego): a time-arc visualization to show links over time.
  * [`vistorian-map`](https://github.com/networkcube/vistorian-map): a geographic map visualization with overlaid links and nodes. Nodes can change positions over time.  
  * [`vistorian-bookmarkbrowser`](https://github.com/networkcube/vistorian-bookmarkbrowser): a menu widget that 

# More Development resources:

* [Start Local Development](Start-Development)
* [Importing data](Importing-Data)
* [Node and Link Schemas](Node-and-Link-Schemas)
* [Graph Query API](Graph-Query-API)
* [Messages API](Messages-API)
* [Widget API](Widget-API)
* [Create Bespoke Visualizations for the Vistorian](../../wiki/Create-Bespoke-Visualizations)
* [Example Application](Example-Application)
* [Web-dev Cheat Sheet](Web-dev-Cheat-Sheet)
