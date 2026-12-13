# Instructions append

## Large numbers

The total number of grains on the board is 18446744073709551615, which is too large for Dyalog's normal numbers.
Dyalog holds whole numbers up to 2147483647 as integers, and stores anything larger as a 64-bit float.
A float holds large whole numbers only approximately, so the last digits of the total would be wrong.

To get the total exactly, use `big` from Dyalog's [`dfns` workspace][big].
`big` is an operator that does arithmetic on whole numbers of any size.
Its arguments are numbers or character vectors of digits, and it returns a character vector of digits:

```apl
      '18446744073709551615' +big 1
18446744073709551616
```

To use `big` in your solution, copy it into the `Grains` namespace at the top of `Grains.apln`:

```apl
:Namespace Grains
    'big'⎕CY'dfns'
```

`Total` returns the total as a character vector of digits, which is what `big` returns.

[big]: https://dfns.dyalog.com/n_big.htm
