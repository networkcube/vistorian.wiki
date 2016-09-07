This page lists functions to load data into networkcube. There are two main ways to load data:
 
1. ''Manually'': you need to create node table, edge table, node schema, and link schema. This is explained at the section [Home](Home). 
2. Through __importers__ that can read a specific data format. For this, read on.

If data is loaded other than through one of the importers, the `DataSet` object must be created manually: 

```typescript
var dataset = new networkcube.DataSet({
    name: 'myAwesomeNetwork',
    nodeTable: [[..some data..]], // node table here
    linkTable: [[..some data..]], // edge table here
    nodeSchema: {id:0, label:1}, // some node schema
    linkSchema: {id:0, source:1, target:2} // some link schema
});
```

Once the `DataSet` object is obtained, it can be imported via: 

```typescript
    networkcube.importData(mySession, dataSet);
```

Here's the snippet you can start from.

```typescript
    var linkSchema = {  source:0, 
                        target:1, 
                        weight:2, 
                        time:3, 
                        linkType:4 }
    var myDataSet = networkcube.loadLinkTable('myData.csv', importAndVisualize, linkSchema, ',', 'YYYY') 
    var session = 'benSocialNetworks'
    function importAndVisualize(dataset){

        // import data into localstorage. 
        networkcube.importData(session, dataset);

        // go on and visualize data, e.g. (see below for more information)
        networkcube.openVisualizationWindow(session, visualizationURL, dataSet.name) {
    }
```

# Node and Link Schemas


For data import, networkcube uses two tables: 

* a node table that contains one row per node with its respective attributes, and 
* a link table that contains one row per link with its respective attributes.

The respective node and link schemas are simple JSON objects that map columns to data attributes

For example, 
```typescript
var nodeSchema = {id:0}
var linkSchema = {id:0, source:1, target:2}
```
creates two schemas assigning the **required** attributes for each type, node and link.

Note that you **can** provide your data in this tables. However, you **can** also use networkcube's loader functions to parse a specific format into these table and schemas. More information in the [Importing Data section](Importing Data).

You can add user-defined properties to any schema, e.g. an age to a node, or some other value to a link; just specify the attribute in the respective schema and make sure the table column is valid. The property will be added to the schema. To query user-defined properties use the `.attr(..)` function:

```typescript
    var network = networkcube.getDynamicNetwork();
    var myLinkProperty = network.link(0).attr('myPropertyName')
```
## Node Schema

* `id` (**required**) - Node ID. Must be unique, start with 0, and running.
* `label` (_optional_) - Label shown for this node. If not provided, node ID should be shown.
* `location` (_optional_) - a node's geographic location. Can change over time.
* `time` (_optional_) - associates a time stamp to this node. Attributes in this row are valid only at this time stamp. This can be used to, e.g. change a node's type or label over time.
* `nodeType` (_optional_) - a node's type 

## Link Schema

* `id` (**required**) - Node ID. Must be unique, start with 0, and running.
* `source` (**required**) - ID of source node
* `target` (**required**) - ID of target node
* `time` (_optional_) - associates a time stamp to this node. Attributes in this row are valid only at this time stamp. This can be used to, e.g. change a node's type or label over time.
* `weight` (_optional_) - an edge's weight. Can change with time
* `linkType` (_optional_) - a link's type. Can change over time
* `directed` (_optional_) - if a link is directed or not. If not explicitly indicated a link is seen as _directed_.



# Importers

Importers are pre-defined functions that convert a standard data format into the networkcube data format.

Each of the following methods require two parameters: 

* `url` indicates the data file to load from. Since internally networkcube uses HTTP calls, the `url` source must be reachable via HTTP and can include server-side scripts, such as PHP.
* `callback` returns a `networkcube.DataSet` objects that contains the formatted node and link tables. Usually, all that is necessary is the following.


##  Load CSV table with one link per row

`networkcube.loadLinkTable(url, callBack, linkSchema, delimiter, timeFormat?)`

This function reads a table in link format (each row is a link) with table columns indicating link attributes such as source, target, weight, time, etc. A link's weight at different time points must be indicated by another row. Below an example of a CSV formatted file, but the file ending can be anything.

    source, target, weight, time, type
    Ana, Bob, 4, 2010, letters
    Ana, Bob, 10, 2010, visits  
    Cyril, Ana, 10, 2009, visits
    ...

### Parameter `linkschema`
The function must deliver a `linkSchema`, which is a simple json object specifying which column of the input table maps to which attribute. For the example above, the `linkschema` would look as follows:

    {
        source: 0,
        target: 1,
        weight: 2,
        linkType: 4,
        time: 3
    }

Note that not every attribute or column must be assigned. Non-assigned columns will be ignored and not imported into networkcube. If an attribute is not assigned a column, this attribute is ignored by the visualizations. E.g. if no `linkType` is set, no link types are shown. If no `time` is specified, the network will show as a static non-temporal network. 

### Parameter `delimiter`

The `delimiter` defines the delimiter used to separate fields in a row in the csv file, e.g. `,`, `\t`, `;` ... 

### Parameter `timeFormat`
If any field in the table indicates a time stamp, `timeFormat` indicates the time formatting. See [http://momentjs.com/docs/#/parsing/](http://momentjs.com/docs/#/parsing/) for information on how to specify your time format. If no `timeFormat` is given, but the `linkSchema` contains a field `time`, then networkcube will assume the time given in Unix milliseconds (since 01/01/1970)


# Information for developers

The TypeScript file implementing the loaders is `core/importers.ts`. Add loaders there.


