# Exercise 2 - Lists: mutation and copying

`push`, `insert`, `pop`, `removeAt` and `sort` change a list, so the variable must be `mut`. Assigning a list gives a copy: changing one never changes the other.

Write a program that:

- Starts with `mut queue = ['Ana', 'Bia']`.
- Adds `'Caio'` at the end and `'Duda'` at the start, and prints the queue.
- Removes and prints the last person, then the first one, and prints the queue.
- Copies the queue to `immut backup`, changes `queue[0]` to `'Eva'` and prints both.
- Sorts `mut numbers = [5, 3, 8, 1]` and prints it.

Expected output:

```
['Duda', 'Ana', 'Bia', 'Caio']
Some('Caio')
Some('Duda')
['Ana', 'Bia']
['Eva', 'Bia'] ['Ana', 'Bia']
[1, 3, 5, 8]
```
