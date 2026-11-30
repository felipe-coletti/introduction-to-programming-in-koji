# Exercise 3 - The `?` operator

`?` is a short way to propagate a failure: on a `Result`, `value?` gives the `Ok` value or returns the `Err` from the function; on an `Option`, it gives the `Some` value or returns `None`. The function must declare a return type of the same kind.

Write:

- `sumTexts(a: string, b: string): Result[int, ParseError]`, which converts both texts with `int(...)?` and returns their sum.
- `firstEven(numbers: int[]): Option[int]`, with `find`.
- `halfOfFirstEven(numbers: int[]): Option[int]`, which uses `firstEven(numbers)?`.

Expected output:

```
Ok(42)
Err(InvalidNumber('x'))
Some(4)
None
```
