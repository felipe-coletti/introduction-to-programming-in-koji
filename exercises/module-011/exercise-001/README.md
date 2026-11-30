# Exercise 1 - `Result`: `Ok` and `Err`

Koji has no exceptions. A function that can fail returns a `Result[T, E]`: `Ok(value)` on success or `Err(error)` on failure, and the caller must look at it before using the value.

Write a program that:

- Calls `math.sqrt(16)` and `math.sqrt(-1)`, and uses `match` to print the root or `-1 has no real square root` (the error is the variant `Complex`).
- Declares `divide(a: int, b: int): Result[int, string]`, which returns `Err('division by zero')` when `b` is `0`.
- Prints `divide(10, 2)` and `divide(1, 0)` with `match`.

Expected output:

```
4
-1 has no real square root
10 / 2 = 5
cannot divide: division by zero
```

In a comment at the top of your file, answer in 2-3 sentences: why does matching on `Ok`/`Err` make it impossible to silently ignore an error?
