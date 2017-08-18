Networkcube imports data formatted in tables and stored in `csv` (**c**omma **s**eparated **v**alues, https://en.wikipedia.org/wiki/Comma-separated_values) files. You can export `csv`-files from MS Excel, Apple's Numbers (File -> Export to -> CSV) as well as from google spreadsheets (File -> Download as -> Comma-separated values). If you have edited or compiled your data files manually, you can use a CSVLint (https://csvlint.io), simple online tool to check if your CSV file is properly formatted. 

This page what information you need in your CSV files / tables.

# Terminology

A **network** (or graph) is a set of **nodes** (or actors, or vertices, etc...) and **links** (or relations, or edges, or arcs, etc...). **Attributes** are values associated to nodes and links.
Our network model currently supports:
* multiple links between the same pair or nodes,
* geographic locations associated to nodes, 
* and time, i.e. changing network topology, attributes, and locations


# Data Tables

Networkcube/The Vistorian knows three types of tables: 

* a **link table** containing one row per link in the network while columns specify link attributes
* a **node table** containing one row per node in the network while columns specify node attributes
* a **location table** containing one row per geographic location and their coordinates

In order to specify a network you need:

* **a single node table**, or
* **a single edge table**, or
* **both**.

Both, node and link tables can express the same network, but in many cases having your data in node or in link table format makes life easier. However, in some cases you have to provide a node table, or a link table or even both. The differences between node and link tables and which table(s) you need for your specific data are explained below.

## Link Tables

Link tables are the most common way to format network information. Each line represents a link in the network and its _attributes_ in the columns. Using link tables you can specify a variety of attributes proper to links (e.g. weight, time). However, you cannot specify global properties of nodes, such a node type

### Simple Link Tables

The simplest link table that creates a very simple network has only two columns (attributes), one that specifies the source node of a link and one that specifies the target node: 

| Sender  | Receiver | 
|---------|----------|
| Bob     | Anton    | 
| Bob     | Charles  | 
| Charles | Maria    | 
| Maria   | Anton    | 

The corresponding CSV-file that can directly be imported into Networkcube looks like this: 

    Sender, Receiver 
    Bob, Anton 
    Bob, Charles  
    Charles, Maria  
    Maria, Anton 

The two required fields in every link table are: 

* **Source Node** - name of the source or starting point of a link.
* **Target Node** - name of the target or end point of a link.


### Link Attributes

Additional information for each link can be added as additional columns to the link table. The following table models a social network in which links between persons that live in and move between cities, represent money transactions over several years, as well as the type of transaction.

| Sender | Sender Location | Receiver | Receiver Location | Amount | Year | Type         |
|--------|-----------------|----------|-------------------|--------|------|--------------|
| Bob    | Rome            | Charles  | Lisbon            | 10     | 1801 | Loan         | 
| Bob    | Paris           | Charles  | Lisbon            | 14     | 1803 | Gift         | 
| Bob    | Rome            | Charles  | Lisbon            | 3      | 1810 | Purchase     | 
| Bob    | Rome            | Anton    | London            | 2      | 1801 | Purchase     |  
| Anton  | London          | Bob      | London            | 5      | 1810 | Loan         |  
| ...    | ...             | ...      | ...               | ...    | ...  |...           | 

This table contains one row per transaction. Besides sender and receiver, each transaction has a time (`Year`), a weight (`Amount`), a type (`Type`) as well as the current locations of the persons involved in the transaction. Note that in row 2 (in 1803), Bob is sending the money from Paris, not from London.

The additional columns / attributes can express the following information about the network:

* **Weight** - a numeric value larger than 0
* **Link Type** - a categorical value (a string or number) representing the type of the link.
* **Time** - the time stamp of a link. Times can be anything from a specific millisecond to a year and can be formatted in many different ways as long as the **entire table uses the same time format**. Possible time formats are: 
    * `29/03/1804` 
    * `03/29/1804`
    * `1804`
    * `March 1st, 1804`
    * `13:39`
    * `1:39pm` 
    * ...
* **Source Node Location** - name of the geographic location of the source node, at the time of the link.
* **Target Node Location** - name of the geographic location of the target node, at the time of the link.

When specifying geographic locations, the application searches for their coordinates online. In order to retrieve the correct coordinates, the following guideline helps the visualization finding the right geocoordinates: 
     * **Uniqueness**: `Brest, France` instead of `Brest` (which exists in Belarus, too) 
     * **Existence**: `Charles' Drugstore, Alfama, Lisbon` instead of `Charles' Drugstore`, which may not have any geocoordinates associated to it
     * **Contemporaneity**: `St. Petersburgh` instead of the old name `Leningrad`.

There is a workaround to allow you specify antique or imprecise names, using location tables (see below).

In summary, the standard template for a link table is as follows, while the **order of columns does not matter**. Mandatory attributes are highlighted **bold**.

| ID | **Source Node** | **Target Node** | Weight | Time | Link Type | Source Location | Target Location |
|----|-----------------|-----------------|--------|------|-----------|-----------------|-----------------| 
| 0  | ...             | ...             | ...    | ...  | ...       | ...             | ...             |                   


### Links in Dynamic Networks

When time is associated with a link in a dynamic network (or temporal, or longitudinal network), there are two options what a link can mean:

* **Event**: An event represents an individual action or objets exchanged in the time attribute. For example, 
    * a letter or message send between two persons at a specific date,
    * a citation between two papers,
    * a transaction between two accounts. Link weight could represent the amount send.

* **Lasting relation**: Lasting relations are relationships that last over a longer period but, the link weight changes over time. For example
    * number of letters or messages send per week,
    * number of people migrating between countries per month,
    * number of citations per year,
    * value of money send regularly between accounts,
    * strength of signals between brain regions.

For visualization, the main difference is that each event is treated as a different link in the network, while a lasting relationship is treated as the same link with varying attributes. 

For example, when selecting a time-period, e.g. 1801-1806, event links will be shown as different links between nodes. The number of links between the same two nodes indicates the number of events, e.g. the number of letters send between the two nodes in the selected period. In contrast, if the links were lasting relationships, only one link will be shown between the nodes, showing the average weight during the selected time period.

To specify an event in your link table, you can stick to the above format. To specify a lasting relationship, you have to add **ID**s to your links. An ID (identifier) is a unique number identifying the same link. The following table shows an example with two lasting relationships (IDs 0 and 1) and the change of their respective weight (`Money ($k)`) over four years each.

| ID | Sender | Receiver | Money($k) | Year |  
|----|--------|----------|-----------|------|
| 0  | Anton  | Bob      | 100       | 1801 | 
| 0  | Anton  | Bob      | 100       | 1802 | 
| 0  | Anton  | Bob      | 30        | 1803 | 
| 0  | Anton  | Bob      | 10        | 1804 | 
| 1  | Anton  | Charles  | 10        | 1801 | 
| 1  | Anton  | Charles  | 20        | 1802 | 
| 1  | Anton  | Charles  | 30        | 1803 | 
| 1  | Anton  | Charles  | 100       | 1804 | 

The first four links are technically the same relationship: money send between Anton and Bob. Selecting the entire time period 1801-1804, the visualization will show 
* one link between `Anton` and `Bob` with the average `60` as link weight, and 
* one link between `Anton` and `Charles` with the average `40` as link weight.

 
## Node Tables





<ul class="bulletlist">
<li><b>Node 1 and 2:</b> Nodes in your network. Connections are created from elements in column <i>Node 1</i> to element in column <i>Node 2</i>. for each element in one of those two columns, the visualization creates a circle. For the network visualization, only those two attributes are required. You can specify multiple columns with <i>Node 2</i>, which means that a connection will be created to the entry in <i>Node 1</i> of that row, but not between the elements in the two <i>Node 2</i> fields. 
<li><b>Relation stength (optional):</b> If a relation strength is specified, the thickness of links in the node-link diagram is proportional to the values in the specified column.</li>
<li><b>Relation Type (optional):</b> If a relation type is specified for a node pair, links in the node-link diagram are colored according to the values in the specified colum. A legend shows which colors correspond to which relation types.</li>
<li><b>Date (optional):</b> If a date is associated with a connection, a time slider is shown in the visualization that allows you to specify which connections are visible, i.e. for which time periods you want to see connections. Dates must be formatted as follows:
<table class="pattern" id="dateformat">
<thead>
<tr>
<th>Input</th>
<th>Example</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>YYYY</code></td>
<td><code>2014</code></td>
<td>4 or 2 digit year</td>
</tr>
<tr>
<td><code>YY</code></td>
<td><code>14</code></td>
<td>2 digit year</td>
</tr>
<tr>
<td><code>Y</code></td>
<td><code>-25</code></td>
<td>Year with any number of digits and sign</td>
</tr>
<tr>
<td><code>Q</code></td>
<td><code>1..4</code></td>
<td>Quarter of year. Sets month to first month in quarter.</td>
</tr>
<tr>
<td><code>M MM</code></td>
<td><code>1..12</code></td>
<td>Month number</td>
</tr>
<tr>
<td><code>MMM MMMM</code></td>
<td><code>Jan..December</code></td>
<td>Month name in locale set by <code>moment.locale()</code></td>
</tr>
<tr>
<td><code>D DD</code></td>
<td><code>1..31</code></td>
<td>Day of month</td>
</tr>
<tr>
<td><code>Do</code></td>
<td><code>1st..31st</code></td>
<td>Day of month with ordinal</td>
</tr>
<tr>
<td><code>DDD DDDD</code></td>
<td><code>1..365</code></td>
<td>Day of year</td>
</tr>
<tr>
<td><code>X</code></td>
<td><code>1410715640.579</code></td>
<td>Unix timestamp</td>
</tr>
<tr>
<td><code>x</code></td>
<td><code>1410715640579</code></td>
<td>Unix ms timestamp</td>
</tr>
</tbody>
</table></li>
</ul>

<p>If you chose this format, you can specify attributes (weight, time, etc.) on your relations, but you <i>can't</i> specify attributes on the nodes (e.g. age, location, etc). </p>

<h4 id="datascheme_powerful">The Powerful: Node and Relation tables</h4>
<p>This format allows you to specify attributes on both relations (e.g. weight, data) <i>and</i> nodes (e.g. age, location), but is slighly more complex than the previous schema because it requires you to have two tables:</p>

<pre>
Relations (NodeID_1, NodeID_2, (Weight), (Type), (Date), (IsDirected))
</pre>
<pre>
Nodes (NodeID, (Node Label), (Size),)
</pre>

<p>The <b>Relation table</b> is the same as for the simple schema and specifies the relations in your network plus its attributes. The <b>Node table</b> contains one row for every node in the network. The first column defines the node ID that appears in the <b>Relation table</b>. If a node label is spefied, this label is shown in the visualization instead of the ID.</p>

<h4 id="datascheme_lazy">The Lazy: Single Node Table</h4>

<p>Some data sets, e.g. genealogical data, assign the same type of relations to all nodes (e.g. mother, father). In this case, a single table is sufficient that specifies each node as row and assigns other nodes as attributes: </p>

<pre>
Nodes (NodeID, (Node Label), (Node2)*)
</pre>

<ul class="bulletlist">
<li><b>NodeID:</b> ID of the node in this row.</li>
<li><b>Node Label:</b> Shown as node label in the visualization if specified.</li>
<li><b>NodeID_2:</b> There can be as many columns as you wish, each one specifying one relation with its node. The column header (<i>Node2</i>) hereby specifies the name of the relation (e.g. mother, father).</li>
</ul>

<p>Note that with a single node table, you cannot specify any attributes for the relations, such as strengh or dates.</p>

