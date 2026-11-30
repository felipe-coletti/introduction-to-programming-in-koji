# Exercise 1 - Factorial

A recursive function calls itself. It needs a **base case**, which answers without calling itself, and a **recursive case**, which gets closer to the base case.

The factorial of `n` is `n * (n - 1) * ... * 1`, and the factorial of `0` is `1`.

Write `factorial(n: int): int` recursively and print the factorials of `0` to `5`, then of `20`.

Expected output:

```
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
20! = 2432902008176640000
```

Then, try `factorial(21)`. Why does the program stop?
