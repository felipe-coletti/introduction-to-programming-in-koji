# Exercise 1 - `type` with fields

A shape type groups named fields. A literal of the type lists every field, and the fields are read with `.`. Like every value, it is copied when assigned.

Declare:

```koji
type Book = {
    title: string
    author: string
    year: int
}
```

Write a program that:

- Creates `Dom Casmurro`, by `Machado de Assis`, from `1899`.
- Prints the title, then a sentence with all the fields.
- Copies it to a `mut` variable, changes the year of the copy and prints both years.
- Prints the book itself.

Expected output:

```
Dom Casmurro
Dom Casmurro by Machado de Assis (1899)
1899 1900
{ title: 'Dom Casmurro', author: 'Machado de Assis', year: 1899 }
```

Then, try creating a book without the `year` field. Observe the compiler error.
