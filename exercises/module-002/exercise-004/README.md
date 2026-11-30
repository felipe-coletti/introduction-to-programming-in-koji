# Exercise 4 - Constants and reassignment

Koji has no `const`: a value that never changes is declared with `immut`. A value that changes is declared with `mut` and can be reassigned with `=` or with compound operators such as `+=`.

Write a program for a shopping cart:

- Declares an `immut` `taxRate` with the value `0.1`.
- Declares a `mut` `total` with the value `0.0`.
- Adds `20.0` and then `30.0` to `total` with `+=`, and prints it.
- Reassigns `total` to the total plus the tax, and prints it.

Expected output:

```
50
55
```

Then, try:

- Reassigning `taxRate = 0.2`. Observe the compiler error.
- Declaring `const taxRate = 0.1`. Observe the error, and what it suggests.
