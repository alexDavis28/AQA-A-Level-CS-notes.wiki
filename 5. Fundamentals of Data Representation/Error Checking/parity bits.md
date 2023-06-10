A single bit added to the transmitted [[bits]].
Value calculated from transmitted data
Two types:
- Even parity
	- Value of bit is chosen to make total number of 1s even
- Odd parity
	- Value of bit is chosen to make total number of 1s odd

### Parity check
When data is recieved the the total number of 1s is counted
If the result matches the type of parity used and the value of parity bit then no error is detected
Otherwise, the computer asks the sender to re-transmit the data