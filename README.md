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
make check      # build, then run each one on its small input
2014/qual-a < 2014/qual-a-input-small.txt
```

`make check` fails if a solution doesn't build or exits with an error. It doesn't compare the output with expected answers.

## License

[MIT](LICENSE) for the solutions.
