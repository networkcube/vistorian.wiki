This page lists functions for networkcube to load data. There are two main ways to load data: 
1. ''Manually'': you need to create node table, edge table, node schema, and link schema. This is explained at the section [Home](Home). 
2. Through importers that can read a specific data format. For this, read on.

All of the following methods require two parameters: 

* `url` indicates the data file to load from. Since internally networkcube uses HTTP calls, the `url` source must be reachable via HTTP and can include server-side scripts, such as PHP.
* `callback` returns a `networkcube.DataSet` objects that contains the formatted node and link tables. Usually, all that is necessary is the following.

If data is loaded **other than by one of the automatic parsers**, the `DataSet` object can be created manually: 

```typescript
var dataset = new networkcube.DataSet({
    name: 'myAwesomeNetwork',
    nodeTable: [[]], // node table here
    linkTable: [[]], // edge table here
    nodeSchema: {id:0, label:1}, // some node schema
    linkSchema: {id:0, source:1, target:2} // some link schema
});
```

To learn more about node and link schemas as well as node and link tables, look [here](Node and Link Schemas).

Once the `DataSet` object is obtained, it can be imported via: 

```typescript
    networkcube.importData(mySession, dataSet);
```

Here's the snippet you may want to start from.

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
        networkcube.openVisualizationWindow(mySession, visualizationURL, dataSet.name) {
    }
```


# Loader Functions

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


