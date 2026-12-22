# Instructions append

## Typing APL glyphs

APL uses special glyphs that are not on a standard keyboard.
In Exercism's online editor, type a backtick (`` ` ``) to see a list of glyphs, and pick one to insert it.
To narrow the list, type a glyph's key or name after the backtick, such as `` `r `` or `` `rho `` for `⍴`.
To learn how to type them elsewhere, read [Typing glyphs][typing-glyphs] on the APL Wiki.

## Your solution file

Your solution goes in `HelloWorld.apln`.
This file defines a namespace, `HelloWorld`, and the tests call the function `HelloWorld` inside it.
Every exercise on this track works the same way.

Inside the namespace, you can define a function in either of two ways.
For example, a function `Double` that doubles its argument can be written as a dfn, with the code in braces:

```apl
    Double←{2×⍵}
```

It can also be written tacitly, as a train or a derived function:

```apl
    Double←2∘×
```

Use whichever style suits the problem.
You can also add other functions to the namespace and call them from your solution.

[typing-glyphs]: https://apl.wiki/Typing_glyphs#Prefix_key
