# CppKaiConsoleLib

The KAI Console: the REPL engine behind KAI's Console app and kaish. It runs Pi,
Rho and shell commands over one Executor, with history, colour output and, when
built with `KAI_USE_ENET`, a network console.

Builds the `ConsoleLib` library.

| Path | What |
|---|---|
| `Include/KAI/Console/Console.h` | the `Console` class |
| `Include/KAI/Console.h` | convenience include |
| `Source/Console.cpp` | implementation |

## Errors

- `Process` reports a translation failure (lexer, parser or type error, in
  any language) on stderr as `Error: <message>`, and returns an exception
  thrown while running as `Error: <line>:<column>: <message>` with the
  source line and a caret, using `Executor::GetErrorSite()`. Without a known
  position it returns `Error: <message>`.
- `ExecuteFile` keeps comment and blank lines as empty lines, so positions
  count every line of the file.
- Rho input is parsed as statements, so every line of a multi-line input
  runs; Pi and added languages get their own structure.
- `ExecuteFile` sends a failed chunk's message to stderr and returns `false`
  if any chunk failed, so a caller can exit non-zero.
- `Run` returns at end of input, as `exit` does, with what was read so far
  still run; it stops waiting for the rest of an unclosed `{` then too.

## Input

`Run` reads a line at a time from stdin, or from the stream given to
`SetInput(std::istream *)`. On Linux it reads the terminal in raw mode, for
colour as you type, only when stdin is a terminal and no stream is set, so
piped input works there too.

## Dependencies

- [CppKaiLanguage](https://github.com/cschladetsch/CppKaiLanguage): PiLang, RhoLang
- [CppKaiCore](https://github.com/cschladetsch/CppKaiCore): Core, CommonLang, Executor, `KAI/Network/Transport.h`,
  and the terminal colours (`KAI/Console/ConsoleColor.h`, `rang.hpp`), which Core uses too

As part of a parent project (CppKAI, CppKaiShell) those targets already exist.
Standalone:

```
cmake -S . -B build -DKAI_LANGUAGE_DIR=../CppKaiLanguage -DKAI_CORE_DIR=../CppKaiCore
cmake --build build
```

Extracted from CppKaiCore with its history.