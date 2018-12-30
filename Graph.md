> blahblah

- Adjacency-Matrix

- Adjacency-List

# Search Algorithm

### **Dijkstra**

> cannot include negative weights.  
O(E) ≤ O(V<sup>2</sup>)

- queue  O(V<sup>2</sup>)

- Min-Heap O(_ElogV_)

### **Bellman-Ford** (O(VE))

> can include negative weights.

# Example

```js
let Graph = require('@structure-js/datastructure').Graph;

let graph = new Graph();
```