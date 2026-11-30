# Exercise 2 - Exact decimals: `0.1 + 0.2`

In most languages, `0.1 + 0.2` is not `0.3`, because their numbers are binary floating point. In Koji, a literal like `0.1` is a `decimal`: exactly one tenth. Binary floating point exists too, as `float`, but it must be asked for.

Write a program that prints:

- `0.1 + 0.2` with decimals, and whether it equals `0.3`.
- The same sum and comparison with floats (`float(0.1)`).
- The float sum converted back to a decimal, to see its real value.
- The price of three items of `19.99`.
- `decimal(1) / 3`.

Expected output:

```
0.3
true
false
0.30000000000000004
59.97
0.3333333333333333333333333333333333
```

In a comment at the top of your file, answer: which type would you use for money, and why?
