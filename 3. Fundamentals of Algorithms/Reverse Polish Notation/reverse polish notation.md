Uses postfix - opposite of [[Infix notation]]
Removes need for brackets and confusion over order of operations

Opcode is written after the operand
When the opcode has both pieces of operand data immediately proceeding it, the operation is performed

### Example
3 + 5 in infix notation
is written as 
3 5 +
Which both evaluate to 8

### Conversion
Infix expressions can be converted into RPN by the post-order [[Graph-Traversal]] of an expression [[tree]]
![[rpn conversion.png]]
The tree is then traversed
![[rpn diagramm.png]]
Giving $abc+*d/$

### Evaluation
You can use a [[stack]] to evaluate RPN expressions
Moving left-to-right each term of the expression is pushed onto the stack
When an operator is encountered the top two values of the stack are popped and the operation is performed on them
The result is then pushed onto the stack

### Uses
Removes need for brackets and order-of-operations
Can be executed on a stack
So is good for [[interpreter]]s that are based on a stack (Bytecode etc)