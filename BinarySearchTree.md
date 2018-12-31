> BinarySearchTree keep its keys in sorted order, so that lookup and other operations can use the principle of binary search.  
This is implemented using 'Red-black tree'. Red-black tree is a kind of self-balancing binary search tree.  Each node of the binary tree has an extra bit, and that bit is often interpreted as the color (red or black) of the node. These color bits are used to ensure the tree remains approximately balanced during insertions and deletions.

## Time Complexity

|action|avg|worst|
|------|---|-----|
|Insertion|O(_log n_)|O(_log n_)|
|Deletion|O(_log n_)|O(_log n_)|
|Search|O(_log n_)|O(_log n_)|

## Properties

#### `size` : `Number`
&emsp; Number of nodes in this tree.

#### `height` : `Number`
&emsp; Height of this tree.

#### `root` : `Tree.Node`
&emsp; Root node of this tree. 

#### `compare(value1, value2)` : `Function`
&emsp; 


## Methods

#### `insert(value)`
&emsp; Insert a new node with value `value`.

#### `isEmpty()`
&emsp; Return whether this tree hasn't any node.

#### `contains(value)`
&emsp; Return whether this tree has a node with value `value`.

#### `getNode(value)`
&emsp; Return the node with value `value`.

#### `delete(value)`
&emsp; Delete the node with value `value`.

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

# Example

```js
let BinarySearchTree = require('@structure-js/datastructure').BinarySearchTree;

let bst = new BinarySearchTree();
```