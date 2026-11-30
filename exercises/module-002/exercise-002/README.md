# Exercise 2 - Types: `string`, `int`, `decimal`, `boolean`

Write a program that:

- Declares `name` as a `string` with the value `'Ana'`.
- Declares `age` as an `int` with the value `30`.
- Declares `height` as a `decimal` with the value `1.68`.
- Declares `isStudent` as a `boolean` with the value `false`.
- Writes the type of each variable explicitly (`immut name: string = ...`).
- Prints each value using string interpolation (backticks and `${...}`).

Expected output:

```
Name: Ana
Age: 30
Height: 1.68
Student: false
```

Then, try:

- Declaring `immut age: int = 'thirty'`. Observe the compiler error.
- Removing the type annotations. The program still compiles: Koji infers the type from the value.
