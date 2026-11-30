# Exercise 5 - `kojic test`: basic tests

Tests are `test 'name' { ... }` blocks written next to the code they test, and they check with `assert(condition)`. `kojic run` ignores them; `kojic test` runs each one in a process of its own and reports which passed.

Write:

- `fizzBuzz(n: int): string`: `'FizzBuzz'` for multiples of 15, `'Fizz'` for multiples of 3, `'Buzz'` for multiples of 5, and the number otherwise.
- `isPalindrome(text: string): boolean`, ignoring upper and lower case.
- At least four tests.

Run them with:

```sh
kojic test main.kj
```

Expected output (the time varies):

```
ok    main.kj: fizzBuzz gives the number
ok    main.kj: fizzBuzz gives Fizz, Buzz and FizzBuzz
ok    main.kj: palindromes
ok    main.kj: not palindromes

4 passed, 0 failed (0.05 s)
```

Then, break `fizzBuzz` on purpose and run the tests again to see how a failure is reported.
