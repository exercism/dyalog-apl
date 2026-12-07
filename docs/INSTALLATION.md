# Installation

## Installing Dyalog APL

Dyalog APL runs on Windows, macOS and Linux.
It is free for personal and non-commercial use.

1. Download the installer for your system from [Dyalog's download page][download].
2. Run the installer.
   On Linux, Dyalog provides `.deb` and `.rpm` packages.
3. Set up the APL font and keyboard layout, so that you can type APL symbols.
   The [fonts and keyboards page][keyboard] has instructions for each system.

The track's tests need Dyalog APL 20.0 or later.
When you download it, choose the Unicode edition, because the test scripts only run on that edition.

## Checking the installation

The tests run with `dyalogscript`, which comes with Dyalog APL.
To check that it works, download an exercise with the Exercism CLI and run its tests from the exercise folder:

```shell
dyalogscript runtests.apls
```

If your terminal can't find `dyalogscript`, find the folder in your Dyalog installation that holds `dyalogscript`, and add that folder to your `PATH`.

## Choosing an editor

Dyalog comes with an interactive session, where you can run APL expressions and edit functions.

- On Windows, the Dyalog IDE opens when you start Dyalog.
- On macOS, Dyalog uses the [RIDE][ride], a cross-platform development environment for Dyalog.
- On Linux, you can use the RIDE or the session in your terminal.

You can also edit the exercise files in any text editor that handles Unicode, and run the tests from the command line.
The [Getting Started page][getting-started] lists more options.

## Using Docker

If you use Docker, you can run Dyalog from its official [Docker image][docker], `dyalog/dyalog`, without installing it on your machine.
Exercism's test runner is built from this image.

[download]: https://www.dyalog.com/download-zone.htm
[keyboard]: https://www.dyalog.com/apl-font-keyboard.htm
[ride]: https://dyalog.github.io/ride/latest/
[getting-started]: https://www.dyalog.com/getting-started.htm
[docker]: https://hub.docker.com/r/dyalog/dyalog
