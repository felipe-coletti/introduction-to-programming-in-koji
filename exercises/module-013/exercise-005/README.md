# Exercise 5 - Communication between tasks

Channels can be chained into a **pipeline**, where each task does one stage of the work and passes its results to the next one.

Write a pipeline with two channels:

- A producer sends the numbers from 1 to 10 to `numbers` and closes it.
- A worker receives each number, sends its square to `squares`, and closes `squares` when `numbers` is closed.
- The group itself receives the squares and adds them up.

Expected output:

```
sum of squares from 1 to 10: 385
```

Then, try adding a second worker. Who should close `squares` now?
