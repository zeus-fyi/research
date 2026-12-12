# Research: run data

This repository holds proprietary run data, published for public inspection as proof of technology only.

## Ergo on one node of 4 NVIDIA B300 GPUs, 11 December 2026

**Our build of Amazon's public Ergo model served 100 people at once on one node, each with a conversation of more than
257,000 tokens of its own, and 126 in a second run. The vendor's MXFP4 release (4.25 bits a weight) fits 40 on the
same node.** At the 40 people stock can hold, ours is 1.15 to 1.16 times faster for each person. With everyone
generating, ours produces 1.13 million output tokens per kWh of GPU energy against 0.56 to 0.67 million for stock.

### At a glance: people, speed and time to first token

![Speed and time to first token, at stock's limit and beyond](ergo-4x-b300-2026-12-11/charts/speed-per-person.png)

| Context each | People at once | Ours: tokens/s per person | Ours: first token for 95 % of people | Ours: pushed out of memory | Stock MXFP4, 8-bit cache: tokens/s per person |
|---|---|---|---|---|---|
| 262,144 tokens | 40, stock's limit | 16.3 to 19.7 (estimate) | not measured | not measured | 14.2 to 17.0 (estimate) |
| 262,144 tokens | 100, one shared document | 12.8 | 10.4 s | 0 | does not fit |
| 262,144 tokens | 100, each a different prompt | 11.4 | 57.6 min, all 100 new prompts sent at once | 0 | does not fit |
| 262,144 tokens | 126, one shared document | 10.7 | 13.1 s | 0 | does not fit |
| About a million tokens | 10, stock's limit | 29.3 to 30.6 (estimate) | not measured | not measured | 24.3 to 25.4 (estimate) |
| About a million tokens | 25, one shared document | 15.5 to 16.1 | 13.6 s to 14.6 s | 0 | does not fit |

Rows without "estimate" are measured served runs. At equal people ours is 1.15 to 1.21 times faster for each person.
A new 262,144-token prompt arriving alone reaches its first token in 39.4 s with 100 contexts already loaded, and a
context already in memory answers in 0.7 s (2.4 s at a million tokens). Prompt lengths as the engine counted them:
257,176 to 260,368 tokens (different prompts), 228,022 to 260,336 (shared document) and 1,040,593 to
1,046,946 (about a million). No time to first token was measured or estimated for stock.

### Output tokens per kWh

![Output tokens per kWh of GPU energy: ours measured against the stock estimates](ergo-4x-b300-2026-12-11/charts/tokens-per-kwh.png)

| Contexts | Ours, measured | Stock MXFP4, 8-bit cache, estimate | Stock MXFP4, 16-bit cache, estimate |
|---|---|---|---|
| 262,144 tokens each | 1.13 M tokens per kWh (100 people) | 0.56 M to 0.67 M (40 people) | 0.41 M to 0.47 M (20 people) |
| About a million tokens each | 0.40 M tokens per kWh (25 people) | 0.25 M to 0.26 M (10 people) | 0.17 M (5 people) |

### Energy for a million output tokens

![GPU energy for a million output tokens: ours measured against the stock estimates](ergo-4x-b300-2026-12-11/charts/energy-per-million-tokens.png)

Lower is better:

| Contexts | Ours, measured | Stock MXFP4, 8-bit cache, estimate | Stock MXFP4, 16-bit cache, estimate |
|---|---|---|---|
| 262,144 tokens each | 0.89 kWh | 1.49 to 1.79 kWh | 2.13 to 2.47 kWh |
| About a million tokens each | 2.50 kWh | 3.79 to 3.96 kWh | 5.77 to 5.84 kWh |

Ours against stock, in tokens per kWh:

| Contexts | Against 8-bit cache | Against 16-bit cache |
|---|---|---|
| 262,144 tokens each | 1.68x to 2.01x | 2.40x to 2.78x |
| About a million tokens each | 1.52x to 1.58x | 2.30x to 2.33x |

### Power, temperature and energy of each run

All measured, from the GPU readings taken once a second and the engine's token counters.

![Power, temperature and energy of each run](ergo-4x-b300-2026-12-11/charts/power-temperature-energy-by-run.png)

| Run | Length | Temp max | 4-GPU power, mean | 4-GPU power, peak | GPU energy | Mean GPU use | Tokens per kWh, whole run | Output tokens per kWh, everyone generating |
|---|---|---|---|---|---|---|---|---|
| 11: 100 people, own prompts | 73.0 min | 82 °C | 3,623 W | 4,097 W | 4.41 kWh | 85 % | 5.97 M | 1.13 M (100 people) |
| 2: 126 people, then 32 at a million | 46.2 min | 82 °C | 3,188 W | 4,122 W | 2.46 kWh | 82 % | 3.47 M | 1.27 M (126 people) |
| 12: one person, panel, long prompts | 30.2 min | 81 °C | 3,090 W | 4,124 W | 1.56 kWh | 79 % | 4.43 M | not measured in this run |
| 14: 25 people at a million, own copies | 15.3 min | 81 °C | 2,384 W | 4,124 W | 0.61 kWh | 58 % | 3.45 M | 0.40 M (25 people) |
| 9: 25 people at a million, shared | 14.4 min | 81 °C | 2,451 W | 4,104 W | 0.59 kWh | 62 % | 3.58 M | 0.49 M (25 people) |
| 5: one person, prefix cache off | 13.8 min | 79 °C | 2,218 W | 4,084 W | 0.51 kWh | 60 % | 3.12 M | not measured in this run |
| 10: 100 people, shared document | 8.8 min | 77 °C | 1,623 W | 4,052 W | 0.24 kWh | 43 % | 2.23 M | 1.42 M (100 people) |
| 13: engine reused | 0.9 min | 78 °C | 3,533 W | 4,054 W | 0.05 kWh | 91 % | 4.78 M | not measured in this run |

- Energy: 10.43 kWh of GPU energy across the 8 counted runs.
- Tokens per kWh: with 100 people generating at once, 1,126,112 output tokens per kWh of GPU energy (run 11). Over that whole run, model loading included, 5,965,980 tokens processed per kWh.
- Temperature: never above 82 °C on any GPU in any run.
- Power: each GPU peaked at about 1,070 W; the four together at about 4,120 W.
- GPU memory: up to 270,782 MiB used of 275,040 MiB per GPU.
- Host CPU: about 3 % busy on average in every run; the load is on the GPUs.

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
