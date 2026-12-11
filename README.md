# Minimum Spanning Tree Blitz — Fastest Exact Solver

[![Competition](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![Rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/inikangai14-sys/mst-blitz-fastest-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![Reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/inikangai14-sys/mst-blitz-fastest-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

Exact minimum spanning tree solver for the [Minimum Spanning Tree Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) bounty on make.fun. Python 3.13, standard library only.

## How it works

`main.py` implements Kruskal's algorithm with an iterative union-find (path halving + union by size, no recursion, no function calls in the hot loop):

1. Reads the graph from `MAKEFUN_INPUT_DIR/<id>.in` (fallback `/input/<id>.in`) as bytes, splits once, and maps to exact Python integers — never floats, so weights up to 2^62 − 1 and totals past 2^63 stay exact.
2. Ignores loops (`u == v`); keeps every repeated edge (no dedup).
3. Sorts edges by weight with the built-in Timsort over `(w, u, v)` tuples.
4. Unions edges in order, stopping early once `n − 1` edges are accepted; the union count also proves connectivity, so no separate BFS/DFS is needed.
5. Writes one line — the exact MST total, or `-1` when the graph is not connected — to `MAKEFUN_OUTPUT_DIR/<id>.out` (fallback `/output/<id>.out`). Never reads stdin, never writes stdout.

## Speed (measured on the build VM)

| Test | Time |
| --- | --- |
| Practice test (17,600 vertices, 50,600 edges) | 0.135–0.148 s |
| Long chain (50,000 vertices, 100,000 edges) | 0.284 s |
| Dense (390 vertices, 77,865 edges) | 0.153 s |
| Equal weights 1/2/3 (27,720 vertices, 87,120 edges) | 0.188 s |
| Disconnected (49,800 vertices, 59,000 edges) | 0.160 s |
| Giants near 2^62 (21,120 vertices, 60,720 edges) | 0.148 s |
| Loops + repeated edges (17,160 vertices) | 0.130 s |

All 7 public examples pass (ex1 `6`, ex2 `-1`, ex3 `7`, ex4 `0`, ex5 `13844065254536904701`, ex6 `-1`, practice `16852277187083699135348`), and every stress graph above was cross-checked against an independent Prim implementation.

A Prim + heap variant was benchmarked and rejected: Kruskal was faster on every shape (dense 0.153 s vs 0.172 s, practice 0.136 s vs 0.214 s, chain 0.286 s vs 0.424 s). A slice + zip parsing variant was within noise and not adopted.

## Run it

Place a case file in an input directory and set the environment variables (or use `/input` and `/output` directly):

- Input directory: `MAKEFUN_INPUT_DIR` (default `/input`)
- Output directory: `MAKEFUN_OUTPUT_DIR` (default `/output`)

The program finds the single `<id>.in` file in the input directory and writes `<id>.out` to the output directory.

## License

MIT — see [LICENSE](LICENSE).
