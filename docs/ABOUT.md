# About

[Dyalog APL][dyalog] is a modern version of [APL][apl-wiki], the array programming language that Kenneth Iverson created in the 1960s.
APL began as a mathematical notation, and it still reads like one.

In APL, every value is an array: a single number, a list, a table, or an array with more dimensions.
Most built-in functions work on whole arrays at once, so you rarely write loops.
For example, `+/1 2 3` gives `6`, and `4 6 8÷2 3 4` divides each item on the left by the matching item on the right, giving `2 2 2`.

Each built-in function is a single symbol, such as `⍴`, `⍳` or `⌽`.
Programs are short, often a single line, and you can see a whole algorithm at a glance.
To type the symbols, you can use one of the APL keyboard layouts provided by Dyalog, or click them on the language bar in its editors.

Dyalog APL also has dfns (functions written in braces, such as `{(+/⍵)÷≢⍵}`), operators that combine functions into new ones, and namespaces and classes for larger programs.
You can try any expression in an interactive session and see the result straight away.

[Dyalog Ltd][dyalog] develops Dyalog APL. It runs on Windows, macOS and Linux, and it is free for personal and non-commercial use.
Companies in finance, insurance and logistics have run critical systems on it for decades.
To try it in your browser, go to [TryAPL][tryapl].

[dyalog]: https://www.dyalog.com
[apl-wiki]: https://aplwiki.com/wiki/APL
[tryapl]: https://tryapl.org
