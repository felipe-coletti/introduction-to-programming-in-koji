# Exercise 1 - Specification and design

The final project is a **gradebook**: a program that reads the grades of a class from a JSON file and prints a report with the average and the status of each student.

This exercise is about deciding **what** to build and **how** to organize it, before writing the code. Read the specification below, then write the design: the types and the signatures of the functions.

## Specification

**Input.** A JSON file (`students.json` by default, or the path given as the first argument):

```json
{
    "passingAverage": 6.0,
    "students": [
        { "name": "Ana", "grades": [9.5, 8.0, 10.0] },
        { "name": "Bruno", "grades": [5.0, 6.5, 4.5] },
        { "name": "Carla", "grades": [7.0, 7.5, 6.0] },
        { "name": "Davi", "grades": [] }
    ]
}
```

**Rules.**

- The average of a student is the sum of their grades divided by the number of grades.
- A student with an average greater than or equal to `passingAverage` is **approved**; below it, **failed**. A student without grades has **no grades**.
- The report is sorted by average, from the highest to the lowest; students without grades come last.
- Averages are shown rounded to one decimal place.

**Output.**

```
Gradebook (passing average: 6)
Ana: 9.2 (approved)
Carla: 6.8 (approved)
Bruno: 5.3 (failed)
Davi: no grades
approved: 2 of 4
```

**Errors.** The program never panics on bad input. It prints a message to the standard error output and ends with exit code `1` when:

- the file cannot be read;
- the file is not valid JSON;
- a field is missing or has the wrong type (for example, a grade that is a string).

## Your task

Create `gradebook.kj` with:

- the types `Student`, `Gradebook`, `Status`, `ReportLine` and `GradebookError` (one variant per kind of error, so that `?` can wrap file and JSON errors);
- a comment with the signature and the purpose of each function you plan to write.

Write down in `DESIGN.md` the decisions you made and why.
