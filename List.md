>  Linked list is a linear collection of data elements, whose order is not given by their physical placement in memory. Instead, each element points to the next. It is a data structure consisting of a collection of nodes which together represent a sequence. In its most basic form, each node contains: data, and a reference (in other words, a link) to the next node in the sequence. This structure allows for efficient insertion or removal of elements from any position in the sequence during iteration. More complex variants add additional links, allowing more efficient insertion or removal of nodes at arbitrary positions. A drawback of linked lists is that access time is linear (and difficult to pipeline). Faster access, such as random access, is not feasible. Arrays have better cache locality compared to linked lists

## Time Complexity

|action|time|
|------|---|
|Insertion|O(_1_)|
|Deletion|O(_1_)|
|Search|O(_n_)|

## Properties
- first
- last
- size

## Methods
#### `pushFront(value)`
&emsp; Insert the node with a value in front of the list.
#### `pushBack(value)`
&emsp; Insert the node with a value in back of the list.
#### `popFront()`
&emsp; Delete the node in front of the list.
#### `popBack()`
&emsp; Delete the node in back of the list.
#### `front()`
&emsp; Return value of the node in front of the list.
#### `back()`
&emsp; Return value of the node in back of the list.
#### `size()`
&emsp; Return size of the list.
#### `isEmpty()`
&emsp; Check the list is empty.
#### `clear()`
&emsp; Clear the list.
#### `at(index)`
&emsp; Return the node located at the index of the list.
#### `insert(index,value)`
&emsp; Insert the node at the index position of the list.
#### `delete(index)`
&emsp; Delete the node located at the index of the list.

# Example

### Let's install `@structure-js/datastructure` npm-package.

```
npm i @structure-js/datastructure
```

### If you have installed it, Let's create `List` and `push` some values.

```js
let List = require('@structure-js/datastructure').List;

let list = new List();
list.pushFront(1);
list.pushFront(2);
list.pushFront(3);   
list.pushBack(4);

let str = "";
for(let num of list){
    str += num + "\t";
}
console.log(str);

console.log("list.at(2) : " + list.at(2));
```

#### result

```
3	2	1	4	
list.at(2) : 1
```

Then, It would be like this.

<img src="https://github.com/structure-js/images/blob/master/List/1_after_insert.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>

### Next, Let's delete a node with index `2`.

```js
list.delete(2);

str = "";
for(let num of list){
    str += num + "\t";
}
console.log(str);
```

#### result

```
3	2	4	
```

Then, It would be like this.

<img src="https://github.com/structure-js/images/blob/master/List/2_after_delete.png" width=100% height=100% />
<br />
<p align="center"> [Image 2] </p>

### Next, Let's insert `1` again at index `2`.

```js
list.insert(2, 1);

str = "";
for(let num of list){
    str += num + "\t";
}
```

#### result

```
3	2	1	4	
```

Then, It would be like this.

<img src="https://github.com/structure-js/images/blob/master/List/3_after_insert_again.png" width=100% height=100% />
<br />
<p align="center"> [Image 3] </p>

