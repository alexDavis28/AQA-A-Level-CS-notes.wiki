Can be represented as lists of numbers, functions or a point in space
![[vector representation.png]]

Represented as a function by a [[dictionary]]
	i.e.: {0:2.0, 1:3.19, 2:-1.0, 3:2.7}
Represented as a list by an [[array]]
Or visually represented as an arrow
A position vector is a point in space relative to the origin (0,0)

#### Vector space over a field
When a vector is written as a N-dimensional vector containing numbers from a given [[Number Systems]] set - integers, real numbers, etc
So Z^4 would be a 4-value(dimensional) vector containing only integers


### Addition
Add each component in each dimension
![[vector addition.png]]

### Scalar multiplication
Used to scale a vector
Multiply each component by a scalar value
![[scalar multiplication.png]]

### Convex combination
Produces a vector between 2 vectors
For the vectors a and b, the convex combination is some expression:
	aX + bY
	where X and Y are both scalars greater than or equal to 0 and X+Y=1

#### Example
![[convex combination example.png]]

### Dot product
Gives a single dumber from multiple vectors that can be used to find the angle between 2 vectors
Find the products of every component in each dimension and sum the results
![[dot product.png]]

##### Cosine angle formula
Used to find angle between two vectors
Divide dot product of a and b by product of their magnitudes (pythagoras)

$cos x = \frac{a∙b}{|a|∙|b|}$
