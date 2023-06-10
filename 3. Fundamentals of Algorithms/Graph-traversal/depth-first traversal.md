A form of [[Graph-Traversal]] where a branch of a [[graph]] is fully explored before the next branch
Uses a [[stack]] and [[recursion]]
Can be performed on any connected graph
Useful for mazes

### Process
Process is called on first node A
Node is marked as visited
For each neighbour, if the neighbour has not been visited:
	The current process is pushed onto the [[call stack]]
	The process is called on the neighbouring node
	And so on and so forth

![[depth first diagram.png]]
