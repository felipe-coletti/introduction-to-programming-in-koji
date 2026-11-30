# Exercise 4 - `match` on `Result`

The errors of the standard library are sum types too, so a `match` can handle each kind of error differently. `int(text)` fails with a `ParseError`:

```koji
type ParseError = {
    InvalidNumber(text: string)
    OutOfRange(text: string)
}
```

Write `describe(text: string): string`, which matches on `int(text)` and returns:

- `N is negative` for a negative number (use a guard);
- `N doubled is M` for any other number;
- `'TEXT' is not a number` or `'TEXT' is too large` for each kind of error.

Expected output:

```
42 doubled is 84
-5 is negative
'abc' is not a number
'99999999999999999999' is too large
```
