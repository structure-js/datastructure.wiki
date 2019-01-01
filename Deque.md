> Double-ended queue (abbreviated to deque) is an abstract data type that generalizes a queue, for which elements can be added to or removed from either the front (head) or back (tail).

## Properties
- first
- last
- size
## Methods
#### `pushFront(value)`
&emsp; Insert the node with a value in front of the deque.
#### `pushBack(value)`
&emsp; Insert the node with a value in back of the deque.
#### `popFront()`
&emsp; Delete the node in front of the deque.
#### `popBack()`
&emsp; Delete the node in back of the deque.
#### `front()`
&emsp; Return value of the node in front of the deque.
#### `back()`
&emsp; Return value of the node in back of the deque.
#### `size()`
&emsp; Return size of the deque.
#### `isEmpty()`
&emsp; Check the dequeis empty.
#### `clear()`
&emsp; Clear the deque.

# Example

```js
let Deque = require('@structure-js/datastructure').Deque;

let deque = new Deque();
```