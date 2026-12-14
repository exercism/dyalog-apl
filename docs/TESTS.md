# Tests

Each exercise has a solution file and a test file, named after the exercise.
The examples on this page use the Leap exercise, which has the solution file `Leap.apln` and the test file `Leap_tests.apln`.

The solution file defines a namespace named after the exercise, such as `Leap`.
The tests call a function in that namespace, such as `Leap`.
Inside the namespace, you can define a function as a dfn, such as `Double←{2×⍵}`, or tacitly, such as `Double←2∘×`.
You can also add other functions to the namespace and call them from your solution.

The test file defines a namespace, such as `Leap_tests`, which holds the tests.
Each test is a function whose name starts with `test_`.

## Running the tests

The tests use [DTest][dtest], which comes with Dyalog APL 18.2 and later.

### From the command line

Each exercise has a `runtests.apls` script. From the exercise folder, run:

```shell
dyalogscript runtests.apls
```

The script loads the exercise into a workspace, runs the tests in the order of the test file, and prints DTest's report.
It exits with 1 if any test fails.

### In a Dyalog session

1. Link the exercise folder into the workspace:

   ```apl
         ]LINK.Create # /path/to/leap
   ```

   You will now see your solution's namespace, `Leap`, and the test namespace, `Leap_tests`, in the workspace.
   Changes you make to `Leap` in the Dyalog editor are saved to `Leap.apln`.

2. Run the tests:

   ```apl
         ]DTest Leap_tests
   ```

DTest lists every test that failed, with a message that shows the expected value and the actual value.
If all the tests pass, DTest says how many tests passed.

DTest runs the tests in a random order. To run them in the order of the test file, add `-order=1`:

```apl
      ]DTest Leap_tests -order=1
```

## Debugging a test

If a test signals an error, you can add `-halt` to stop at the error and open the tracer:

```apl
      ]DTest Leap_tests -halt
```

You can also run a single test yourself. A test returns an empty character vector when it passes, and a message when it fails:

```apl
      Leap_tests.test_year_divisible_by_400_is_leap_year ⍬
```

## How a test works

A test calls your solution and compares the result with the expected value:

```apl
    test_year_divisible_by_400_is_leap_year←{1 Expect ##.Leap.Leap 2000}
```

`##.Leap.Leap` is the function `Leap` inside the namespace `Leap` in your solution file.

`Expect` is defined at the bottom of the test file.
It returns an empty character vector if the two values match (`≡`), and a failure message if they don't.

### Tests for errors

Some tests check that your solution signals an error:

```apl
    test_disallow_first_strand_longer←{'AATG' (##.Hamming.Hamming ExpectError 11) 'AAA'}
```

`ExpectError` calls your function and checks the number of the error it signals, here 11 (`DOMAIN ERROR`).
The message doesn't matter, so `'strands must be of equal length'⎕SIGNAL 11` and a `DOMAIN ERROR` from a primitive both pass.
The stub of each exercise says which error number to signal.

In a few exercises, your solution can either signal an error or return a special value:

```apl
    test_zero_is_an_error←{(##.CollatzConjecture.CollatzConjecture ExpectErrorOrResult 11 ¯1) 0}
```

This test passes if your function signals error 11 or returns `¯1`.

[dtest]: https://github.com/Dyalog/DBuildTest/wiki/DTest
