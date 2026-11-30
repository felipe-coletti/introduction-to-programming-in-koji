# Exercise 4 - Accumulators

An accumulator is a `mut` variable declared before a loop and updated in each iteration: a sum, a count, the largest value so far, a text being built.

For the list `[4, 8, 15, 16, 23, 42]`, write a program that computes with a single loop:

- the sum of the numbers;
- how many are even;
- the largest one;
- a text with the numbers separated by `-`.

Then print the average (use `decimal` so it is not truncated).

Expected output:

```
sum: 108
evens: 4
largest: 42
joined: 4-8-15-16-23-42
average: 18
```
