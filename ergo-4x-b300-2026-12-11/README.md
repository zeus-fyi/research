# Ergo on one node of 4 NVIDIA B300 GPUs, 11 December 2026

Proprietary run data, published for public inspection as proof of technology only.

## What was run

Amazon's public Ergo model, in our build of it, served on one rented node of 4 NVIDIA B300 GPUs (275,040 MiB each)
by an open-source inference engine with our add-ons. Our build stores the model's weights at 3.42 bits a weight
(513.3 GB) and each conversation's memory at 4.0 bits a number.

The tests, all on 11 December 2026 (UTC):

- 100 people at once, each with a conversation of its own of 257,176 to 260,368 tokens;
- 100 people at once reading one shared document;
- 25 people at once with about a million tokens each, sharing one document and then each holding its own copy;
- one person alone: answer speed, the same 16 prompts sent twice, one 262,144-token prompt and one
  1,048,576-token prompt, each sent a second time;
- the engine reused for a second run without reloading the model.

## Results

| | Measured |
|---|---|
| People served at once on the node, each with its own conversation of more than 257,000 tokens | 100, with room for 126 |
| Answer tokens a second, those 100 people together | 1,142 |
| Answer tokens a second, 100 people sharing one document | 1,280 |
| Answer tokens a second, 25 people with about a million tokens each | 388 (own copies), 402 (shared) |
| One person alone | 76.4 tokens a second |
| A 262,144-token prompt: first token, then first token when sent again | 47.1 s, then 0.69 s |
| A 1,048,576-token prompt: first token, then first token when sent again | 223.5 s, then 2.48 s |
| People pushed out of memory | 0 |
| The same 16 prompts sent twice | identical answers, 2,036 of 2,036 token positions |
| Model size against the vendor's MXFP4 release (4.25 bits a weight) | 513.3 GB against 626.0 GB |
| Weight error against the original 16-bit model | 11.9514 % ours, 11.9517 % stock MXFP4 |

Figures for the vendor's MXFP4 build on the same node (40 people, its tokens a second) are our estimates, marked
"estimate" wherever they appear. The vendor's build is public, so anyone can run it and benchmark it.

## People, speed and time to first token

Tokens a second for each person with everyone generating at once, and the time to the first token, on the same node
of 4 GPUs.

