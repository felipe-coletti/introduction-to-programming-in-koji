# Exercise 2 - `match` with multiple cases

Koji has no `else if` and no `switch`. When several values lead to the same answer, or the answer depends on a range, use a **guard**: `x if (condition) => ...` matches only when the condition is true.

Write:

- A function `dayType(day: int): string` that returns `'weekend'` for `1` and `7`, `'weekday'` for `2` to `6`, and `'invalid'` otherwise.
- A function `grade(score: int): string` that returns `'A'` for 90 or more, `'B'` for 80 or more, `'C'` for 70 or more and `'F'` otherwise.

Expected output:

```
1: weekend
3: weekday
7: weekend
8: invalid
95: A
82: B
71: C
40: F
```

Then, try changing the order of the arms of `grade`. Why does the order matter?
