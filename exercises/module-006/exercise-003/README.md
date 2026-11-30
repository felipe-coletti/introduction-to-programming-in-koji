# Exercise 3 - Scope

A variable belongs to the block where it is declared, and is visible in the blocks inside it. Functions can read and change the variables at the top level of the file.

Write a program that:

- Declares a top-level `mut visits = 0`.
- Declares a function `visit(page: string)` that creates a local variable `message` with `` `visiting ${page}` ``, prints it and adds `1` to `visits`.
- Calls `visit('home')` and `visit('about')`, then prints the total.

Expected output:

```
visiting home
visiting about
total visits: 2
```

Then, try printing `message` outside the function. Observe the compiler error.
