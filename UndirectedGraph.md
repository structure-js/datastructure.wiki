> UndirectedGraph is a bi-directional graph. 

- ~~Adjacency-Matrix~~

- **Adjacency-List**

## Search Algorithm

### **Dijkstra**

> cannot include negative weights.  

- queue  O(V<sup>2</sup>)

- Min-Heap O(_ElogV_)

### **Bellman-Ford** (O(VE))

> Uni-directional Graph's Bellman-Ford algorithm can include negative-weights. But in UndirectedGraph, it cannot include negative-weights in edge cause it form negative-cycle.

<br>
<br>

```* O(E) ≤ O(V<sup>2</sup>)```

## Properties

- vertexSize
- edgeSize

## Methods

They are all same with `Graph` without addEdge() and removeEdge(). These are add or remove edges twice. 

#### `addVertex(key)`
&emsp; Add vertex to graph that has `key` as its key.
#### `removeVertex(key)`
&emsp; Remove vertex from graph that has `key` as its key.
#### `hasVertex(key)`
&emsp; Return whether graph has vertex that has `key` as its key.
#### `getVertex(key)`
&emsp;  Return `Graph.Vertex` that has `key` as its key.
#### `addEdge(key1, key2, weight)`
&emsp;  Add edge (`key1` -> `key2`) that has `weight` as its weight.
#### `removeEdge(key1, key2)`
&emsp;  Remove edge (`key1` -> `key2`)
#### `hasEdge(key1, key2)`
&emsp;  Return `Graph.Edge` (`key1` -> `key2`)
#### `updateEdgeWeight(key1, key2, newWeight)`
&emsp;  Update edge(`key1`->`key2`)'s weight.
#### `getWeight(key1, key2)`
&emsp;  Return weight of edge(`key1` -> `key2`).
#### `getNeighborsOf(key)`
&emsp;  Return `Iterator` of `Graph.Vertex` around `key`
#### `getDistance(key1, key2)`
&emsp;  Return distance between two vertexes.
#### `getPath(key1, key2)`
&emsp;  Return `Array` of path between two vertexes.
#### `getVertexIterator()`
&emsp;  Return `Iterator` of `Graph.Vertex` in this graph.
#### `getEdgeIterator()`
&emsp;  Return `Iterator` of `Graph.Edge` in this graph.

## Inner classes

### Graph.Vertex

### Graph.Edge

# Example

### Let's install `@structure-js/datastructure` npm-package.

```
npm i @structure-js/datastructure
```

```js
// Import @structure-js/datastructure's UndirectedGraph
let UndirectedGraph = require('@structure-js/datastructure').UndirectedGraph;

// Create graph
let graph = new UndirectedGraph();

// Add vertexes to graph
// Graph.addVertex(key)
graph.addVertex('A');
graph.addVertex('B');
graph.addVertex('C');
graph.addVertex('D');
graph.addVertex('E');
graph.addVertex('F');
graph.addVertex('G');
// If you try to add vertex that already added, throw error
// graph.addVertex('G');    //Already has this vertex : G

// Add edges to graph (Link vertexes)
// Graph.addEdge(key1, key2, weight)
graph.addEdge('A', 'B', 1);
graph.addEdge('A', 'C', 2);
graph.addEdge('B', 'C', 3);
// If you try this, it will throw AlreadyExistEdgeError because you already added A -> C
// graph.addEdge('C', 'A', 3);    // AlreadyExistEdgeError : C -> A
graph.addEdge('C', 'D', 3);
graph.addEdge('C', 'E', 2);
graph.addEdge('D', 'F', 4);
graph.addEdge('E', 'F', 1);
graph.addEdge('E', 'G', 2);
graph.addEdge('G', 'A', 1);
graph.addEdge('G', 'B', 2);
// If you try to add edge that already added, throw error
// graph.addEdge('G', 'B', 2);    // AlreadyExistEdgeError : G -> B
// If you try to add edge that contains non-existent vertex, throw error
// graph.addEdge('H', 'B', 2);    // NotExistError : H

console.log("graph.vertexSize : " + graph.vertexSize);
console.log("graph.edgeSize : " + graph.edgeSize);
```

#### result

