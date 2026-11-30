# Exercise 3 - Exhaustive `match`

A `match` must handle every possible case. For a type with a fixed set of variants, the compiler checks that none is forgotten, so no wildcard is needed.

Declare a type for a traffic light:

```koji
type TrafficLight = {
    Red
    Yellow
    Green
}
```

Write:

- A function `action(light: TrafficLight): string` that returns `'stop'`, `'slow down'` or `'go'`.
- A function `next(light: TrafficLight): TrafficLight` that returns the next light: `Red` -> `Green` -> `Yellow` -> `Red`.

Neither function may use `_`.

Expected output:

```
Red: stop
Yellow: slow down
Green: go
Red -> Green -> Yellow -> Red
```

Then, try:

- Adding a variant `Blinking` to the type. Observe the errors: every `match` that does not handle it.
- Replacing an arm with `_`. Why is a wildcard less safe when a variant is added?
