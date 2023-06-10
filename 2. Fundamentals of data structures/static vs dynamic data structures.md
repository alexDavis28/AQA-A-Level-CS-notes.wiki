## Static structures
- Fixed size - amount of [[RAM]] they use is decided at [[design time]] when declared
	- Used sequential, contiguous section of memory
- Examples
	- Static [[array]]
- Advantages
	- Random access data structures - same access time for every element
- Disadvantages
	- Not possible to increase size
		- If full, can only add data by deleting data
		- Or experience [[stack overflows]] error
	- Have to be oversized which wastes memory

## Dynamic structures
- Dynamic size - amount of memory assigned can be changed at [[runtime]] as needed
	- Not contiguous memory
- Each item of data is stored alongside a [[pointer]] reference to where the next piece of data is stored
- Advantages:
	- Simply adds new memory locations as needed
	- Only as much memory as needed
- Disadvantages:
	- Requires more work to set up and traverse
	- Pointer takes up space
	- Inconsistent access time
		- Lots of dereferencing to reach a point far along in the structure