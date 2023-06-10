notation to describe languages - a "meta language"
	used to describe the structure (syntax) and grammar of another language

Left hand is defined by the right hand side

Used production rules ([[context-free grammar]]) to describe the syntax rules of a language
	A concise way of specifying syntax of a programming language
		First used to describe the Algol-60 language

![[Pasted image 20230330135718.png]]

### Rules
- Nonterminals enclosed in \<\>
	- Can be broken-down further - into some combination of terminals and more nonterminals
	- \<expression\>, \<identifier\>
- Terminals
	- Text without any brackets
	- 
- Alternatives indicated by |
	- \<digit\> ::= 0 | 1
- Recursive definitions - [[recursion]] - allows BNF to represent languages that cannot be represented by [[regular language]]
	- \<integer\> ::= \<digit\> | \<digit\>\<integer\>
- Derivation
	- Repeated application of rules, starting with start symbol and ending with sentence

### BNF and [[regular expressions]]

A [[regular language]] is specified by a regular expression and an equivalent [[finite state machine]]

![[Pasted image 20230330140607.png]]

Non-regular languages can be defined using BNF, but not with RegEx
	**Regular expressions don't support recursive definitions, but BNF does**
	Some but not all
![[Pasted image 20230330140709.png]]

See also:
[[syntax diagrams]]
