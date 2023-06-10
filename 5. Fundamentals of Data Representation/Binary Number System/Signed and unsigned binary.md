[[binary - aka base 2]] values have to be designated as either signed or unsigned binary
## Unsigned binary
- Represents only positive numbers
- For n [[bits]] there are $2^{n}$ permutations
- Range of values that can be represented is 0 to $2^{n - 1}$
	- Ie: n = 8 means that 256 numbers can be represented: 0 to 255#
- [[Multiplying unsigned binary]] 
## Signed binary with two's complement
- Value starting with 1 is negative, 0 is positive
- Converting from to convert from [[base 10 - aka decimal or denary]] to two's complement binary;
	1. Write binary form of number as if it was positive
	2. Invert every digit (0->1 and vice versa)
	3. Add 1
- Do the same to convert back
- Subtraction of binary numbers:
	- Perform addition of negative number
	- A - B = A + -B
	- Ignore overflow bits
- Range
	- $2^{n-1} - 1$ to $-2^{n-1}$
	- 
- 
