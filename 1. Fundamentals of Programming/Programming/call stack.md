A [[stack]] that stores stack frames
Each stack frame represents a [[subroutine]] call and contains the following information:
- return address of the subroutine
- parameters of the subroutine call
- local variables of the subroutine (see [[variable scope]])

If a subroutine calls another, it is nested using [[recursion]]
The calling subroutine will be pushed onto the call stack
When the called subroutine has executed, the calling subroutine will be popped from the stack and computer will return to the execution of the previous subroutine
