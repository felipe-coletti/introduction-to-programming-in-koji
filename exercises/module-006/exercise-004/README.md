# Exercise 4 - Value semantics: copying lists

In Koji, assigning a list or passing it to a function gives an independent **copy**. A function can only change a variable of the caller when the parameter is declared `mut`, and the call repeats `mut`.

Write:

- `withItem(items: string[], item: string): string[]`, which returns a new list with the item at the end, without changing the argument.
- `addItem(mut items: string[], item: string)`, which adds the item to the caller's list.

Then:

- Call `withItem` on `immut original = ['milk', 'eggs']` and print both lists.
- Call `addItem` on `mut cart = ['apples']` and print it.
- Copy a list into another variable, change the copy and print both.

Expected output:

```
['milk', 'eggs']
['milk', 'eggs', 'bread']
['apples', 'pears']
[1, 2, 3] [99, 2, 3]
```

In a comment, answer: what would happen in a language where lists are shared by reference?
