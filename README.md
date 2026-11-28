# PNG Squeeze — smallest lossless PNG for screenshots

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/MuhamadRifansyah/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/MuhamadRifansyah/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

One program that squeezes screenshots into the smallest PNG, losslessly:
every pixel's red, green, blue and alpha decodes exactly as it was,
including a fully transparent pixel's colour. Built for make.fun's
"Squeeze screenshots into the smallest PNG, 27 November 2026" bounty,
$100 in USDC. Bounty page: https://make.fun/bounty/png-squeeze-01-run-20261127
Try make.fun: https://make.fun/r/1fc9hzy4

## How it works

`main.ts` is a single self-contained program (pure Node.js standard
library — no dependencies, nothing installed at run time). For each
1280×720 RGBA screenshot it:

1. Decodes the stored PNG to raw RGBA pixels.
2. Analyses the image: unique colours, greyscale?, all opaque?
3. Builds every lossless encoding that fits and keeps the smallest:
   - **RGBA** (colour type 6) with per-row adaptive filtering
   - **RGB** (type 2) when every pixel is opaque
   - **Grey** (type 0) / **Grey+Alpha** (type 4) when R == G == B everywhere
   - **Palette** (type 3) + tRNS when the image uses at most 256 colours,
     trying two palette orders (frequency and colour-sorted)
4. Picks each row's filter from all five PNG filters by the smallest sum
   of absolute signed filtered bytes.
5. Compresses with zlib level 9 / memLevel 9, and tries the Z_FILTERED
   and Z_RLE strategies on the winner — smallest stream wins.
6. Emits a strict PNG: bit depth 8, not interlaced, only IHDR, PLTE,
   tRNS, IDAT (one zlib stream) and IEND, with correct CRCs.

Everything is deterministic: two runs on the same input write the same
bytes. No network, no clock, no randomness.

## Run it

```sh
node main.ts [input.png | input-dir] [output-dir]
```

With no arguments it reads `$MAKEFUN_INPUT_DIR` (default `/input`) and
writes `$MAKEFUN_OUTPUT_DIR` (default `/output`), as the grader runs it:
`node /bot/main.ts`. Each input PNG is recompressed in place by name; a
single-input run also writes `output.png` and `out.png` aliases.

## Benchmarks (local, 1280×720 screenshots)

| image | in (stored PNG) | out | saved |
| --- | --- | --- | --- |
| flat UI, ≤256 colours | 3,688,375 | 2,956 / 2,912 | 99.9% |
| rich colour / photo-like | 3,688,375 | 909,215 / 1,031,175 | 75.3% / 72.0% |
| transparent background | 3,688,375 | 2,269 | 99.9% |
| greyscale | 3,688,375 | 9,527 / 9,479 | 99.7% |
| **total, 8 images** | **29,507,000** | **1,969,802** | **93.3%** |

Against the house baseline (fixed-Paeth filter on every row + zlib
level 9, RGBA), the entry is smaller on every test image: flat
2,956 vs 6,730; grey 9,527 vs 21,943; rich 909,215 vs 1,049,001;
transparent 2,269 vs 6,086. Whole set of 8 runs in ~12 s locally
(limit is 60 s), and two runs write byte-identical output.
