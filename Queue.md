> Queue is a linear structure which follows a particular order in which the operations are performed. The order is First In First Out (FIFO).

## Properties
#### `first` : `Queue.Node`
#### `last` : `Queue.Node`
#### `size` : `Number`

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

```
npm i @structure-js/datastructure
```

```js
let Queue = require('@structure-js/datastructure').Queue;

let queue = new Queue();

queue.push(3);
queue.push(1);
queue.push(13);
queue.push(12);
queue.push(7);
queue.push(9);

console.log("queue.front() : " +queue.front());
console.log("queue.size() : " +queue.size());
```

#### result
```
queue.front() : 3
queue.size() : 6
```

Then it would be like this.

<img src="https://github.com/structure-js/images/blob/master/Queue/1_after_push.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>

### Next, Let's `pop` each values.
```js
let str = "";
str += queue.pop() + "\t";
str += queue.pop() + "\t";
str += queue.pop() + "\t";
str += queue.pop() + "\t";

console.log(str);

console.log("queue.front() : " +queue.front());
console.log("queue.size() : " +queue.size());
```

#### result
```
3	1	13	12	
queue.front() : 7
queue.size() : 2
```

<img src="https://github.com/structure-js/images/blob/master/Queue/2_after_pop.png" width=100% height=100% />
<br />
<p align="center"> [Image 2] </p>