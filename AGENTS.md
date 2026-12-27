# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

C++11 solutions to Google Code Jam 2014 qualification problems, one self-contained file per problem. Each reads the contest input from stdin and prints `Case #N: ...` lines.

## Commands

```sh
make check           # build every solution and compare its output with the expected answers; also run by CI
make 2014/qual-a     # build one
```

## Conventions

- A new solution needs `<year>/<name>.cpp`, an input file named `<year>/<name>-input-small.txt`, its answers in `<year>/tests/<name>-expected.txt`, and a line in `PROGS` in the `Makefile`. Add the program to `.gitignore` too.
- Code builds with `-Wall -Werror`. Include every standard header it uses.
- Don't fill an expected file with whatever the program prints; check the answers against the problem first. `qual-c` may print any valid grid, so its expected file is just one correct layout, and a difference there isn't always a mistake.

Changes to `master` go through a pull request.
