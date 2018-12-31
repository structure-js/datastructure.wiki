> Tree is a non-linear data structure simulates a hierarchical tree structure, with a root value and sub-trees of children with a parent node, represented as a set of linked nodes.  
This tree cannot have any duplicate node.

## Properties

#### `nodeSize` : `Number`
&emsp; Number of nodes in this tree.

#### `height` : `Number`
&emsp; Height of this tree.

#### `root` : `Tree.Node`
&emsp; Root node of this tree. 

## Methods

#### `insertTo(targetValue, newValue)`
&emsp; Insert a 'new child-node with value `targetValue`' to 'old node with value `newValue`'.

#### `isEmpty()`
&emsp; Return whether this tree hasn't any node.

#### `contains(value)`
&emsp; Return whether this tree has a node with value `value`.

#### `getNode(value)`
&emsp; Return the node with value `value`.

#### `deleteNode(value)`
&emsp; Delete and return the node with value `value`.

#### `bfsIterator()`
&emsp; Return `Iterator` of `Tree.Node` for BFS(Breadth First Search).

#### `dfsIterator()`
&emsp; Return `Iterator` of `Tree.Node` for DFS(Depth First Search) post-order.

#### `dfsIteratorPreOrder()`
&emsp; Return `Iterator` of `Tree.Node` for DFS(Depth First Search) pre-order.

# Inner classes

## Tree.Node

### Properties

#### `value` : `Number`
&emsp; 

#### `parent` : `Tree.Node`
&emsp; 

#### `children` : `Array` of `Tree.Node`
&emsp; 

### Methods

#### `isRoot()`
&emsp; Return whether this node is a root of tree.

# Example

### Let's install `@structure-js/datastructure` npm-package.

```
npm i @structure-js/datastructure
```

```js
let Tree = require('@structure-js/datastructure').Tree;

// Create `Tree` object and set Root.
let tree = new Tree();
tree.setRoot(2);

// or like this. ( Create Tree + Set Root 2 )
// let tree = new Tree(2);

// Insert a 'new child-node with value `3`' to 'old node with value `2`'.
tree.insertTo(2,3);
// Insert a 'new child-node with value `4`' to 'old node with value `2`'.
tree.insertTo(2,4);
// Insert a 'new child-node with value `5`' to 'old node with value `2`'.
tree.insertTo(2,5);
// Insert a 'new child-node with value `1`' to 'old node with value `5`'.
tree.insertTo(5,1);

// Insert a 'new child-node with value `2`' to 'old node with value `5`'.
// But, this throw `AlreadyExistError` because this tree already has `node with value 2`.
//tree.insertTo(5,2);

console.log("tree.nodeSize : " + tree.nodeSize);
console.log("tree.root.value : " + tree.root.value);
console.log("tree.root.getParent() : " + tree.root.getParent());
console.log("tree.root.children : ");
console.log(tree.root.children);
```

#### result

```tree.root.value : 2
tree.root.getParent() : null
tree.root.children : 
[ { value: 3,
    parent:
     { value: 2, parent: null, children: [Circular], childrenSize: 3 },
    children: [],
    childrenSize: 0 },
  { value: 4,
    parent:
     { value: 2, parent: null, children: [Circular], childrenSize: 3 },
    children: [],
    childrenSize: 0 },
  { value: 5,
    parent:
     { value: 2, parent: null, children: [Circular], childrenSize: 3 },
    children: [ [Object] ],
    childrenSize: 1 } ]
tree.nodeSize : 5
```

<img src="https://github.com/structure-js/images/blob/master/Tree/1_after_insert.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 1]


#### Then, Let's traverse this tree.
```js
console.log("Breadth First Search")
for(let node of tree.bfsIterator()){
    process.stdout.write(node.value + "\t");
}
console.log();

console.log("Depth First Search post-order")
for(let node of tree.dfsIterator()){
    process.stdout.write(node.value + "\t");
}
console.log();

console.log("Depth First Search pre-order")
for(let node of tree.dfsIteratorPreOrder()){
    process.stdout.write(node.value + "\t");
}
```

#### result
```
Breadth First Search
2	3	4	5	1	
Depth First Search post-order
3	4	1	5	2	
Depth First Search pre-order
2	3	4	5	1	
```

<img src="https://github.com/structure-js/images/blob/master/Tree/2_bfs.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 2 - BFS]


<img src="https://github.com/structure-js/images/blob/master/Tree/3_dfs_post_order.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 3 - DFS post-order]


<img src="https://github.com/structure-js/images/blob/master/Tree/4_dfs_pre_order.png" width=40% height=40% />
<br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[Image 4 - DFS pre-order]
