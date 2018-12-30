> A Graph is a non-linear data structure consisting of nodes and edges. This is implemented with Adjacency List.

- Adjacency-Matrix

- Adjacency-List

## Search Algorithm

### **Dijkstra**

> cannot include negative weights.  

- queue  O(V<sup>2</sup>)

- Min-Heap O(_ElogV_)

### **Bellman-Ford** (O(VE))

> can include negative weights.

<br>
<br>

```* O(E) ≤ O(V<sup>2</sup>)```

## Properties

- vertexSize
- edgeSize

## Methods



## Inner classes

### Graph.Vertex

### Graph.Edge

# Example

```js
// Import @structure-js/datastructure's Graph
let Graph = require('@structure-js/datastructure').Graph;

// Create graph
let graph = new Graph();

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
graph.addEdge('C', 'A', 3);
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

```
graph.vertexSize : 7
graph.edgeSize : 11
```

Then, this graph would be like this. [Image 1]



Next, Let's delete Edge 'G' to 'A'.

```js
graph.removeEdge('G', 'A');

console.log("graph.vertexSize : " + graph.vertexSize);
console.log("graph.edgeSize : " + graph.edgeSize);
```

```
graph.vertexSize : 7
graph.edgeSize : 10
```

Next, Let's delete Vertex 'G'. Then, All edges that contains 'G' will be deleted also.

```js
graph.removeVertex('G');

console.log("graph.vertexSize : " + graph.vertexSize);
console.log("graph.edgeSize : " + graph.edgeSize);
```

```
graph.vertexSize : 6
graph.edgeSize : 8
```

