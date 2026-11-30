# Exercise 3 - Dictionaries: key and value

A dictionary is a `Map[K, V]`: it maps keys to values. `map[key]` gives a value (a missing key panics), and `map.get(key)` gives an `Option`.

Create a map of countries to their capitals with Brazil, Japan and France, and print:

- the capital of Japan;
- the result of `get` for Peru;
- whether France is in the map;
- the number of entries;
- every entry, in the order they were added.

Expected output:

```
Tokyo
None
true
3
Brazil: Brasília
Japan: Tokyo
France: Paris
```
