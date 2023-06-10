A [[stack]] that stores:
- return addresses
- parameters
- local variables (see [[variable scope]])

for each [[subroutine]] call

If a subroutine calls another, it is nested
The calling subroutine will be pushed onto the call stack
When the called subroutine has executed, the calling subroutine will be popped from the stack and execution will resume
