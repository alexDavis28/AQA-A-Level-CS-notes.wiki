Uses a [[queue]] to store vertices to visit
Works on any connected [[graph]]
Useful for determining the shortest path on an unweighted [[graph]]

### Process
Mark all vertices as unvisited
Choose a starting vertex
Visit the vertex
Enqueue the starting vertex
While the queue is not empty:
	Dequeue vertex
	For each neighbour of that vertex
	If neighbour not visited:
		Visit neighbour and enqueue neighbour
Queue is empty once all nodes visited