# Instructions append

In APL, the clock is the `'HH:MM'` string returned by `Clock`.
To add minutes to a clock, add them to the minutes you give `Clock`: `Clock 10 (0+3)` gives `'10:03'`.
To subtract minutes, subtract them in the same way.
Two clocks are equal if their strings match, so `(Clock 10 37)≡Clock 34 37` gives `1`.
