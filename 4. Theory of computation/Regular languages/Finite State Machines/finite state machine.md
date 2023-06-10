- can have an output
- abstract model of computation
	- can be implemented
- Have [[state]]s
	- A start state and maybe an accept state
	- double circle marks stop state
- Can be used to check the value of strings in language
	- [[regular expressions]]
- Finite
	- Have a fixed number of states
- Responds to inputs by changing state and/or generating outputs
- depicted in a [[state transition diagram]] or [[state transition table]]

### Applications
- robotics
- control systems
- compilers and network protocols
	- ie: state of [[TCP]] connection
- definiton of language
- [[parity bits]] checking
	- ![[parity bit checker.png]]
		- Checks for even number of 1s
		- Will stay in end state if last input is 1

#### types
- [[acceptors]]
- [[mealy machines]]
- 


### recognising language
- For a string c1c2c3....cn
	- It will be accepted if there is a path from the start state to the end/accept state
		- State c1, end cn
- The recognised language is all strings accepted by the FSM
- And these languages are called "regular languages"


