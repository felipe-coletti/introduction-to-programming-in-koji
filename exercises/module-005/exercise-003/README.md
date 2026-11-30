# Exercise 3 - `while` with a condition

`while (condition)` repeats a block while the condition is true. It is used when the number of repetitions is not known in advance.

The Collatz sequence starts from a number `n`. While `n` is not `1`: if `n` is even, it becomes `n / 2`; otherwise, it becomes `3 * n + 1`.

Write a program that prints the sequence starting from `6`, and the number of steps until it reaches `1`.

Expected output:

```
6
3
10
5
16
8
4
2
1
steps: 8
```
