> Double-ended queue (abbreviated to deque) is an abstract data type that generalizes a queue, for which elements can be added to or removed from either the front (head) or back (tail).

## Properties

#### `first` : `Deque.Node`
&emsp; First node of Deque.

#### `last` : `Deque.Node`
&emsp; last node of Deque.

#### `size` : `Number`
&emsp; Size of Deque.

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

```
npm i @structure-js/datastructure
```

```js
let Deque = require('@structure-js/datastructure').Deque;

let deque = new Deque();

deque.pushFront(3);
deque.pushFront(1);
deque.pushFront(13);
deque.pushBack(12);
deque.pushBack(7);
deque.pushBack(9);

console.log("deque.front() : " +deque.front());
console.log("deque.back() : " +deque.back());
console.log("deque.size() : " +deque.size());
```

#### result
```
deque.front() : 13
deque.back() : 9
deque.size() : 6
```

Then it would be like this.

<img src="https://github.com/structure-js/images/blob/master/Deque/1_after_push.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>

### Next, Let's `popFront()` or `popBack()` each values.
```js
let str = "";
str += deque.popFront() + "\t";
str += deque.popFront() + "\t";
str += deque.popBack() + "\t";
str += deque.popBack() + "\t";

console.log(str);

console.log("deque.front() : " +deque.front());
console.log("deque.back() : " +deque.back());
console.log("deque.size() : " +deque.size());
```

#### result
```
13	1	9	7	
deque.front() : 3
deque.back() : 12
deque.size() : 2
```

<img src="https://github.com/structure-js/images/blob/master/Deque/2_after_pop.png" width=100% height=100% />
<br />
<p align="center"> [Image 2] </p>