# Exercise 6 - Comparing: counting swaps

Different algorithms do different amounts of work for the same list. One way to compare them is to count how many swaps each one makes.

Write two functions that sort the caller's list in place and return how many swaps they made:

- `bubbleSortSwaps(mut items: int[]): int`
- `selectionSortSwaps(mut items: int[]): int` (count a swap only when the smallest item is not already in place)

Compare them on an unordered list, a sorted list and a reversed list.

Expected output:

```
[5, 2, 9, 1, 5, 6]: bubble 6, selection 4
[1, 2, 3, 4, 5, 6]: bubble 0, selection 0
[6, 5, 4, 3, 2, 1]: bubble 15, selection 3
```

In a comment, answer: which one would you use when swapping is expensive? Why?
