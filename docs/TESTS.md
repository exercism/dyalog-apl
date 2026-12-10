# Tests

Each exercise has a solution file, such as `Leap.apln`, and a test file, such as `Leap_tests.apln`.
The solution file defines a namespace, `Leap`, which holds your solution, the function `Leap`.
The test file defines a namespace, `Leap_tests`, which holds the tests.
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

`##.Leap.Leap` is the function `Leap` in your solution's namespace, `Leap`.

`Expect` is defined at the bottom of the test file.
It returns an empty character vector if the two values match (`≡`), and a failure message if they don't.

[dtest]: https://github.com/Dyalog/DBuildTest/wiki/DTest
