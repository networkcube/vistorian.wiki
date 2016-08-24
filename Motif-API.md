The Motif API can query substructures in the network such as: 
* clusters,  
* ego networks, and 
* motifs, such as triangles, cliques, etc.

Each of the following functions can be parameterized with a `config` object and returns a `networkcube.Motif`. A `networkcube.Motif` is a simple 
container holding some nodes and some links. 

# Motifs

## Full Ego-Networks

For each passed node, one full ego-network is returned as a motif. A full ego-network 
consists of: 
* the ego node, 
* its immediate neighbors, 
* the links between the ego and its neighbors, and  
* all links between the ego's neighbors. 

```typescript
findFullEgoNetwork(nodes:Node[]):Motif[]
```

## Stars

Among the passed nodes, searches for nodes with a high degree. The min and max degree can be specified in the 
config object. 

```typescript
findStars(nodes:Nodes[], config?:Object):Motif[]`
```

The `config` object is a simple object that holds optional attributes such as: 

```typescript
var config = {
    links:Link[], // if indicated, only those links are taken into consideration
    minNeighborCount:number, // min number of neighbors
    minNeighborCount:number // min number of links (note: there can be multiple links between two nodes)
}
```

## Triangles

From a passed set of nodes, all triangles are returned as an individual motif. 

```typescript
findTriangles(nodes:Nodes[], config?:Object):Motif[]`
```

The `config` object holds optional parameters: 
```typescript
var config={
    links:Link[] // if indicated, only those links are taken into consideration
}
```




