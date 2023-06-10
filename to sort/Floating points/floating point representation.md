Different to [[fixed point binary]]
- In fixed-point allocation of bits to whole and fractional part is *fixed*
	- Insufficient bits in either part will mean number is truncated or rounded
- Floating point allows for very large or very smal numbers
	- Bits allocated to each section can vary
	- has a much greater range
	- Greater precision
	- But also slower

Expressed in the form $mantissa*2^{exponent}$
	ie: $0.101*2^{4}$
	Similar to standard form

#### In binary
Only the [[mantissa]] and exponents are stored, as base is always 2
The binary point is also not stored - is always after the first bit
Most significant value is always after the binary point


![[Floating point diagram.png]]

The [[two's complement]] representation is used for mantissa and exponent
	The first bit is the sign
![[Pasted image 20230320094642.png]]

Uses a [[normalised floating point representation]] to maximise space available

[[range of floating point]]
[[precision of floating point]]
[[overflow and underflow]]
