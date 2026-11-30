# Exercise 1 - Lists: creation and access

A list holds items of the same type. Items are accessed by index, starting at `0`; a slice `list[start..end]` copies a part of it.

For `immut colors = ['red', 'green', 'blue', 'yellow']`, print:

- the first item;
- the last item (using the length);
- the number of items;
- the items at positions 1 and 2, as a slice;
- whether `'blue'` is in the list;
- the position of `'blue'` and of `'pink'`.

Expected output:

```
red
yellow
4
['green', 'blue']
true
Some(2)
None
```

Then, try accessing `colors[10]`. What happens?
