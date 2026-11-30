# Exercise 5 - Merge sort (divide and conquer)

Merge sort **divides** the list in two halves, sorts each half recursively (**conquers**), and **merges** the two sorted halves into one sorted list. A list with 0 or 1 items is already sorted.

Write:

- `merge(left: int[], right: int[]): int[]`, which merges two sorted lists.
- `mergeSort(items: int[]): int[]`, using slices (`items[..middle]` and `items[middle..]`).

Expected output:

```
[1, 2, 4, 6, 8, 9]
[1, 2, 3, 4, 5, 6, 7, 8]
[]
```
