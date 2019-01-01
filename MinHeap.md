> Min-Heap the key present at the root node must be minimum among the keys present at all of it’s children. The same property must be recursively true for all sub-trees in that Binary Tree.
## Properties
- list
- compare

## Methods
#### `push(value)`
&emsp; Push the node with a value to heap.
#### `pop(value)`
&emsp; Pop the node from the top of the heap.
#### `top()`
&emsp; Return the node from the top of the heap.
#### `size()`
&emsp; Return size of the heap.
#### `isEmpty()`
&emsp; Check the heap is empty.
#### `clear()`
&emsp; Clear the heap.
# Example

```js
let MinHeap = require('@structure-js/datastructure').MinHeap;

let minHeap = new MinHeap();
```