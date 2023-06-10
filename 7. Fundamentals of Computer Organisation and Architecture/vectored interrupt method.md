When an interrupt occurs, the processor stops executing the program and stores the contents of [[registers]] on the [[system stack]] - "saving the volatile environment"

>[!FDE Cycle]
>Check for interrupts occurs at the end of the FDE cycle, so instruction execution isn't paused
	
It then loads an interrupt service routine to handle that interrupt
When the interrupt has been handled, the volatile environment is restored
