# Exercise 1 - Files: reading and writing

`file.open(path, mode)` returns a `Result[File, FileError]`. A `File` is closed by itself when its variable goes out of scope. Inside a function that returns a `Result`, `?` keeps the code short.

Write:

- `writeNotes(path: string): Result[void, file.FileError]`, which writes `first line\n` (mode `file.Write`).
- `appendNote(path: string, text: string): Result[void, file.FileError]` (mode `file.Append`).
- `readNotes(path: string): Result[string, file.FileError]`.

Then write `notes.txt`, append `second line\n`, read it and print it; try to read `missing.txt` and handle `NotFound`; finally remove `notes.txt`.

Expected output:

```
first line
second line
missing.txt does not exist
```
