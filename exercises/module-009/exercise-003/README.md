# Exercise 3 - Insertion sort

Insertion sort keeps the start of the list sorted. Each new item is taken out and the larger items before it are shifted one position to the right, until the place of the item is found.

Write `insertionSort(items: int[]): int[]`, which returns a sorted copy, and print each step: the list after each item is inserted.

Expected output:

```
[2, 5, 9, 1, 5, 6]
[2, 5, 9, 1, 5, 6]
[1, 2, 5, 9, 5, 6]
[1, 2, 5, 5, 9, 6]
[1, 2, 5, 5, 6, 9]
sorted: [1, 2, 5, 5, 6, 9]
```
