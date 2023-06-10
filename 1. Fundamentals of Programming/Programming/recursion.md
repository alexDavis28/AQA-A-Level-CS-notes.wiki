A recursive [[subroutine]] is one that is defined in terms of itself
	It calls itself

Must have a **base case** which must be met at some point (other case is **recursive case**)
	This is the case wherein the arguments of the function do not use [[recursion]] to produce a result

If no base case, then it will never stop running and result in a [[stack overflow]]
After each call the calling subroutine is pushed to the [[call stack]] as a stack frame

Recursion can be used to solve divide-and-conquer problems, i.e. finding the factorial of a number
