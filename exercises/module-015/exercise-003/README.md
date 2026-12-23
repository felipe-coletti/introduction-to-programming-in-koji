# Exercise 3 - Tests and refinement

A program is finished when you trust it. Add tests to `gradebook.kj` and use them to refine the code.

Write `test` blocks that check at least:

- the average of a list of grades, and that an empty list has no average;
- the status at the limit: an average equal to the passing average is approved;
- the rounding to one decimal place;
- parsing a valid gradebook;
- that invalid JSON, a grade that is not a number, a missing field and a missing file are errors with the right variant, and never panics;
- that the report is sorted, with the students without grades last.

Run them from the folder of this exercise:

```sh
kojic test gradebook.kj
```

Expected output (the time varies):

```
ok    gradebook.kj: average of grades
ok    gradebook.kj: no grades, no average
...
```

Every test must pass; the last line counts them (`10 passed, 0 failed` for the tests of the solution).

Then refine: is any message unclear? Is any function too long? Change the code and run the tests again; they tell you whether something broke.

Ideas to go further:

- Show the grades of each student in the report.
- Accept a second argument with a different passing average.
- Write the report to a file, as JSON, with `json.stringify`.
