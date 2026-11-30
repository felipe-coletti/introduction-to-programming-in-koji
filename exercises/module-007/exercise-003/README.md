# Exercise 3 - Recursion over lists

A list is either empty, or a first item followed by the rest of the list. The slice `items[1..]` is the rest, so many functions on lists can be written recursively.

Write, recursively and without loops:

- `sum(items: int[]): int`
- `count(items: int[]): int`
- `largest(items: int[]): int` (the list has at least one item)
- `reverse(items: int[]): int[]`

Use the list `[3, 1, 4, 1, 5]`.

Expected output:

```
sum: 14
count: 5
largest: 5
reverse: [5, 1, 4, 1, 3]
```
