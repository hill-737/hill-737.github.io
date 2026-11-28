---
layout: post
title: "Modular Arithmetic Primer"
date: 2026-11-10 17:00:00 +0000
---
Modular arithmetic is the mathematical basis for many cryptographic algorithms, such as RSA and Diffie-Hellman key exchange.

Whilst we typically imagine numbers as being on a line, with modular arithmetic we imagine a series of positive integers forming a loop or a ring. Once we reach the biggest number, we loop back around to `0`. When counting up under modulus `4` we get `0, 1, 2, 3, 0, 1, 2, 3, ...` etc. 

To calculate the solution, divide the value by the modulus and output the **remainder**.

## Basis in Classical Ciphers
Some of the earliest methods of concealing information are simple operations performed under a modulus. For example, in a **Caesar cipher** letters are shifted in alphabetical order. With a shift of 3 `ABCD` becomes `DEFG`, but what happens when we reach the end of the alphabet? We wrap back around to the start. `CRYPTO` becomes `FUBSWR` (note `Y -> B`). We can represent this with modular arithmetic if we replace numbers with their associated letters: `A = 0, B = 1, C = 2, D = 3, ..., Y = 24, Z = 25`. Then, we input each number in the message into a function with modulus 26, and convert the output back to letters.

### An Example:
Take the input:
`CRYPTO`

Convert the letters to numbers:
`2, 17, 24, 15, 19, 14`

Define a function for shifting the letters given an input, X:
`F(X) = (X + 3) mod 26`

Input each number to the function and record the output:
`5, 20, 1, 18, 22, 17`

Convert the letters back to numbers:
`FUCSWR`

Let's explore modular arithmetic in more detail.

## Modular Arithmetic is Associative
The order in which operations are performed does not affect the outcome.

### An Example: 
`(5 + 7) mod 4 `

We can do addition and then take the modulus. 
`(5 + 7) mod 4 = 12 mod 4`

`12 / 4 = 3 remainder 0`, therefore:

`12 mod 4 = 0 mod 4`

Alternatively, we can take the modulus of the operands first; both will produce the same answer.

```
5 mod 4 = 1 
7 mod 4 = 3 
(1 + 3) mod 4 = 4 mod 4 = 0 mod 4
```

Whilst the operations are slightly slower when operands are of similar sizes, this allows us to keep operands smaller so less memory is utilised. 

### Another Example: 

`(5**3) mod 7 = 125 mod 7`

`125 / 7 = 17 remainder 6`, therfore:

`125 mod 7 = 6 mod 7`

However, there's an alternative approach that keeps our operands smaller.

`(5**3) mod 7 = (5 x 5 x 5) mod 7 = (25 x 5) mod 7`

`125 mod 7` will be the same as `25 mod 7 * 5 mod 7`

`25 / 7 = 3 remainder 4`, therefore:

`25 mod 7 = 4 mod 7`

Let's substitute `4 mod 7 ` in for `25 mod 7`

`(4 x 5) mod 7 = 20 mod 7 = 6 mod 7`
So our answer is `6 mod 7`

## Division in Modular Arithmetic
In modular arithmetic, division is more complex. We don't have any decimals or fractions, so division occurs by multiplying by the 'modular multiplicative inverse' of a number.

### An Example: 

`10 / 8 mod 11 `

First, we can rewrite this as multiplying by the inverse of the denominator. This is the only way to do division when working under a modulus. 

`10 x (8**-1) mod 11 `

This is like in regular arithmetic where `10/8 = 10 x (8**-1)`
 
But how do we find `8**-1 mod 11`? This is the modular multiplicative inverse of `8` under modulus `11`. First, we should check that it exists. 

The modular multiplicative inverse only exists if the **greatest common divisor** of the number and the modulus is `1`. This means that they share no common factors. We can only divide if the modular multiplicative inverse of the divisor exists. 

Let's find the greatest common divisor of `4` (our divisor) and `11` (the modulus) by calculating their prime factors and seeing if there's any overlap.

`8 = 2 x 2 x 2` 

`11 = 11` (prime) 

They share no prime factors, so a modular multiplicative inverse exists. Let's find it! 

In the same way that `a x (a**-1) = 1`, `b x (b**-1) mod n = 1 mod n`. We are trying to find a number we can multiply our divisor by which will give `1 mod 11`, therfore, it must be `1` more than a multiple of the modulus.

So we are looking for a multiple of `8` which is one more than a multiple of `11` 

```
1 x 11 + 1 = 12 (not a multiple of 8)
2 x 11 + 1 = 23 (not a multiple of 8)
3 x 11 + 1 = 34 (not a multiple of 8)
4 x 11 + 1 = 45 (not a multiple of 8)
5 x 11 + 1 = 56 (a multiple of 8)
```
 
We can see that `56` is `1` more than `55` (`11 x 5`), and a multiple of `8`, therefore this is our multiplicative inverse. 

When we are working under modulus `11`, the multiplicative inverse of `8` is `5`.

Now, we can sub this back into our equation.

```
10 x (8**-1) mod 11
= 10 x 5 mod 11
= 50 mod 11
= 6 mod 11 `
```
 
Therefore, `10 / 8 mod 11 = 6 mod 11` 
