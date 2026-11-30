# Exercise 4 - Dictionaries: insertion and removal

`map[key] = value` adds or replaces an entry, and `map.remove(key)` removes it, returning `Some(value)` or `None`.

Write a program that counts how many times each word appears in `'the cat and the dog and the bird'`:

- Split the text with `split(' ')`.
- Start from an empty map, `mut counts: Map[string, int] = [:]`.
- Print each word and its count.
- Remove `'cat'` and `'fish'`, printing the result of each removal.
- Print the remaining keys.

Expected output:

```
the: 3
cat: 1
and: 2
dog: 1
bird: 1
Some(1)
None
['the', 'and', 'dog', 'bird']
```
