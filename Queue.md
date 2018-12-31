> Queue is a linear structure which follows a particular order in which the operations are performed. The order is First In First Out (FIFO).

## Properties
- first
- last
- size

## Methods
#### `push(value)`
&emsp; Push the node with a value in the queue.
#### `pop()`
&emsp; Pop the front node of the queue.
#### `front()`
&emsp; Return value of the front node of the queue.
#### `size()`
&emsp; Return size of the queue.
#### `isEmpty()`
&emsp; Check the queue is empty.
#### `clear()`
&emsp; Clear the queue.

# Example

```js
let Queue = require('@structure-js/datastructure').Queue;

let queue = new Queue();
```