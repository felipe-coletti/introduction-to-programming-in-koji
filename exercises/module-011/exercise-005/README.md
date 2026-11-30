# Exercise 5 - Error propagation

A function returns one error type. To propagate errors of different kinds, declare a sum type with one variant per kind. `?` wraps an error automatically when exactly one variant of the function's error type holds it.

Declare:

```koji
type AgeError = {
    NotANumber(error: ParseError)
    Negative(age: int)
    TooOld(age: int)
}
```

Write:

- `parseAge(text: string): Result[int, AgeError]`: `int(text)?` (a `ParseError` becomes `NotANumber`), then the checks for negative ages and ages above 150.
- `canVote(text: string): Result[boolean, AgeError]`: `parseAge(text)?`, then whether the age is 16 or more.

For each text in `['30', '12', 'abc', '-1', '200']`, print the answer of `canVote` or why it failed.

Expected output:

```
30: can vote
12: cannot vote yet
abc: invalid: 'abc' is not a valid number
-1: invalid: -1 is negative
200: invalid: 200 is too old
```
