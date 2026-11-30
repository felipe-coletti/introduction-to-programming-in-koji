# Exercise 4 - Regular expressions

`regex.compile(pattern)` is the only step that can fail; the methods of a compiled `Regex` (`test`, `find`, `findAll`, `replaceAll`, `split`) cannot.

Write a program that:

- Validates the e-mails `ana@example.com` and `not-an-email` with `^[a-z0-9._]+@[a-z0-9-]+[.][a-z]+$`.
- Finds every number in `Order 66 shipped 3 boxes on day 12`.
- Converts `2026-11-30` to `30/11/2026` with groups and `replaceAll`.
- Splits `a, b,c  d` at commas and spaces.

Expected output:

```
ana@example.com: true
not-an-email: false
66
3
12
30/11/2026
['a', 'b', 'c', 'd']
```
