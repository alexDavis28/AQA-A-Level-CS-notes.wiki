Why normalise
- Provides a **unique** representation of the number
- Maximises precison by maximising significant bits in the [[mantissa]]

>[!Normalisation]
>The normalised version of a **positive** fractional number has **no leading zeros after the binary point** — a **normalised positive number always starts as 0, point, 1,0.1**
>The normalised version of a **negative** fractional number has **no leading ones after the binary point** — a **normalised negative number always starts as 1, point, 0,1.0**

So that whenver you write down a number theres only one correct way of writing it
> You cannot shift the binary point again or the value of the number will change (it would appear to be positive as it would have a leading 0).

### how to normalise
-   Moving the binary point **one place to the right** is equal to a **left shift** that **multiplies the number by 2**. Hence, you need to compensate by dividing the number by 2, which you can do by **reducing the exponent by 1**.
-   Moving the binary point **one place to the left** is equal to a **right shift** that **divides the number by 2**. Hence, you need to compensate by multiplying the number by 2, which you can do by **increasing the exponent by 1**.

#### normalising a positive mantissa
![[pos mantissa normalisation.png]]

#### Normalising a negative mantissa
![[negative mantissa normalisation.png]]