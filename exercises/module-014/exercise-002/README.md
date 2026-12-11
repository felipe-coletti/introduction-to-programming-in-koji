# Exercise 2 - JSON: parse and serialization

`json.parse(text)` gives a `Result[Json, JsonError]`. `Json` is a sum type (`Null`, `Boolean`, `Int`, `Decimal`, `String`, `Array`, `Object`), so every kind of value is handled explicitly. `json.get`, `json.asString` and `json.asInt` return `Option`s, which combine well with `?`.

Write a program that:

- Parses `{"name": "Ana", "age": 30, "languages": ["Koji", "Python"]}`.
- With a function `summary(data: json.Json): Option[string]`, prints `Ana is 30 years old`.
- Prints each language.
- Builds an object with `name: "Bia"`, `active: true` and `score: 9.5`, and prints it with `json.stringify`.
- Tries to parse `{oops` and prints that it is invalid.

Expected output:

```
Ana is 30 years old
knows Koji
knows Python
{"name":"Bia","active":true,"score":9.5}
invalid JSON: invalid JSON at line 1, column 2: expected a string
```
