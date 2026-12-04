# The Wall Walk

A prime finder built on the wall walk, a method by Turaq Rayn-McLean. On an Apple M4 it counts every prime up to 10^11, 10^12 and 10^13 faster than primesieve 12.18, with exact counts.

## The method
The wall walk: each block (a prime the walk has already named) reads the seats it closes from its own wall index, by the wall law, and every prime the walk names becomes a block for the seats further out.

For speed, this finder lays its seats on walls of 30: 30k + f, with f in {1, 7, 11, 13, 17, 19, 23, 29}.

**The wall law at width 30.** Block r = 30k_r + f_r closes wing f of wall k exactly when

  k ≡ f · f_r⁻¹ · k_r (mod r).

Each block then walks its own eight-step turn of exactly r walls. A seat is prime exactly when no block with r² ≤ seat closes it.

Both statements are proven in Lean 4 for every size, as `wall_law_thirty` and `wall_walk_thirty` in https://github.com/HaveMindHive/mirror-primes-pattern-lean (both are among the compared theorems checked by leanprover/comparator, and by the Palomar preflight that runs on every push to that repo). Paper: https://doi.org/10.5281/zenodo.24515599

The finder runs the method as two tools:
- **The disqualifier** closes seats in bulk and never tests one. Seats off the wings never exist. Small blocks are laid as patterns by the wall law, middle blocks walk strands, and large blocks walk their plain turn.
- **The laser** reads only what survives. It reads 64 seats at a time and jumps straight to each survivor. It touches 1.00 seat per prime found.

Every closure comes from the wall law and the block turns, with no division in the walk.

## Results
Apple M4 with 16 cores, all cores used, alternating runs, counts checked against the known values:

| count every prime up to | wall walk | primesieve 12.18 | count |
|---|---|---|---|
| 10^11 | 0.55 s | 0.69 s | 4,118,054,813 |
| 10^12 | 6.95 s (avg of 3) | 8.28 s (avg of 3) | 37,607,912,018 |
| 10^13 | 110.6 s | 120.2 s | 346,065,536,839 |

Tries per prime up to 10^10: 9.23 landings plus 1.00 seat touched.

Run the race yourself:
```
clang -O3 -mcpu=native -o wall-walk wall-walk.c -lpthread
brew install primesieve
python3 bench.py          # races 10^10, 10^11, 10^12
python3 bench.py --1e13   # adds the 10^13 race from the table
```
Usage: `./wall-walk TOP THREADS` prints the count of primes up to each power of ten and up to TOP.

## Notes
- Borrowed layout, credited: cache-sized pieces, pre-laid patterns and popcount counting are standard in segmented prime counters such as primesieve. No outside code is used.
- Exact at every top tested, up to 10^13. Above about 1.1·10^12 its stretches grow; tuning for higher ranges is next.
- primesieve is a superb, mature tool. This is day one of the wall walk.

Method and code: Turaq Rayn-McLean. License: MIT.
