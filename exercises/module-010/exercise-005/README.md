# Exercise 5 - Greedy

A greedy algorithm makes, at each step, the choice that looks best right now, and never goes back. It is simple and fast, but it does not always find the best answer.

Write `makeChange(amount: int, coins: int[]): int[]`, which returns how many of each coin (from the largest to the smallest) to give, always taking the largest coin that fits.

Then:

- Print the change for `68` with the coins `[25, 10, 5, 1]`.
- Print the number of coins the greedy choice gives for `6` with the coins `[4, 3, 1]`, and compare it with the best answer (`3 + 3`).

Expected output:

```
25 x 2
10 x 1
5 x 1
1 x 3
total: 7 coins
[4, 3, 1] for 6: 3 coins (the best is 2: 3 + 3)
```
