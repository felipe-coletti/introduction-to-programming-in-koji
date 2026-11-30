# Exercise 2 - `Option`: `Some` and `None`

Koji has no `null`. A value that may be missing is an `Option[T]`: `Some(value)` or `None`. Many built-in functions return one: `list.indexOf`, `list.pop`, `map.get`, and `input`, which gives `None` when there is nothing more to read.

Write a program that:

- Prints the position of `'Bia'` in `['Ana', 'Bia', 'Caio']` with `match`, and a message when `'Duda'` is not found.
- Uses `is` to check whether `'Caio'` is in the list, and reads `.value` inside the `if`.
- Reads a name with `input('What is your name? ')` and prints `Hello, NAME!`, or `No name given` when there is no input.

Example run:

```
Bia is at position 1
Duda was not found
Caio is at position 2
What is your name? Koji
Hello, Koji!
```
