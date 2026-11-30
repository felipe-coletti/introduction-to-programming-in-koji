# Exercise 4 - Backtracking

Backtracking builds a solution step by step: at each step it **chooses** an option, **explores** what follows from it recursively, and then **undoes** the choice to try the next option.

Write `permute(items: string[], mut current: string[], mut used: boolean[], mut results: string[])`, which adds to `results` every arrangement of the items:

- When `current` has all the items, add `current.join('')` to `results`.
- Otherwise, for each item not used yet: mark it, push it, recurse, then pop it and unmark it.

Print every permutation of `['a', 'b', 'c']`.

Expected output:

```
abc
acb
bac
bca
cab
cba
6 permutations
```

Then, try (challenge): place 4 queens on a 4x4 board so that none attacks another (in the same row, column or diagonal). Print each board; there are 2 solutions. A solution is in `solution/queens.kj`.
