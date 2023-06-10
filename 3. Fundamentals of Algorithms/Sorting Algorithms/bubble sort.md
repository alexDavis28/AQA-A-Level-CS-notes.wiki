Makes *passes* through an [[array]] and swap adjacent items if they are not in the correct order
Stop passing when a pass is made and no swaps are performed
Worst case is n-1 passes where n is the length of the array
Can be improved by using a flag for checking if a swap has been made, n -> n-1
O(n^2) worst-case time performance - inefficient
