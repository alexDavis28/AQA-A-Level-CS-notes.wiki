Used to store data with constant retrieval of O(1)

Uses a [[hashing algorithm]] to generate a **key** from a **value**

The value is stored in a table alongside the generated key
When a value is looked up, the hash is calculated and used to locate to the corresponding position in the table

### Dealing with collisions
Ideal hashing algorithms would never produce the same hash for different inputs, but that isn't the case - this results in collisions and data being overwritten
This has to be solved with **rehashing**

#### Closed hashing/open addressing
In the event of a collision, assign the value to the next available slot in the table
Consequences:
- Takes more space - increases clustering (chances of collisions in area)
- Number of rows in table has to be greater than max records by ~1/3
- Increases complexity to O(N) - has to iterate to find value
#### Open hashing/closed addressing
Hash table includes a [[pointer]] field referencing a linked list
In the event of a collision, the colliding record is placed into the linked list
Consequences:
- Lookup time is O(N/K) - O(N)
	- Where K is size of [[linked list]]
	- Still faster than linear search