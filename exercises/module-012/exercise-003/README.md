# Exercise 3 - `match` on defined types

A `match` on your own sum type takes each variant apart. Functions declared as `function Type.name(self)` are **methods**, called on a value.

Declare:

```koji
type Shape = {
    Circle(radius: decimal)
    Rectangle(width: decimal, height: decimal)
    Square(side: decimal)
}
```

Write the methods `Shape.name(self): string`, `Shape.area(self): decimal` and `Shape.perimeter(self): decimal` (use `3.14` for π), and print them for each shape of a list.

Expected output:

```
circle: area 12.56, perimeter 12.56
rectangle: area 12, perimeter 14
square: area 4, perimeter 8
```
