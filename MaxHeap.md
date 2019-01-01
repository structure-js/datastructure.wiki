> Max-Heap the key present at the root node must be greatest among the keys present at all of it’s children. The same property must be recursively true for all sub-trees in that Binary Tree.
Heap is based on `Complete Binary Tree`.

## Time Complexity

|action|time|
|------|---|
|find-max|O(_log n_)|
|delete-top|O(_log n_)|
|Insertion|O(_log n_)|

## Properties
#### `list` : `Array`
&emsp; list of 
#### `compare` : `Function`
&emsp; Function for compare value.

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

```
npm i @structure-js/datastructure
```

```js
    
var mh = new MaxHeap();
mh.push(1);
mh.push(6);
mh.push(3);
mh.push(8);
mh.push(2);
mh.push(10);
mh.push(13);
mh.push(11);
mh.push(9);

console.log("mh.top() : " + mh.top());
console.log("mh.size : " + mh.size);
console.log(mh._list);
```

#### result
```
mh.top() : 13
mh.size : 9
[ 0, 13, 11, 10, 9, 2, 3, 8, 1, 6 ]
```

Then it would be like this.

<img src="https://github.com/structure-js/images/blob/master/MaxHeap/1_after_push.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>

### Next, Let's `pop()` each values.
```js
let str = "";
str += mh.pop() + "\t";
str += mh.pop() + "\t";
str += mh.pop() + "\t";
str += mh.pop() + "\t";
str += mh.pop() + "\t";

console.log(str);

console.log("mh.top() : " + mh.top());
console.log("mh.size : " + mh.size);
console.log(mh._list);
```

#### result
```
13	11	10	9	8	
mh.top() : 6
mh.size : 4
[ 0, 6, 2, 3, 1 ]
```

<img src="https://github.com/structure-js/images/blob/master/MaxHeap/2_after_pop.png" width=100% height=100% />
<br />
<p align="center"> [Image 2] </p>