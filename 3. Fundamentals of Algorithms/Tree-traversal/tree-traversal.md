Process of visiting every node in a [[tree]]
Different to [[Graph-Traversal]]
	Unique to trees
	Must start at the root

Can do by drawing clockwise path around tree and marking when the path passes by a particular side of a node

Algorithm | Side | Uses
-- | -- | --
Pre-order | Left | Copying a tree
In-order | Underneath | [[binary search tree]] - can only be performed on binary trees
Post-order | Right | Infix to [[reverse polish notation]] conversion, emptying a tree

## Examples
### Pre-order
![[pre-order diagram.png]]

### In-order
![[in-order diagram.png]]

### Post-order
![[post-order diagram.png]]