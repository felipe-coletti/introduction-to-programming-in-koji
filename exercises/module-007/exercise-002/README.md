# Exercise 2 - Fibonacci

The Fibonacci sequence starts with `0` and `1`, and each next number is the sum of the two before it.

Write `fibonacci(n: int): int` recursively, following the definition directly:

- `fibonacci(0) = 0`
- `fibonacci(1) = 1`
- `fibonacci(n) = fibonacci(n - 1) + fibonacci(n - 2)`

Print the first 10 numbers on one line.

Expected output:

```
0 1 1 2 3 5 8 13 21 34
```

Then, try `fibonacci(30)` and `fibonacci(45)`. The first is instant, the second takes several seconds. Why? (Draw the calls of `fibonacci(6)` as a tree, and count how many times `fibonacci(2)` is called.)
