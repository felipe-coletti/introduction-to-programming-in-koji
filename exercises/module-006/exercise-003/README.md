# Exercise 3 - Scope

A variable belongs to the block where it is declared, and is visible in the blocks inside it. A function sees the `immut` variables at the top level of the file, but not the `mut` ones: what a function changes comes in as a parameter, and goes back as its return.

Write a program that:

- Declares a function `visit(page: string, visits: int): int` that creates a local variable `message` with `` `visiting ${page}` ``, prints it and returns `visits + 1`.
- Declares a top-level `mut visits = 0`, and gives it the result of `visit('home', visits)`, then of `visit('about', visits)`.
- Prints the total.

Expected output:

```
visiting home
visiting about
total visits: 2
```

Then, try printing `message` outside the function, and changing the top-level `visits` inside it (`visits += 1`, without the parameter). Observe the compiler errors.
