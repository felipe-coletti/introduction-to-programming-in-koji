# Exercise 2 - Parameters and return

Parameters always have a type, and the return type comes after `)`. `return` gives the result back to the caller.

Write:

- `square(n: int): int`, which returns `n * n`.
- `toFahrenheit(celsius: decimal): decimal`, which returns `celsius * 9 / 5 + 32`.
- `isEven(n: int): boolean`.

Expected output:

```
square(4) = 16
100 C = 212 F
36.6 C = 97.88 F
isEven(7) = false
isEven(10) = true
```

Then, try calling `square('4')`. Observe the compiler error.
