# Exercise 2 - Groups of tasks

A group can start many tasks, for example one per item of a list. `task.all(works)` is a shortcut: it runs each function in a task of its own and returns their results in order.

Write a program that:

- Starts, inside a group and with a loop, one task per number from 1 to 5 that returns its square, keeps the tasks in a list, and waits for each one.
- Splits the sum of the numbers from 1 to 1000 into 4 parts with `task.all`, prints the parts and their total.

Expected output:

```
[1, 4, 9, 16, 25]
[31375, 93875, 156375, 218875]
500500
```
