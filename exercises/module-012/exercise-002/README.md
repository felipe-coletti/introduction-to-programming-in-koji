# Exercise 2 - `type` as enum (variants)

A type can also be a list of variants: a value is exactly one of them. A variant can have no fields, like an enum, or carry fields of its own.

Declare:

```koji
type Size = {
    Small
    Medium
    Large
}

type Payment = {
    Cash
    Card(lastDigits: string)
    Pix(key: string)
}
```

Write a program that:

- Creates a `Size` and prints it.
- Creates a list with one payment of each kind and prints it.
- Goes through the list and, using `is`, prints the last digits of the card payments.

Expected output:

```
Medium
[Cash, Card('4242'), Pix('ana@example.com')]
card ending in 4242
```
