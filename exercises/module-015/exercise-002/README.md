# Exercise 2 - Implementation

Implement the gradebook designed in the previous exercise.

- In `gradebook.kj`, write the functions planned in the design, and the `display` methods of `Status`, `ReportLine` and `GradebookError`.
- In `main.kj`, read the path from `system.args()` (default `students.json`), load the gradebook, and print the report. On an error, print it with `printError` and end with `system.exit(1)`.
- Use `?` to propagate errors; the program must not panic on bad input.

Run it from the folder of this exercise, where `students.json` is:

```sh
kojic run main.kj
```

Expected output:

```
Gradebook (passing average: 6)
Ana: 9.2 (approved)
Carla: 6.8 (approved)
Bruno: 5.3 (failed)
Davi: no grades
approved: 2 of 4
```

Then, try:

- `kojic run main.kj missing.json`
- A file with invalid JSON, and a file where a grade is `"ten"`.

Each one should print a clear message and end with exit code `1`.
