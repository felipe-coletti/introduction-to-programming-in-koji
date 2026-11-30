# Exercise 3 - Fast/slow pointers

Koji has no references, so a linked list is kept as a list of indices (an "arena"): `next[i]` is the position of the node after node `i`, and `-1` marks the end.

The fast/slow pointers pattern moves one pointer one step at a time and another two steps at a time:

- If the list has a cycle, the fast pointer eventually meets the slow one.
- If it has no cycle, when the fast pointer reaches the end, the slow one is in the middle.

Write:

- `hasCycle(next: int[], start: int): boolean`
- `middle(next: int[], start: int): int`

Expected output:

```
[1, 2, 3, -1] has a cycle: false
[1, 2, 3, 1] has a cycle: true
middle of [1, 2, 3, 4, -1]: 2
```
