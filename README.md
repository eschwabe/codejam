# Code Jam

C++ solutions to the Google Code Jam 2014 qualification round. Kept for reference; Google has since ended the contest.

| File | Problem |
| --- | --- |
| `2014/qual-a.cpp` | Magic Trick |
| `2014/qual-b.cpp` | Cookie Clicker Alpha |
| `2014/qual-c.cpp` | Minesweeper Master |
| `2014/qual-d.cpp` | Deceitful War |

## Run

Requires `g++` and `make`.

```sh
make            # build every solution
make check      # build, then compare each one's output with the expected answers
2014/qual-a < 2014/qual-a-input-small.txt
```

`make check` runs each solution on its small input. It fails if a solution doesn't build, exits with an error, or prints something other than `2014/tests/<name>-expected.txt`.

## License

[MIT](LICENSE) for the solutions.
