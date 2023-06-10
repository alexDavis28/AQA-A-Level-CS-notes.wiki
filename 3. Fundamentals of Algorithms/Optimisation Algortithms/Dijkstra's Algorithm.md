Finds the shortest path between from a starting node in a network modelled as nodes in a [[weighted graph]]

O(N^2) [[Classification of Algorithms]]

Similar to [[breadth-first traversal]] but uses a [[priority queue]]

### Uses
- finding shortest paths
- Satellite navigation systems
- [[packet switching]] in [[router]]s

### Steps
1. Select start and end nodes
2. Create unvisited node list 
	1. Each node has infinite distance from start and no previous node
3. Distance to source is 0
4. Pick lowest distance node in unvisited list
	1. Make it the current node (start node for first time)
	2. Examine each of current node neighbours
		1. Update distance in unvisited list if distance to neighbour from source via current node is less than current known distance
			1. Anything is less than infinity
			2. And set previous node for neighbour to current node
	3. Place current node onto visited list and remove from unvisited list
5. Repeat 4 Until target node found or until no unvisited nodes