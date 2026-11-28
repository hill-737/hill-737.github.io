Modular arithmetic 

It doesn’t matter if you mod things before or after adding, subtracting, or exponentiating 

 

An example: 

(5+7) mod 4 

 

We can do addition and then take the modulus 

(5+7) mod 4 = 12 mod 4 = 0 mod 4 

 

Or we can take the modulus of the operands first 

5 mod 4 = 1 

7 mod 4 = 3 

(1+3) mod 4 = 4 mod 4 = 0 mod 4 

This lets us keep numbers smaller when we are doing operations, making them faster 

 

Another example: 

(5^3) mod 7 = 125 mod 7 

 

This is a bit annoying to simplify, so let's do it differently 

(5^3) mod 7 = (5 x 5 x 5) mod 7 = (25 x 5) mod 7 

25 mod 7 = 4 mod 7 

 

We can sub this value in 

(4 x 5) mod 7 = 20 mod 7 = 6 mod 7 

 

How do we do division? 

10 / 8 mod 11 

 

First, we can rewrite this as multiplying by the inverse of the denominator 

This is the only way to do division when working under a modulus. 

 

10 x 8^-1 mod 11 

 

But how do we find the multiplicative inverse of 8? 

First we should check that it exists. 

 

The multiplicative inverse only exists if the greatest common divisor of the number and the modulus is 1. We can only divide if the multiplicative inverse exists. 

This means that they share no common factors 

 

So, we are checking 8 (our number) and 11 (the modulus) 

8 = 2 x 4  

11 = 11 (prime) 

They share no factors, so a multiplicative inverse must exist 

 

Let's find it! 

We know that it must be 1 more than a multiple of the modulus as it should be equal to 1 mod n 

We are trying to find something we can multiply our number by to give 1 mod 11 

So we are looking for a multiple of 8 which is one more than a multiple of 11 

11 + 1 = 12  

22 + 1 = 23 

33 + 1 = 34 

44 + 1 = 45 

55 + 1 = 56 

 

We can see that 56 is 1 more than 55 (11 x 5), and a multiple of 8, therefore this is our multiplicative inverse. 

When we are working under mod 11, the multiplicative inverse of 8 is 5 

 

Now, sub this back into the equation 

10 x 8^-1 mod 11 = 10 x 5 mod 11 = 50 mod 11 = 6 mod 11 

 

Therefore, 10 / 8 mod 11 = 6 mod 11 
