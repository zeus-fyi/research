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

## Power, temperature and energy

Read from the GPU telemetry of each run (`evidence-package/telemetry/runs/run-NN/gpu-telemetry.csv.gz`: each of the
4 GPUs once a second).

| Run | Length | Temp max | 4-GPU power, mean | 4-GPU power, peak | GPU energy | Mean GPU use |
|---|---|---|---|---|---|---|
| 11: 100 people, own prompts | 73.0 min | 82 °C | 3,623 W | 4,097 W | 4.41 kWh | 85 % |
| 2: 126 people, then 32 at a million | 46.2 min | 82 °C | 3,188 W | 4,122 W | 2.46 kWh | 82 % |
| 12: one person, panel, long prompts | 30.2 min | 81 °C | 3,090 W | 4,124 W | 1.56 kWh | 79 % |
| 14: 25 people at a million, own copies | 15.3 min | 81 °C | 2,384 W | 4,124 W | 0.61 kWh | 58 % |
| 9: 25 people at a million, shared | 14.4 min | 81 °C | 2,451 W | 4,104 W | 0.59 kWh | 62 % |
| 5: one person, prefix cache off | 13.8 min | 79 °C | 2,218 W | 4,084 W | 0.51 kWh | 60 % |
| 10: 100 people, shared document | 8.8 min | 77 °C | 1,623 W | 4,052 W | 0.24 kWh | 43 % |
| 13: engine reused | 0.9 min | 78 °C | 3,533 W | 4,054 W | 0.05 kWh | 91 % |

- Energy: 10.43 kWh of GPU energy across the 8 counted runs.
- Temperature: never above 82 °C on any GPU in any run.
- Power: each GPU peaked at about 1,070 W; the four together at about 4,120 W.
- GPU memory: up to 270,782 MiB used of 275,040 MiB per GPU.
- Host CPU: about 3 % busy on average in every run; the load is on the GPUs.

How each figure is computed: length is the last sample time minus the first; power of the 4 GPUs is the sum of the
four power readings of one second; energy is each GPU's power integrated over time between consecutive samples
(trapezoid), summed over the 4 GPUs, so it covers the GPUs only, not the CPUs or cooling; GPU use is the mean of the
utilisation column; host CPU is the mean of the CPU column of `host-telemetry.csv.gz`.

## Folders

| Folder | What it holds |
|---|---|
| [`one-page/`](one-page/) | The results on one page: `onepager.pdf` and the same page as a picture, `onepager.png`. |
| [`video/`](video/) | `ergo-demo-60s.mp4`: the results in 60 seconds, with the recorded 100-person and 25-person runs shown sped up. |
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
