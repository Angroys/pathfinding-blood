# pathfinding-blood: a port of the Python library pathfinding in Blood

pathfinding-blood is an independent port of part of the Python library [pathfinding](https://github.com/brean/python-pathfinding) 1.0.23 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: shortest paths on a grid, for example in games. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Grid`, `AStarFinder` and `DijkstraFinder`, with weights, all kinds of diagonal steps, the built-in heuristics and borders that can be crossed

**Limits:** No other finders, graphs, worlds, connected nodes, `grid_str`, `time_limit` or own heuristics. The nodes do not show the costs of the last search.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pathfinding-blood.git
cd pathfinding-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pathfinding")
```

## Tests

4 tests in Blood, and 322 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| A* across a grid of 100 x 100, diagonal | 16.9 | 0.476 | 35 times faster |
| Dijkstra across a grid of 100 x 100 | 35 | 0.889 | 39 times faster |
| A* across a grid of 8 x 8 | 0.202 | 0.0123 | 16 times faster |
| Make a grid of 100 x 100 | 10.3 | 2.05 | 5.0 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pathfinding-blood replace the Python library pathfinding?

Only for the part it covers: `Grid`, `AStarFinder` and `DijkstraFinder`, with weights, all kinds of diagonal steps, the built-in heuristics and borders that can be crossed. No other finders, graphs, worlds, connected nodes, `grid_str`, `time_limit` or own heuristics. The nodes do not show the costs of the last search. For input it does not cover it stops with an error. You build it yourself, and importing pathfinding still loads the original.

### Is pathfinding-blood faster than pathfinding?

In the main task (A* across a grid of 100 x 100, diagonal) this project measured 16.9 ms for the original and 0.476 ms for the Blood version, which is 35 times faster. No measured task was slower.

### Does pathfinding-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
