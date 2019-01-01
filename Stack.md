> Stack is a linear data structure which follows a particular order in which the operations are performed. The order may be LIFO(Last In First Out) or FILO(First In Last Out).

## Properties
#### `top` : `Stack.Node`
&emsp; Top node of stack.

#### `size` : `Number`
&emsp; Size of stack.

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

```
npm i @structure-js/datastructure
```

```js
let Stack = require('@structure-js/datastructure').Stack;

let stack = new Stack();

stack.push(3);
stack.push(1);
stack.push(13);
stack.push(12);
stack.push(7);
stack.push(9);

console.log("stack.top() : " + stack.top());
console.log("stack.size() : " + stack.size());
```

#### result
```
stack.top() : 9
stack.size() : 6
```

Then it would be like this.

<img src="https://github.com/structure-js/images/blob/master/Stack/1_after_push.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>
### Next, Let's `pop` each values.

```js
let str = "";
str += stack.pop() + "\t";
str += stack.pop() + "\t";
str += stack.pop() + "\t";
str += stack.pop() + "\t";

console.log(str);

console.log("stack.top() : " + stack.top());
console.log("stack.size() : " + stack.size());
```

#### result

```
9	7	12	13	
stack.top() : 1
stack.size() : 2
```

Then, It would be like this

<img src="https://github.com/structure-js/images/blob/master/Stack/2_after_pop.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>