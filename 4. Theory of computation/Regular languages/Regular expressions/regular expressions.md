- specifies in rules the valid strings of a language
- can be represented with [[4. Theory of computation/Regular languages/Finite State Machines/finite state machine]] and vice versa
	- ![[regex FSM diagram.png]]

### Uses:
- searching for strings
- Validating syntax
	- emails
	- links

Metacharacter | Name | Example | Matches
-- | -- | -- | --
\| | Or | a\|b | "a" or "b"
None | Concatenation | ab | "ab"
 \* | 0 or more | a* | any number of "a" or nothing
 ? | 1 or 0 | b? | "b" or nothing
\+ | 1 or more | a+ | at least one "a"
() |Grouping | (ab) | Matches section "ab"

can be used to specify a [[regular language]]
