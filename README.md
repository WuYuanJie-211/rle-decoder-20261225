# Fastest Run-Length Decoder in Python 3.13

[![make.fun bounty](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/WuYuanJie-211/rle-decoder-20261225/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/WuYuanJie-211/rle-decoder-20261225/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

An entry for the make.fun bounty above. `main.py` reads the single
`/input/<id>.in` file, decodes its run-length encoded line (letter/count
pairs such as `a3b12c1`), and writes the decoded string plus a newline to
`/output/<id>.out`.

## How it works

For a long line, the expansion is handed to `_struct.pack`. Translating
the letters (and the trailing newline) to `s` turns a chunk of the line
into a pack format such as `b'3s12s1s'`, where each count becomes the
width of an `s` field. Feeding `pack` one long run of the matching letter
per field truncates each run to exactly its count, all inside C — no
per-pair Python work and no integer parsing in Python.

Details that matter at this scale:

- Only `posix` (already loaded by the interpreter) is imported up front;
  `_struct` is imported only for long lines. Short lines take a plain
  loop and skip the table entirely.
- The line is processed in 16 KiB chunks aligned to pair boundaries
  (measured fastest whole-process on the practice and full-size
  examples; one pack for the whole line was slower), and the chunk
  outputs are written with a single `writev`. The input file is found
  with one `listdir`, which measured faster than guessing the hidden
  tests' `f01`–`f10` names and paying for failed opens.
- A count longer than the prepared letter runs would be padded with NUL
  bytes by `pack`, so any chunk whose output contains a NUL is redone
  with the plain loop. That keeps single huge counts (for example
  `k1000000`) exact.

## Running it

The grader runs `python3 -P -s /bot/main.py` with the test mounted at
`/input` and an empty `/output`. There are no dependencies beyond the
Python 3.13 standard library.

## License

MIT — see [LICENSE](LICENSE).
