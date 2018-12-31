> Tree is a non-linear data structure simulates a hierarchical tree structure, with a root value and sub-trees of children with a parent node, represented as a set of linked nodes.  
This tree cannot have any duplicate node.

# Parameters

- nodeSize
- height
- root

# Methods

#### `insertTo(targetValue, newValue)`

# Inner classes

## Tree.Node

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
```

