# png-squeeze — make.fun bounty entry

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Takoyaki061/make-fun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Takoyaki061/make-fun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeezes 1280×720 screenshots into the smallest lossless PNGs. Entry for the
[make.fun bounty](https://make.fun/bounty/png-squeeze-01-run-20261127)
"Squeeze screenshots into the smallest PNG, 27 November 2026" ($100 in USDC).

## How it works

`main.ts` (Node 22, stdlib only) reads each instance from `/input/<id>/image.png`
and writes `/output/<id>/image.png`. Per image it screens output forms — palette
(count / luminance order), grey, grey+alpha, RGB, RGBA, with a tRNS key when a
single fully-transparent value exists — picks the best per-row PNG filter by a
short-zlib proxy cost (fixed filters, minimum-sum, distinct-pairs, and brute
force), then encodes the winning filtered stream with a custom optimal-parsing
deflate encoder (hash-chain match search, shortest-path parse under iterative
Huffman costs, dynamic Huffman blocks), falling back to zlib level 9 whenever
that is smaller; the custom stream is verified by inflating it back first.

Practice-set score: **716,786** (house baseline 420,399), ~32 s for all 8 images.

## Run

```sh
node main.ts
```

Reads `/input`, writes `/output` (override with `MAKEFUN_INPUT_DIR` /
`MAKEFUN_OUTPUT_DIR`). Deterministic: no clock, no randomness, no network.

## License

MIT — see [LICENSE](LICENSE).

Optional: earn referral rewards, a second way to make money —
[make.fun/r/hw8m84ng](https://make.fun/r/hw8m84ng).
