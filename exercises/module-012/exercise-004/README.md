# Exercise 4 - Composing types

Types can be built from other types: a field can be of another shape type, of a sum type, an `Option` or a list. With `&`, a type gets the fields of another one and adds its own.

Declare:

```koji
type Address = {
    street: string
    city: string
}

type Contact = {
    email: string
    phone: Option[string]
}

type Person = {
    name: string
    address: Address
    contact: Contact
}

type Employee = Person & {
    role: string
}
```

Write a function `card(employee: Employee): string[]` that returns the lines of a business card, with the phone only when there is one. Print the card of two employees, one with a phone and one without.

Expected output:

```
Ana Souza - Developer
Rua das Flores, 10 - São Paulo
ana@example.com
+55 11 99999-0000

Bruno Lima - Designer
Av. Atlântica, 500 - Rio de Janeiro
bruno@example.com
```
