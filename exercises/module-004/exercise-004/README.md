# Exercise 4 - `match` with patterns

Patterns can take values apart and be nested: `Some(Circle(radius))` matches an `Option` holding a `Circle`, and gives its radius a name. A pattern can also have a guard.

Declare:

```koji
type Shape = {
    Circle(radius: decimal)
    Rectangle(width: decimal, height: decimal)
}
```

Write a function `describe(shape: Option[Shape]): string` that returns:

- `circle with radius R` for a circle;
- `square with side S` for a rectangle whose width equals its height;
- `rectangle WxH` for any other rectangle;
- `no shape` for `None`.

Expected output:

```
circle with radius 2
square with side 3
rectangle 2x5
no shape
```
