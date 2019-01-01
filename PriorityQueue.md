> Priority queue is an abstract data type which is like a regular queue or stack data structure, but where additionally each element has a "priority" associated with it. In a priority queue, an element with high priority is served before an element with low priority.
## Properties
- list
- compare

## Methods
#### `push(value)`
&emsp; Push the node with a value to priority queue.
#### `pop(value)`
&emsp; Pop the node from the top of the priority queue.
#### `top()`
&emsp; Return the node from the top of the priority queue.
#### `size()`
&emsp; Return size of the priority queue.
#### `isEmpty()`
&emsp; Check the priority queue is empty.
#### `clear()`
&emsp; Clear the priority queue.
# Example

```js
let PriorityQueue = require('@structure-js/datastructure').PriorityQueue;
let compare = (x, y) => {
    // User-defined comparison function
    return x > y;
}
let priorityQueue = new PriorityQueue(compare);
```