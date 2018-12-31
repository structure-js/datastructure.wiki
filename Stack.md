> Stack is a linear data structure which follows a particular order in which the operations are performed. The order may be LIFO(Last In First Out) or FILO(First In Last Out).

## Properties
- top
- size

## Methods
#### `push(value)`
&emsp; Push the node with a value in the stack.
#### `pop()`
&emsp; Pop the top node of the stack.
#### `top()`
&emsp; Return value of the top node of the stack.
#### `size()`
&emsp; Return size of the stack.
#### `isEmpty()`
&emsp; Check the stack is empty.
#### `clear()`
&emsp; Clear the stack.
# Example

```js
let Stack = require('@structure-js/datastructure').Stack;

let stack = new Stack();
```