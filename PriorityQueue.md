> Priority queue is an abstract data type which is like a regular queue or stack data structure, but where additionally each element has a "priority" associated with it. In a priority queue, an element with high priority is served before an element with low priority.  
Heap is based on `Complete Binary Tree`

## Time Complexity

|action|time|
|------|---|
|find-top|O(_1_)|
|delete-top|O(_log n_)|
|Insertion|O(_log n_)|

## Properties
#### `list` : `Number`
&emsp; List for elements.
#### `compare` : `Function`
&emsp; Function for compare elements.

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

```
npm i @structure-js/datastructure
```

```js
let CustomObject = function(weight, price){
    this.weight = weight;
    this.price = price;
}

let compare = function(o1, o2){
    return o1.weight/o1.price > o2.weight/o2.price; 
}

let pq = new PriorityQueue(compare);

pq.push(new CustomObject(3,4));
pq.push(new CustomObject(4,1));
pq.push(new CustomObject(5,6));
pq.push(new CustomObject(7,4));
pq.push(new CustomObject(7,3));
pq.push(new CustomObject(9,2));

console.log("pq.top() : ");
console.log(pq.top());
console.log("pq.size : " + pq.size());
console.log(pq._list);
```

#### result
```
pq.top() : 
CustomObject { weight: 9, price: 2 }
pq.size : 6
[ 0,
  CustomObject { weight: 9, price: 2 },
  CustomObject { weight: 7, price: 3 },
  CustomObject { weight: 4, price: 1 },
  CustomObject { weight: 3, price: 4 },
  CustomObject { weight: 7, price: 4 },
  CustomObject { weight: 5, price: 6 } ]
```

Then it would be like this.

<img src="https://github.com/structure-js/images/blob/master/PriorityQueue/1_after_push.png" width=100% height=100% />
<br />
<p align="center"> [Image 1] </p>

### Next, Let's `pop()` each values.
```js
let str = "";
let temp = pq.pop();
str += temp.weight + "-" + temp.price + "\t\t";
temp = pq.pop();
str += temp.weight + "-" + temp.price + "\t\t";
temp = pq.pop();
str += temp.weight + "-" + temp.price + "\t\t";
temp = pq.pop();
str += temp.weight + "-" + temp.price + "\t\t";

console.log(str);

console.log("pq.top() : ");
console.log(pq.top());
console.log("pq.size : " + pq.size());
console.log(pq._list);
```

#### result
```
9-2		4-1		7-3		7-4		
pq.top() : 
CustomObject { weight: 5, price: 6 }
pq.size : 2
[ 0,
  CustomObject { weight: 5, price: 6 },
  CustomObject { weight: 3, price: 4 } ]
```

<img src="https://github.com/structure-js/images/blob/master/PriorityQueue/2_after_pop.png" width=40% height=40% />
<br />
<p align="center"> [Image 2] </p>