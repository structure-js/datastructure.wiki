> BinarySearchTree keep its keys in sorted order, so that lookup and other operations can use the principle of binary search.  
This is implemented using 'Red-black tree'. Red-black tree is a kind of self-balancing binary search tree.  Each node of the binary tree has an extra bit, and that bit is often interpreted as the color (red or black) of the node. These color bits are used to ensure the tree remains approximately balanced during insertions and deletions.

# Time Complexity

|action|avg|worst|
|------|---|-----|
|Insertion|O(_log n_)|O(_log n_)|
|Deletion|O(_log n_)|O(_log n_)|
|Search|O(_log n_)|O(_log n_)|

# Example

```js
let BinarySearchTree = require('@structure-js/datastructure').BinarySearchTree;

let bst = new BinarySearchTree();
```