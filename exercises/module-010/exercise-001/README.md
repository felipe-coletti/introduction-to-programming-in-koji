# Exercise 1 - Two pointers

The two pointers pattern uses two positions that move toward each other (or in the same direction), so that a list is traversed only once instead of comparing every pair.

Write:

- `pairWithSum(items: int[], target: int): Option[int[]]`: in a **sorted** list, find two numbers whose sum is `target`. Start with one pointer at each end: if the sum is too small, move the left one; if it is too large, move the right one.
- `isPalindrome(text: string): boolean`: compare the characters from both ends toward the middle.

Expected output:

```
Some([4, 6])
None
racecar: true
koji: false
```
