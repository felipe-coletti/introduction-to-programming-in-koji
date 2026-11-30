# Exercise 4 - Recursion vs. iteration

Every recursive function can be written with a loop, and the other way around. Recursion often mirrors the definition; a loop often uses less memory and, as in Fibonacci, can avoid repeated work.

Write:

- `sumToRecursive(n: int): int` and `sumToIterative(n: int): int`, which add the numbers from `1` to `n`.
- `fibonacciRecursive(n: int): int` and `fibonacciIterative(n: int): int`.

Expected output:

```
recursive sum 1..100: 5050
iterative sum 1..100: 5050
recursive fibonacci(25): 75025
iterative fibonacci(50): 12586269025
```

In a comment, explain why `fibonacciIterative(50)` is instant while `fibonacciRecursive(50)` would take hours.
