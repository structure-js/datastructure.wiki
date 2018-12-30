> blahblah

- Adjacency-Matrix

- Adjacency-List

# Search Algorithm

### **Dijkstra**

> cannot include negative weights.  

- queue  O(V<sup>2</sup>)

- Min-Heap O(_ElogV_)

### **Bellman-Ford** (O(VE))

> can include negative weights.

</br>
</br>
```* O(E) ≤ O(V<sup>2</sup>)```

# Example

```js
let Graph = require('@structure-js/datastructure').Graph;

let graph = new Graph();
```