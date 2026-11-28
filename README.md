# png-squeeze — Lossless PNG Re-encoder

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/pumagin/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/pumagin/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG re-encoder written from scratch, Node standard library only (`node:zlib`, `node:fs`, `node:path`). It decodes the stored RGBA input, then picks the smallest exact representation among colour-type reductions (palette / grey / grey+alpha / RGB / RGBA, plus a tRNS transparent key when one exists), each screened with several per-row filter schemes (fixed, minimum-sum, fewest-pairs, and a per-row brute-force search scored by small deflate runs). The winner is written as a single-IDAT PNG, bit depth 8, no interlace, only IHDR/PLTE/tRNS/IDAT/IEND chunks, deflated with zlib level 9. Deterministic: fixed candidate order, no clock, no environment input beyond the input/output directory variables. Practice set: 8/8 pixel-exact.

## Run

```sh
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

Reads `<input>/<id>/image.png` (1280×720) and writes the re-encoded PNG to `<output>/<id>/image.png`.

<sub>Entered on [make.fun](https://make.fun/?ref=z9221bm1&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
