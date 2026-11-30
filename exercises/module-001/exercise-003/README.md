# Exercise 3 - Output with print

`print` accepts any number of values, of any type, and shows them on one line separated by spaces.

Write a program that:

- Prints, with a single call to `print`, the text `'Koji'`, the integer `2026`, the decimal `0.5` and the boolean `true`.
- Prints, with a single call to `print`, the text `'Total:'`, the integer `3` and the text `'items'`.

Expected output:

```
Koji 2026 0.5 true
Total: 3 items
```

Then, try:

- Calling `print()` with no arguments. What does it show?
- Replacing `print` with `printError`. The text looks the same in the terminal, but it goes to the standard error output: run `kojic run main.kj > out.txt` and see what ends up in `out.txt`.
