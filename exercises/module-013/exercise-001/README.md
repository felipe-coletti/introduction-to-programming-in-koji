# Exercise 1 - Tasks: creation and waiting

The `task` module runs functions at the same time. A task always belongs to a **group**: `task.group((tasks) => { ... })` waits for every task started in it before it ends. `tasks.spawn(work)` starts a task, and `wait()` gives what it returned.

Write a program with two tasks:

- `slow` sleeps for `0.2` seconds (`time.sleep`), prints `slow task done` and returns `'slow'`.
- `fast` sleeps for `0.1` seconds, prints `fast task done` and returns `'fast'`.

The group returns the results of both, in the order `[slow, fast]`.

Expected output:

```
fast task done
slow task done
['slow', 'fast']
```

In a comment, explain why the whole program takes about 0.2 seconds, not 0.3.
