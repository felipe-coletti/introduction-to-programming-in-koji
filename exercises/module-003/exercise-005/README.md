# Exercise 5 - Precedence and parentheses

Operators have a precedence: `**` and `//` come before `*`, `/` and `%`,
which come before `+` and `-`. Arithmetic comes before comparisons,
and comparisons come before `and` and `or`. Operators of the same precedence
are applied from left to right, except `**` and `//`, which are applied
from right to left. Parentheses change the order.

Write a program that prints:

- `2 + 3 * 4` and `(2 + 3) * 4`.
- `10 - 4 - 3` and `10 - (4 - 3)`.
- `100 / 10 / 2`.
- The average of `8`, `9` and `10`, first written **wrong** (`8 + 9 + 10 / 3`), then right.
- `1 + 2 > 2 and 3 < 4`.

Expected output:

```
14
20
3
9
5
wrong average: 20
right average: 9
true
```
