# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

C++11 solutions to Google Code Jam 2014 qualification problems, one self-contained file per problem. Each reads the contest input from stdin and prints `Case #N: ...` lines.

## Commands

```sh
make check           # build and run every solution on its small input; also run by CI
make 2014/qual-a     # build one
```

## Conventions

- A new solution needs `<year>/<name>.cpp`, an input file named `<year>/<name>-input-small.txt`, and a line in `PROGS` in the `Makefile`. Add the program to `.gitignore` too.
- Code builds with `-Wall -Werror`. Include every standard header it uses.
- There are no expected-output files, so `make check` shows only that a program built and exited with 0. Compare the output with the problem statement when changing a solution.

Changes to `master` go through a pull request.