```
graph.vertexSize : 7
// This edgeSize is 10. Because addEdge() increase just 'one' edgeSize, although it makes bi-directional edge.
graph.edgeSize : 10
```

Then, this graph would be like this. 

<img src="https://github.com/structure-js/images/blob/master/UndirectedGraph/1_after_insert.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 1]

### Next, Let's delete Edge 'G' to 'A'.

```js
// Remove edge in graph.
// Graph.removeEdge(key1, key2)
graph.removeEdge('G', 'A');

console.log("graph.vertexSize : " + graph.vertexSize);
console.log("graph.edgeSize : " + graph.edgeSize);
```

#### result

```
graph.vertexSize : 7
graph.edgeSize : 9
```

Then, this graph would be like this. 

<img src="https://github.com/structure-js/images/blob/master/UndirectedGraph/2_after_delete_edge_1.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 2]

### Next, Let's delete Vertex 'G'. Then, All edges that contains 'G' will be deleted also.

```js
// Remove vertex in graph, and also remove edges contains that vertex.
// Graph.removeVertex(key)
graph.removeVertex('G');

console.log("graph.vertexSize : " + graph.vertexSize);
console.log("graph.edgeSize : " + graph.edgeSize);
```

#### result

```
graph.vertexSize : 6
graph.edgeSize : 7
```

Then, this graph would be like this.

<img src="https://github.com/structure-js/images/blob/master/UndirectedGraph/2_after_delete_vertex_1.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 3]

### Next, Let's get distance and path between two vertexes.  

This time, this will use `Dijkstra Algorithm` since this graph doesn't have negative-weighted edge.

```js
// return distance between two vertexes.
// Graph.getDistance(key1, key2)
console.log("graph.getDistance('A', 'A') : " + graph.getDistance('A', 'A'));
console.log("graph.getDistance('A', 'B') : " + graph.getDistance('A', 'B'));
console.log("graph.getDistance('A', 'E') : " + graph.getDistance('A', 'E'));
console.log("graph.getDistance('E', 'A') : " + graph.getDistance('E', 'A'));
console.log("graph.getDistance('F', 'A') : " + graph.getDistance('F', 'A'));
    
// return path between two vertexes.
// Graph.getPath(key1, key2)
console.log("graph.getPath('A', 'A') : " + graph.getPath('A', 'A'));
console.log("graph.getPath('A', 'B') : " + graph.getPath('A', 'B'));
console.log("graph.getPath('A', 'E') : " + graph.getPath('A', 'E'));
console.log("graph.getPath('E', 'A') : " + graph.getPath('E', 'A'));
console.log("graph.getPath('F', 'A') : " + graph.getPath('F', 'A'));
```

#### result

```
graph.getDistance('A', 'A') : 0
graph.getDistance('A', 'B') : 1
graph.getDistance('A', 'E') : 4
graph.getDistance('E', 'A') : 4
graph.getDistance('F', 'A') : 5
graph.getPath('A', 'A') : A
graph.getPath('A', 'B') : A,B
graph.getPath('A', 'E') : A,C,E
graph.getPath('E', 'A') : E,C,A
graph.getPath('F', 'A') : F,E,C,A
```

`9007199254740991` is Number.MAX_SAFE_INTEGER (in my test environment).

### Next, Let's update weight in a edge.
```
// Update weight in target edge.
// Graph.updateEdgeWeight(key1, key2, newWeight)
graph.updateEdgeWeight('A', 'B', -2)
```

### Next, Let's get distance and path between two vertexes.  

This time, this will use `Bellman-Ford's Algorithm` since this graph has negative-weighted edge. And it will detect 'negative-cycle'. Because if UndirectedGraph has at least one negative-weighted edge, it form 'negative-cycle'. So, it cannot get shortest distance and path.

```js
// return distance between two vertexes.
// Graph.getDistance(key1, key2)
//
console.log("graph.getDistance('A', 'A') : " + graph.getDistance('A', 'A'));
    
// return path between two vertexes.
// Graph.getPath(key1, key2)
console.log("graph.getPath('A', 'A') : " + graph.getPath('A', 'A'));
```

#### result

```
NegativeCycleError : This graph has at least one negative-cycle.
```