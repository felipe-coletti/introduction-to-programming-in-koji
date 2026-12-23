# Introduction to Programming in Koji

<p align="center">
    <img src="assets/ko-course-cover.png" alt="Introduction to Programming in Koji" width="320">
</p>

Exercises to learn programming with [Koji](https://github.com/koji-language/koji), from the first program to a final project.

Each exercise has a `README.md` with the statement and the expected output, an empty file for your answer (`main.kj`, and `gradebook.kj` in the final project), and a `solution` folder.

Every solution of the course is checked with the last release of Koji, each day and for each change: it must build and give the output its exercise expects. To check them yourself, with `kojic` on the `PATH`:

```sh
kojic run tools/check.kj
```

## Getting started

1. Create your own repository from this one: **Use this template** at the top of this page, then **Create a new repository**. It has the exercises without the history of the course, and you need no fork.
2. Install [Koji](https://github.com/koji-language/koji/releases), so that `kojic` is on the `PATH`, and clone your repository.
3. Write the answer of each exercise in the file next to its `README.md`, and check your answers from the root of the repository:

    ```sh
    kojic run tools/check.kj answers
    ```

    An exercise whose files are still empty is to do; one that builds and gives the expected output passes. Each push to your repository checks them too, in its Actions.

Try each exercise before you look at its solution: the solution is there to compare with, once you have your own.

## Module 1 - First Program

- Exercise 1 - [Hello, world!](exercises/module-001/exercise-001)
- Exercise 2 - [Comments](exercises/module-001/exercise-002)
- Exercise 3 - [Output with print](exercises/module-001/exercise-003)
- Exercise 4 - [Multiple lines of output](exercises/module-001/exercise-004)

## Module 2 - Variables and Types

- Exercise 1 - [mut and immut](exercises/module-002/exercise-001)
- Exercise 2 - [Types: `string`, `int`, `decimal`, `boolean`](exercises/module-002/exercise-002)
- Exercise 3 - [Type conversion](exercises/module-002/exercise-003)
- Exercise 4 - [Constants and reassignment](exercises/module-002/exercise-004)

## Module 3 - Expressions and Operators

- Exercise 1 - [Arithmetic with `int`](exercises/module-003/exercise-001)
- Exercise 2 - [Exact decimals: `0.1 + 0.2`](exercises/module-003/exercise-002)
- Exercise 3 - [Comparison operators](exercises/module-003/exercise-003)
- Exercise 4 - [Logical operators (`and`, `or`, `not`)](exercises/module-003/exercise-004)
- Exercise 5 - [Precedence and parentheses](exercises/module-003/exercise-005)

## Module 4 - Decision

- Exercise 1 - [`match` with values](exercises/module-004/exercise-001)
- Exercise 2 - [`match` with multiple cases](exercises/module-004/exercise-002)
- Exercise 3 - [Exhaustive `match`](exercises/module-004/exercise-003)
- Exercise 4 - [`match` with patterns](exercises/module-004/exercise-004)
- Exercise 5 - [Nested decision](exercises/module-004/exercise-005)

## Module 5 - Loops

- Exercise 1 - [`for` with a counter](exercises/module-005/exercise-001)
- Exercise 2 - [`for` over a list](exercises/module-005/exercise-002)
- Exercise 3 - [`while` with a condition](exercises/module-005/exercise-003)
- Exercise 4 - [Accumulators](exercises/module-005/exercise-004)
- Exercise 5 - [Nested loops](exercises/module-005/exercise-005)

## Module 6 - Functions

- Exercise 1 - [Definition and call](exercises/module-006/exercise-001)
- Exercise 2 - [Parameters and return](exercises/module-006/exercise-002)
- Exercise 3 - [Scope](exercises/module-006/exercise-003)
- Exercise 4 - [Value semantics: copying lists](exercises/module-006/exercise-004)
- Exercise 5 - [Functions with multiple parameters](exercises/module-006/exercise-005)

## Module 7 - Recursion

- Exercise 1 - [Factorial](exercises/module-007/exercise-001)
- Exercise 2 - [Fibonacci](exercises/module-007/exercise-002)
- Exercise 3 - [Recursion over lists](exercises/module-007/exercise-003)
- Exercise 4 - [Recursion vs. iteration](exercises/module-007/exercise-004)

## Module 8 - Data Structures

- Exercise 1 - [Lists: creation and access](exercises/module-008/exercise-001)
- Exercise 2 - [Lists: mutation and copying](exercises/module-008/exercise-002)
- Exercise 3 - [Dictionaries: key and value](exercises/module-008/exercise-003)
- Exercise 4 - [Dictionaries: insertion and removal](exercises/module-008/exercise-004)
- Exercise 5 - [Nested structures](exercises/module-008/exercise-005)

## Module 9 - Sorting and Searching

- Exercise 1 - [Bubble sort](exercises/module-009/exercise-001)
- Exercise 2 - [Recursive bubble sort](exercises/module-009/exercise-002)
- Exercise 3 - [Insertion sort](exercises/module-009/exercise-003)
- Exercise 4 - [Finding the smallest (selection)](exercises/module-009/exercise-004)
- Exercise 5 - [Merge sort (divide and conquer)](exercises/module-009/exercise-005)
- Exercise 6 - [Comparing: counting swaps](exercises/module-009/exercise-006)

## Module 10 - Algorithmic Patterns

- Exercise 1 - [Two pointers](exercises/module-010/exercise-001)
- Exercise 2 - [Sliding window](exercises/module-010/exercise-002)
- Exercise 3 - [Fast/slow pointers](exercises/module-010/exercise-003)
- Exercise 4 - [Backtracking](exercises/module-010/exercise-004)
- Exercise 5 - [Greedy](exercises/module-010/exercise-005)

## Module 11 - Errors as Values

- Exercise 1 - [`Result`: `Ok` and `Err`](exercises/module-011/exercise-001)
- Exercise 2 - [`Option`: `Some` and `None`](exercises/module-011/exercise-002)
- Exercise 3 - [The `?` operator](exercises/module-011/exercise-003)
- Exercise 4 - [`match` on `Result`](exercises/module-011/exercise-004)
- Exercise 5 - [Error propagation](exercises/module-011/exercise-005)

## Module 12 - Types and Data Modeling

- Exercise 1 - [`type` with fields](exercises/module-012/exercise-001)
- Exercise 2 - [`type` as enum (variants)](exercises/module-012/exercise-002)
- Exercise 3 - [`match` on defined types](exercises/module-012/exercise-003)
- Exercise 4 - [Composing types](exercises/module-012/exercise-004)
- Exercise 5 - [Domain modeling](exercises/module-012/exercise-005)

## Module 13 - Concurrency

- Exercise 1 - [Tasks: creation and waiting](exercises/module-013/exercise-001)
- Exercise 2 - [Groups of tasks](exercises/module-013/exercise-002)
- Exercise 3 - [Channels: sending and receiving](exercises/module-013/exercise-003)
- Exercise 4 - [Shared values](exercises/module-013/exercise-004)
- Exercise 5 - [Communication between tasks](exercises/module-013/exercise-005)

## Module 14 - Standard Library and Development Tools

- Exercise 1 - [Files: reading and writing](exercises/module-014/exercise-001)
- Exercise 2 - [JSON: parse and serialization](exercises/module-014/exercise-002)
- Exercise 3 - [HTTP: client with TLS](exercises/module-014/exercise-003)
- Exercise 4 - [Regular expressions](exercises/module-014/exercise-004)
- Exercise 5 - [`kojic test`: basic tests](exercises/module-014/exercise-005)

## Module 15 - Final Project

- Exercise 1 - [Specification and design](exercises/module-015/exercise-001)
- Exercise 2 - [Implementation](exercises/module-015/exercise-002)
- Exercise 3 - [Tests and refinement](exercises/module-015/exercise-003)

## License

- The code (the `.kj` files, the data files of the solutions and the code examples in the statements) is under the [MIT License](LICENSE).
- The text of the course (the statements, the README files and the other documents) is under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE-docs).
