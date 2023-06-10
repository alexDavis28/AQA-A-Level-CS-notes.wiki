general model of computation - can be defined to represent any computation
from Alan Turing - interested in computability in 1936

- theoretical machine that could carry out any algorithm no matter how complex
- A computer with a single fixed program, expressed with:
	- A finite set of states in a state transition diagram
		- A start state
		- At least one state
		- A halting state
	- A finite alphabet of symbols
		- Generally binary, 0 1 and blank
	- An infinite tape with marked off squares
	- A sensing read-write head that can travel along the tape - one square at a time
- Components
	- Tape that can be read from and written to
	- Controller (program) that determines what happens at each cell
	- ![[read-write tape.png]]
- The controller
	- A [[4. Theory of computation/Regular languages/Finite State Machines/finite state machine]] telling the Turing machine what to do next
		- ![[FSM tape.png]]
		- ![[tape example.png]]
	- In any one transition can:
		- Read symbol on tape
		- Erase or write new symbol on tape
		- Move left or right by a single space
- Transition functions
	- Represents the transition arc between two states on a [[state transition diagram]]
	- Represented using a lowercase delta **δ**
	- $δ(Current state, input symbol) = (Next state, Output symbol, Head move)$
		- ie: $δ(S0, 1) = (S1, 0, L)$
- Importance of Turing machines - is spec?
	- Provides definition of what is **computable**
		- If a function is computable then there exists a Turing machine which will halt after producing the correct output for all specified inputs
			- Must end on halt/accept state
		- The Turing machine describes the algorithm for that function
	- If a function is non-computable then no such Turing machine exists

>[!Church-Turing thesis]
>If an algorithm exists for any process then it can be described by a Turing machine
>"Anything computable is computable by a Turing machine"

#### Universal Turing machine (UTM)
- Turing machine that executes other Turing machines - can compute anything that is computable
- Reads from tape:
	- Definition of a Turing machine T - the program to be run
	- The input data D
- Can simulate the behavior of *any* Turing machine
- ![[UTM.png]]
- Formal definition
	- UTM U is an interpreter that reads the description \<M\> of any Turing machine M and faithfully executes operations on data D precisely as M does
	- Description \<M\> is written at beginning of tape, followed by D
- Was used to developed the [[Stored program concept]]
	- Neumann and co at [Institute for Advanced Study](https://en.wikipedia.org/wiki/Institute_for_Advanced_Study)
	- 
