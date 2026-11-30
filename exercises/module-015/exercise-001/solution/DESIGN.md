# Gradebook - Design

## Modules

- `gradebook.kj`: the types and the logic (parsing, averages, report). It does not print anything, so it can be tested.
- `main.kj`: reads the arguments, calls `gradebook.kj`, prints the report and the errors.

## Decisions

- **Grades are `decimal`.** They are read from text and averaged: decimals are exact in base 10, as a person expects (`0.1 + 0.2 == 0.3`).
- **The average is an `Option[decimal]`.** A student without grades has no average. `None` says so in the type, instead of a fake `0` that would make the student fail.
- **`Status` is a sum type**, not a string or a boolean: there are three cases, and a `match` on it must handle all of them.
- **One error type, `GradebookError`**, with one variant for each source of errors. `File` and `Json` hold exactly one `FileError` and one `JsonError`, so `?` wraps them automatically. Every problem of the content is an `InvalidFormat` with a message for the user.
- **No panics on bad input.** Missing fields and wrong types are expected failures, so they are `Result` values; `main.kj` prints them with `printError` and exits with code `1`.
- **The report is computed, then shown.** `report` returns data (`ReportLine[]`), and the text is given by the `display` methods, so the logic is tested without comparing printed text.
