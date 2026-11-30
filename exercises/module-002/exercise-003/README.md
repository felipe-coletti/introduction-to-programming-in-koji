# Exercise 3 - Type conversion

Values of different types never mix by themselves: conversions are explicit, with `int(x)`, `decimal(x)`, `float(x)` and `string(x)`.

Converting a `string` to a number can fail, so `int(text)` returns a `Result`: `Ok(number)` or `Err(error)`. Use `match` to handle both cases.

Write a program that:

- Converts `'42'` to an `int` and prints it plus `1`.
- Tries to convert `'forty-two'` to an `int` and prints the error.
- Converts `7` to a `string` and joins it with `'7'`.
- Converts the decimal `3.9` to an `int` (it truncates).
- Divides `decimal(7)` by `2`, and then `7` by `2`. Compare the results.

Expected output:

```
43
'forty-two' is not a valid number
77
3
3.5
3
```
