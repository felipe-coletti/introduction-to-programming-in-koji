# Exercise 4 - Shared values

A `Shared[T]` is a value that every copy sees: the one way tasks share a variable. `update(change)` gives it the value `change` returns for the current one, and no other task changes it in between, so there are no data races.

Write a program that:

- Counts visits with `task.shared(0)`: 100 tasks each add `1` with `update`.
- Keeps a bank balance with `task.shared(100.0)`: 10 tasks deposit `10.5` each.

Expected output:

```
visits: 100
balance: 205
```

In a comment, explain why a plain `mut visits = 0` could not be used: what would the compiler say if a task tried `visits += 1`?
