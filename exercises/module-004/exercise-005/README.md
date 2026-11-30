# Exercise 5 - Nested decision

Decisions can be nested: an `if` inside an arm of a `match`, or a `match` inside an `if`. Both `if` and `match` are expressions, so they give a value.

A cinema has these prices:

- Children (under 12): `10.0`.
- Seniors (65 or older): `12.5`.
- Everyone else: `20.0`, or `10.0` for students.

Write a function `ticketPrice(age: int, isStudent: boolean): decimal` with a `match` on the age, and an `if` on `isStudent` inside the last arm.

Expected output:

```
age 8: 10
age 30: 20
age 30, student: 10
age 70: 12.5
```
