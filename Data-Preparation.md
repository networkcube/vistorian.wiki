Networkcube imports data, formatted in tables and store in `csv` (**c**omma **s**eparated **v**alues, https://en.wikipedia.org/wiki/Comma-separated_values) files. You can export `csv`-files from MS Excel, Apple's Numbers (File -> Export to -> CSV) as well as from google spreadsheets (File -> Download as -> Comma-separated values). The following explains what information you need in your tables.

# Data Tables

In order to represent a network, Networkcube knows 2 types of tables: a **node table** and an **link table**. 
* An link table contains one line per link in the network (alternatively called arcs, relations, edges, etc..)
* a node table contains one line per node in the network (alternatively called vertex, actor, etc..)

In order to create a network you need 
* either a **single node table**, 
* either a **single edge table**, 
* you can also have **both**.

The differences and which table you need for your data are explained below.

## Link Tables

Link tables are the most common way to format network information. Each line represents a link in the network and its _attributes_ in the columns.


### Simple Link Tables

The simplest link table has only two columns (attributes), one that specifies the source node of a link and one that specifies the target node: 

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


### Complexer Link Tables

Additional information on the links can be added as additional columns. The following table models a social network in which links between persons, which live in and move between cities, represent the number of letter correspondences over several years, as well as the type of letters.

| Sender | Sender Location | Receiver | Receiver Location | Number of letters | Year | Letter Type  |
|--------|-----------------|----------|-------------------|-------------------|------|--------------|
| Bob    | Rome            | Charles  | Lisbon            | 10                | 1801 | Work         | 
| Bob    | Rome            | Charles  | Lisbon            | 14                | 1802 | Work         | 
| Bob    | Rome            | Charles  | Lisbon            | 3                 | 1803 | Personal     | 
| Bob    | Paris           | Anton    | London            | 2                 | 1801 | Personal     |  
| Anton  | London          | Bob      | London            | 5                 | 1801 | Personal     |  
| ...    | ...             | ...      | ...               | ...               | ...  |...           | 

The attributes for each link in the above table are `Sender` (_source_, or _start node_), `Receiver` (_target_, or _end node_), `Number of letters`, `Year` and `Letter Type`, as well as the respective locations for sender and receiver.

The additional columns---non-manadory attributes---can express the following information about the network:

* **Weight** - a numeric value, larger than 0 representing link strength. 
* **Link Type** - a string or numeric value representing the type of the link.
* **Time** - the date of the link. Dates can be formatted in many different ways as long as the entire table uses the same format. The type of format can be specified later in the application.
    * `29/03/1804` 
    * `03/29/1804`
    * `1804`
    * `March 1st, 1804`
    * `13:39`
    * `1:39pm` 
    * ...
* **Source Node Location** - name of the geographic location of the source node, at the time of the link.
* **Target Node Location** - name of the geographic location of the target node, at the time of the link.


In summary, the standard template of a link table is as follows, while the **order of columns does not matter**.

| ID | **Source Node** | **Target Node** | Weight | Time | Link Type | Source Location | Target Location |
|----|-----------------|-----------------|--------|------|-----------|-----------------|-----------------| 
| 0  | ...             | ...             | ...    | ...  | ...       | ...             | ...             |                   


### Links in Dynamic Networks

When time is associated with a link in a dynamic (or temporal, or longitudinal network), there are two options how a link can be interpreted.

* **Events**: An event represents an individual action or objets exchanged in the time attribute. For example, 
    * a letter or message send between two persons at a specific date,
    * a citation between two papers,
    * a transaction between two accounts. In this case, link weight could represent the amount send.

* **Lasting relations**: Lasting relations are relationships that last over a longer period but, the link weight changes over time. For example
    * number of letters or messages send per week,
    * number of people migrating between countries per month,
    * number of citations per year,
    * value of money send regularly between accounts,
    * strength of signals between brain regions.

For visualization, the main difference is that each event is treated as a different link in the network, while a lasting relationship is treated as the same link with varying attributes. The consequence is that when selecting a time-period, e.g. 1801-1806, the network will show all the events between nodes as single links, hence potentially showing multiple links between nodes. The number of links indicates the number of events, e.g. letters between the two nodes in the selected period. 

In contrast, if the links were lasting relationships, only one link will be shown between the nodes, showing the average weight during the selected time period.



<pre>
Sender,	Receiver, Number of letters
Shakespeare, Balzac, 2
Aristotle, Shakespeare, 10
Balzac, Aristotle, 6
</pre>

Other common formats are <a href="http://en.wikipedia.org/wiki/Tab-separated_values">.tsv</a> and excel tables. You can use Excel or Google spead sheets to convert your data into csv. You can use <a href="http://csvlint.io/">CSV Lint</a> to check whether you data is in the right format.</p>

<p>You can upload multiple files into Vistorian, but for now, all the information necessary for the same visualization must be contained in one file. After uploading, each file is shown as an individual table.
</p>



<h3>Data Schemas</h3>

<p>There are three different ways you can organize your network into tables, depending on the type of data and what you prefer for readability. </p> 

<h4 id="datascheme_simple">The Simple: Single Relation table</h4>
<p>The above example shows a simple table that is sufficient to create a network. All you need is a single table where each row describes one relation in the network:</p>

<pre>
Relations (Node1ID, Node2ID, (Relation Strength), (Relation Type), (Date), (Directed))
</pre>

<p>The <b>Relation table</b> contains one row for every relation in the data, e.g. a friendship, a letter correspondance, etc. The first two columns are mandatory and specify the source and target node of the relation. The other attributes are optional. </p>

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

