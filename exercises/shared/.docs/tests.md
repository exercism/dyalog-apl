# Tests

To run the tests from the command line, run this in the exercise folder:

```shell
dyalogscript runtests.apls
```

To run them in a Dyalog session, link the exercise folder and run DTest on the test namespace.
For the Leap exercise, that is:

```apl
      ]LINK.Create # /path/to/leap
      ]DTest Leap_tests
```

DTest lists every test that failed.
If all the tests pass, DTest says how many tests passed.
