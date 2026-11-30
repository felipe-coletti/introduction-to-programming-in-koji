# Exercise 5 - Functions with multiple parameters

Write:

- `rectangleArea(width: decimal, height: decimal): decimal`.
- `fullName(first: string, last: string): string`, which joins them with a space.
- `clamp(value: int, low: int, high: int): int`, which returns `low` when the value is below it, `high` when it is above it, and the value otherwise.
- `formatPrice(amount: decimal, currency: string): string`, which returns, for example, `19.9 BRL`.

Expected output:

```
area: 7.5
name: Ada Lovelace
clamp(15, 0, 10) = 10
clamp(-3, 0, 10) = 0
clamp(5, 0, 10) = 5
price: 19.9 BRL
```
