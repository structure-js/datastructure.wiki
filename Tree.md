> Tree is a non-linear data structure simulates a hierarchical tree structure, with a root value and sub-trees of children with a parent node, represented as a set of linked nodes.  
This tree cannot have any duplicate node.

# Properties

#### nodeSize : `Number`

&emsp; Number of nodes in this tree.

#### height : `Number`

&emsp; Height of this tree.

#### root : `Tree.Node`

&emsp; Root node of this tree. 

# Methods

#### `insertTo(targetValue, newValue)`
&emsp; Insert a 'new child-node with value `targetValue`' to 'old node with value `newValue`'.

# Inner classes

### Tree.Node

#### Properties

- 

#### Methods

- 

# Example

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