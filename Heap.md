> Heap is a special Tree-based data structure in which the tree is a complete binary tree. Generally, Heaps can be of two types

## Time Complexity

|action|time|
|------|---|
|find-top|O(_log n_)|
|delete-top|O(_log n_)|
|Insertion|O(_log n_)|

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
let Heap = require('@structure-js/datastructure').Heap;

let heap = new Heap();
```