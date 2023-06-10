The Fetch-Decode-Execute cycle is continuously performed the [[CPU]]

#### Fetch
Next instruction is retrieved from the [[main memory]]
1. Contents of the [[program counter]] (the address of the next instruction) is coped to the [[memory address register]]
2. The contents of the [[memory address register]] are coped to the [[main memory]] by the [[address bus]]
3. The instruction is sent from the [[main memory]] to the [[memory buffer register]] by the [[data bus]]
4. [[program counter]] is incremented by one
5. Contents of the [[memory buffer register]] are coped to the [[current instruction register]]

#### Decode
The fetched instruction is decoded
1. Contents of the [[current instruction register]] is decoded by the [[control unit]]
2. Decoded instruction is split into the [[opcode]] and [[operands]]

#### Execute
Instruction is carried out
1. Any data required by the instruction is fetched and stored in general-purpose [[registers]]
2. The instructions is carried out by the [[ALU]]
3. Results of the calculation are stored in general-purpose [[registers]] or [[main memory]]

#### Checking for interrupts
The contents of the [[status register]] are then checked for changes that would indicate [[interrupts]]