![Speed and time to first token, at stock's limit and beyond](charts/speed-per-person.png)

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

Where to check the measured rows, in `evidence-package/results/run-NN.json` (runs 10, 11, 2, 14 and 9): tokens a
second for each person is `phases.fill-262k.stored.decode_tokens_per_s_per_user.p50` (`fill-1m` for a million); the
first token for 95 % of people is `phases.fill-262k.cold.ttft_s.p95`; people pushed out is `preemptions` in the same
phase; prompt lengths are `user_rows[].prompt_tokens`. The rows at stock's limit are estimates for both builds, from
decode timings measured for both on the same GPU type: no run was made at 40 or 10 people, and no stock run was made
on this node.

## Power, temperature and energy

Read from the GPU telemetry of each run (`evidence-package/telemetry/runs/run-NN/gpu-telemetry.csv.gz`: each of the
4 GPUs once a second).

![Power, temperature and energy of each run](charts/power-temperature-energy-by-run.png)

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

How each figure is computed: length is the last sample time minus the first; power of the 4 GPUs is the sum of the
four power readings of one second; energy is each GPU's power integrated over time between consecutive samples
(trapezoid), summed over the 4 GPUs, so it covers the GPUs only, not the CPUs or cooling; GPU use is the mean of the
utilisation column; host CPU is the mean of the CPU column of `host-telemetry.csv.gz`.

Tokens per kWh use the engine's own counters in `engine-metrics.jsonl.gz` of the same run folder. Whole run: the
prompt tokens the engine computed (`vllm:prompt_tokens_total` minus `vllm:prompt_tokens_cached_total`) plus the tokens
it generated (`vllm:generation_tokens_total`), from the first counter reading to the last, divided by the run's GPU
energy, which includes loading the model. Everyone generating: the pass in which every user was generating at once has
a published length (`stages`, stage `stored`, in `results/run-NN.json`); the figure is the generated tokens in the
window of that length with the most generated tokens, divided by the GPU energy of the same window. A "M" is a
million. The single-user runs have no such pass.

### Tokens per kWh against the stock estimate

Output tokens per kWh of GPU energy with every user generating at once, on the same node of 4 GPUs.

![Output tokens per kWh of GPU energy: ours measured against the stock estimates](charts/tokens-per-kwh.png)

| Contexts | Ours, measured | Stock MXFP4, 8-bit cache, estimate | Stock MXFP4, 16-bit cache, estimate |
|---|---|---|---|
| 262,144 tokens each | 1.13 M (100 people) | 0.56 M to 0.67 M (40 people) | 0.41 M to 0.47 M (20 people) |
| About a million tokens each | 0.40 M (25 people) | 0.25 M to 0.26 M (10 people) | 0.17 M (5 people) |
| Ours against stock | | 1.68x to 2.01x, and 1.52x to 1.58x at a million | 2.40x to 2.78x, and 2.30x to 2.33x at a million |

The same comparison as energy for a million output tokens (lower is better):

![GPU energy for a million output tokens: ours measured against the stock estimates](charts/energy-per-million-tokens.png)

| Contexts | Ours, measured | Stock MXFP4, 8-bit cache, estimate | Stock MXFP4, 16-bit cache, estimate |
|---|---|---|---|
| 262,144 tokens each | 0.89 kWh (100 people) | 1.49 to 1.79 kWh (40 people) | 2.13 to 2.47 kWh (20 people) |
| About a million tokens each | 2.50 kWh (25 people) | 3.79 to 3.96 kWh (10 people) | 5.77 to 5.84 kWh (5 people) |

Ours is measured (runs 11 and 14). Stock is our estimate: its estimated tokens a second on this node (567 to 681
with 40 people and 411 to 475 with 20 at 262,144 tokens; 243 to 254 with 10 and 165 to 167 with 5 at about a
million), taken at the GPU power we measured in the same test (3,648 W and 3,467 W). No stock run was made on this
node. The vendor's build is public, so anyone can run it and measure it.

## Folders

| Folder | What it holds |
|---|---|
| [`one-page/`](one-page/) | The results on one page: `onepager.pdf` and the same page as a picture, `onepager.png`. |
| [`video/`](video/) | `ergo-demo-60s.mp4`: the results in 60 seconds, with the recorded 100-person and 25-person runs shown sped up. |
| [`charts/`](charts/) | `speed-per-person.png`, `tokens-per-kwh.png` and `energy-per-million-tokens.png`: the comparison charts, ours against the stock estimates. `power-temperature-energy-by-run.png`: each run's measured power, temperature and energy. |
| [`evidence-package/`](evidence-package/) | The data behind every figure. Its own `README.md` lists each claim with the file and field that proves it. |

Inside `evidence-package/`:

| Folder | What it holds |
|---|---|
| `results/` | One file a run with its measured results, one table of all runs, and the model's sizes. |
| `telemetry/` | The GPUs once a second (use, memory, power, temperature), the host, and the engine's own counters, for the whole day and per run. `DATA-DICTIONARY.md` explains each column. |
| `hardware/` | The node: GPUs, CPU, memory, operating system, engine version, rental price and hours. |
| `integrity/` | SHA-256 fingerprints: of every file in the package, of each run's sealed records, and of the 75 files of the served model. |

## How to check a figure

1. Find the figure in the table of claims in `evidence-package/README.md`; it names a file and a field.
2. Open that file and read the field, or recompute the figure from the telemetry as that README describes.
3. Check that the files are the published ones: `cd evidence-package && shasum -a 256 -c integrity/SHA256SUMS`.

## What is not here

How the technology works, the model's files, the engine's settings and logs, and the prompts and the model's
answers. The package gives fingerprints for the model's files and for each run's sealed records, so they can be
checked later against the originals.
