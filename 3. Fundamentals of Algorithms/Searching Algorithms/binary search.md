Can be done on any *ordered* [[array]]
Data must be sorted by a [[Sorting Algorithms]]


### Method
Midpoint of list is checked
Determine if the target is higher or lower than the midpoint
If it is lower, discard the upper half and vice versa

```
BinarySearch(Target, ArrayofNames)
	Integer TopPointer
	Integer BottomPointer
	Integer Midpoint
	Boolean Found
	Found ← FALSE
	BottomPointer ← 0
	TopPointer ← ArrayofNames Count - 1
	Do Until Found = TRUE or TopPointer < BottomPointer
		Midpoint = int mid TopPointer, BottomPointer
		If ArrayofNames(Midpoint) = Target
			Found = TRUE
		ElseIf ArrayofNames(Midpoint) > Target
			TopPointer = Midpoint - 1
		ElseIf ArrayofNames(Midpoint) < Target
			BottomPointer = Midpoint + 1
		End If
	Loop
	If Found = TRUE
		Output Target found at Midpoint
	Else
		Output Target not found
	End if
```

Can be done through [[recursion]]
