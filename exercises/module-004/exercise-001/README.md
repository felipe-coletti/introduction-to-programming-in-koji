# Exercise 1 - `match` with values

`match` compares a value against patterns, in order, and runs the first arm that matches. A pattern can be a literal value, such as `1` or `'start'`. Since an `int` or a `string` has infinitely many values, the last arm must be the wildcard `_`.

Write:

- A function `dayName(day: int): string` that returns `'Sunday'` for `1`, `'Monday'` for `2`, and so on until `'Saturday'` for `7`, and `'invalid day'` for anything else.
- A function `command(text: string): string` that returns `'starting...'` for `'start'`, `'stopping...'` for `'stop'` and `'unknown command'` otherwise.

Print the results of `dayName(1)`, `dayName(4)`, `dayName(9)`, `command('start')` and `command('jump')`.

Expected output:

```
Sunday
Wednesday
invalid day
starting...
unknown command
```
