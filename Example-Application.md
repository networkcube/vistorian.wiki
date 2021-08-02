This is a simple example of how to use the Vistorian as part of your own project. Below the step by step setup for a simple application that loads a geographic networks and displays it in a node-link diagram and a map.

## 1. Set up NPM and load dependencies. 

The vistorian is available through [`npm` packages](Development). The packages you need are: 
* [`vistorian-core`](https://github.com/networkcube/vistorian-core): this package contains all the core functionality such as data import and the [graph API](Graph-API).

You can [build your own visualizations](Creating-Bespoke-Visualizations) on top of the Vistorian's [graph API](Graph-API). For the sake of convenience, we will use the [visualizations already provided by the Vistorian](https://vistorian.github.io/visualizations.html). In our case, we need the node-link and map visualizations.

* `vistorian-nodelink`: this package contains an interactive network visualization with timeslider, multiple links, link weight, and link direction.
* `vistorian-map`: an interactive map, with similar features than `vistorian-nodelink`. 

E.g., in your project, you want to have a `package.json` like so: 

```json
  "dependencies":{
    "vistorian-nodelink": "latest",
    "vistorian-map": "latest",
    "vistorian-core": "latest"
  }
  ```
  
It is recommended to load the `latest` versions of each visualization package in order to get the most up-to-date features in your application. 
  
## 2. Format your data
  
The vistorian does not (yet) have a lot of convenient importing functions. 
  
In a nutshell, what you have to provide are normalized data tables with their respective schemas. A table is a double array to save space and load larger networks into your browser.

I wrote a function that takes your data format and formats it properly. There is more information on data formatting in the [Vistorian Wiki](https://github.com/networkcube/vistorian/wiki/Importing-Data)

In your case, all you have to do is to pass your location and link table to this function:
 
Data gets imported through
```javascript
var dataset = convertToVistorianFormat(locationData,linkData);
```
Make sure the IDs in your tables start from 0!

Then, call 
```javascript
var sessionId = 'mySession';
window.vc.main.importData(sessionId, dataset);
```

The sessionId can be any string. It's not important for your case.  
 
## 3. Create visualizations. 

Make sure you have included and installed the `vistorian-nodelink` module. You then can create a visualization on a specific DIV in your html.The parameters are as follows:

* `map`: this is the div to attach your iFrame to.
* the long URL is pointing to the visualization. I should facilicate that  
* The last two parameters are the size of your iFrame. 

```javascript
window.vc.main.createVisualizationIFrame(
    'map',
    "http://localhost:3000/node_modules/vistorian-map/web/index.html",
    sessionId,
    dataset.name,
    800,400
)
```

## 4. Run the app 

Run the app through `npm run` on `localhost:3000` 