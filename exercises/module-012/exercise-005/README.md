# Exercise 5 - Domain modeling

Good types make invalid states impossible to write. Model an online order:

- A `Product` has a name and a price.
- An `OrderItem` has a product and a quantity.
- An `OrderStatus` is `Pending`, `Paid`, `Shipped(trackingCode: string)` or `Cancelled(reason: string)`: a tracking code only exists for a shipped order.
- An `Order` has an id, its items and its status.

Write the methods:

- `Order.total(self): decimal`.
- `Order.pay(mut self): Result[void, string]`: only a pending order can be paid.
- `Order.ship(mut self, trackingCode: string): Result[void, string]`: only a paid order can be shipped.
- `OrderStatus.display(self): string`, so that `print` shows the status in words.

Create an order with 2 notebooks of `25.5` and 4 pens of `3.25`, print its total, try to ship it before paying, then pay it and ship it.

Expected output:

```
order 1: 2 items, total 64
cannot ship: order 1 has not been paid
order 1 paid
order 1 shipped
status: shipped (BR123)
```
