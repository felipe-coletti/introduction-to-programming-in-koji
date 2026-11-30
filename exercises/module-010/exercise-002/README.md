# Exercise 2 - Sliding window

The sliding window pattern keeps a part of the list (the window) and moves it one position at a time: instead of adding all the items of each window again, it adds the item that enters and subtracts the item that leaves.

Write `maxWindowSum(items: int[], size: int): int`, the largest sum of `size` consecutive items, traversing the list only once.

For `[2, 1, 5, 1, 3, 2]`, the windows of size 3 are `[2, 1, 5]`, `[1, 5, 1]`, `[5, 1, 3]` and `[1, 3, 2]`.

Expected output:

```
size 3: 9
size 2: 6
size 1: 5
```
