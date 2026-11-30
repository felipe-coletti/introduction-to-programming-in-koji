# Exercise 2 - Recursive bubble sort

One pass of bubble sort puts the largest item of the first `n` at position `n - 1`. What is left is the same problem, with `n - 1` items.

Write `bubbleSortRecursive(mut items: int[], n: int)`, which sorts the first `n` items of the caller's list in place: one pass with a loop, then a recursive call. The base case is `n <= 1`.

Expected output:

```
[1, 2, 5, 5, 6, 9]
```
