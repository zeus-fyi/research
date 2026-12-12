# Research: run data

This repository holds proprietary run data, published for public inspection as proof of technology only.

## Ergo on one node of 4 NVIDIA B300 GPUs, 11 December 2026

**Our build of Amazon's public Ergo model served 100 people at once on one node, each with a conversation of more than
257,000 tokens of its own, and 126 in a second run. The vendor's MXFP4 release (4.25 bits a weight) fits 40 on the
same node.** At the 40 people stock can hold, ours is 1.15 to 1.16 times faster for each person. With everyone
generating, ours produces 1.13 million output tokens per kWh of GPU energy against 0.56 to 0.67 million for stock.

### Speed per person, at stock's limit and beyond

![Speed per person, at stock's limit and beyond](ergo-4x-b300-2026-12-11/charts/speed-per-person.png)

**262,144 tokens per person**

| People at once | Ours | Stock MXFP4 (8-bit cache) |
|---|---|---|
| 40, stock's limit | 16.3 to 19.7 tokens/s per person (estimate) | 14.2 to 17.0 tokens/s per person (estimate) |
| 100 | 11.4 tokens/s per person, 1,142 in all (measured) | does not fit |
| 126 | 10.7 tokens/s per person, 1,300 in all (measured) | does not fit |

**About a million tokens per person**

| People at once | Ours | Stock MXFP4 (8-bit cache) |
|---|---|---|
| 10, stock's limit | 29.3 to 30.6 tokens/s per person (estimate) | 24.3 to 25.4 tokens/s per person (estimate) |
| 25 | 15.5 to 16.1 tokens/s per person, 388 to 402 in all (measured) | does not fit |

### Output tokens per kWh

![Output tokens per kWh of GPU energy: ours measured against the stock estimates](ergo-4x-b300-2026-12-11/charts/tokens-per-kwh.png)

| Contexts | Ours, measured | Stock MXFP4, 8-bit cache, estimate | Stock MXFP4, 16-bit cache, estimate |
|---|---|---|---|
| 262,144 tokens each | 1.13 M tokens per kWh (100 people) | 0.56 M to 0.67 M (40 people) | 0.41 M to 0.47 M (20 people) |
| About a million tokens each | 0.40 M tokens per kWh (25 people) | 0.25 M to 0.26 M (10 people) | 0.17 M (5 people) |

Energy for a million output tokens (lower is better):

| Contexts | Ours, measured | Stock MXFP4, 8-bit cache, estimate | Stock MXFP4, 16-bit cache, estimate |
|---|---|---|---|
| 262,144 tokens each | 0.89 kWh | 1.49 to 1.79 kWh | 2.13 to 2.47 kWh |
| About a million tokens each | 2.50 kWh | 3.79 to 3.96 kWh | 5.77 to 5.84 kWh |

Ours against stock, in tokens per kWh:

| Contexts | Against 8-bit cache | Against 16-bit cache |
|---|---|---|
| 262,144 tokens each | 1.68x to 2.01x | 2.40x to 2.78x |
| About a million tokens each | 1.52x to 1.58x | 2.30x to 2.33x |

### What is measured and what is estimated

Ours is measured on the node on 11 December 2026; nobody was pushed out of memory. Stock is our estimate: how many
people fit comes from its size on the same node, its speed from decode timings measured for both builds on the same
GPU type, and its energy from that speed at the GPU power we measured in the same test. No stock run was made on this
node. The vendor's build is public, so anyone can run it and benchmark it.

The full results, the one-page, the 60-second video and the recorded data behind every figure are in
[`ergo-4x-b300-2026-12-11/`](ergo-4x-b300-2026-12-11/).

## Runs

Each folder is one test run: what was run, the results, and the recorded data behind them, so that a reader can
check each figure against the files. How the technology works is not part of this repository, and neither are the
model's files.

| Folder | What was run | When |
|---|---|---|
| [`ergo-4x-b300-2026-12-11/`](ergo-4x-b300-2026-12-11/) | Amazon's public Ergo model in our build, serving 100 people at once on one node of 4 NVIDIA B300 GPUs | 11 December 2026 |

Start with the run folder's own `README.md`: it says what each folder and file holds and how to check a figure.
