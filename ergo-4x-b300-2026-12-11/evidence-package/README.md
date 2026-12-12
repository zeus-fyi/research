# Evidence package: test day of 11 December 2026

This package holds results and instrument data only: it describes no method, setting or software of ours.

## What was tested

Amazon's public Ergo model, in our smaller build of its weights, was served on one rented node of
4 x NVIDIA B300 SXM6 AC GPUs (275,040 MiB each) by the open-source
inference engine vLLM, version 0.1.dev26190 (development build), with our add-ons loaded. Users were
simulated by a load generator sending chat requests, most with long prompts (up to 262,144 or 1,048,576 tokens), to
the engine's OpenAI-compatible API, every request with temperature 0. The engine's own public counters, the GPUs (`nvidia-smi`, once a
second) and the host were recorded during the runs.

Runs are named `run-01` to `run-15`. Runs 2, 5, 9, 10, 11, 12, 13 and 14 count. Run 1 was an internal measurement
and is not published. Runs 3, 6, 7, 8 and 15
were starts ended before anything was measured. Run 4 was an earlier 100-user run whose last reading was cut short by
a guard of the test tool (since removed) and is not counted. Every run is listed in `results/all-runs.csv`.

## Claims and where to check them

Each row is a figure printed on the one-page of results. The value shown was read from this package by the build
and checked against the one-page's own record of sources.

| Claim | Value | File | Field or arithmetic |
|---|---|---|---|
| GPUs in the node | 4 | `hardware/hardware.json` | gpus (count) |
| memory of each GPU, MiB | 275,040 | `hardware/hardware.json` | gpus[].memory_total_mib |
| date of the runs (UTC) | 2026-12-11 | `results/run-11.json` | start.clock_utc |
| our model, bytes (513.3 GB) | 513,326,126,104 | `results/run-11.json` | checkpoint_bytes |
| our bits a weight | 3.4172 | `results/model-and-sizes.json` | our_bits_per_weight |
| vendor MXFP4 model, bytes (626.0 GB) | 625,993,710,592 | `results/model-and-sizes.json` | vendor_mxfp4_bytes |
| smaller model (18.0 %) | 0.18 | `results/run-11.json, results/model-and-sizes.json` | 1 - checkpoint_bytes / vendor_mxfp4_bytes |
| fewer bits a weight (19.6 %, about 20 %) | 0.1959 | `results/model-and-sizes.json` | 1 - our_bits_per_weight / vendor_bits_per_weight |
| our weight error, % | 11.9514 | `results/model-and-sizes.json` | our_error_percent |
| vendor MXFP4 weight error, % | 11.9517 | `results/model-and-sizes.json` | vendor_error_percent |
| vendor bits a weight | 4.25 | `results/model-and-sizes.json` | vendor_bits_per_weight |
| files of the served model | 75 | `integrity/model-files.tsv` | rows |
| people served at once, 262,144 tokens each, own prompts (the headline 100) | 100 | `results/run-11.json` | phases.fill-262k.users_stored; one more: phases.one-more-user-262k.finding = held |
| with room for 126: as stated by the run's capacity record | 126 | `results/run-11.json` | memory_pool.room_for_users_stated_by_the_run.262144 |
| 126 users held at once, measured (run 2, prefix cache off, each its own copy in memory) | 126 | `results/run-02.json` | phases.fill-262k.users_stored; phases.fill-262k.cold.peak_kv_usage; phases.fill-262k.cold.preemptions |
| each user's prompt, tokens (257,176 to 260,368) | 257,176 to 260,368 | `results/run-11.json` | phases.fill-262k.user_rows[].prompt_tokens |
| bits a number in conversation memory | 4 | `results/run-11.json, results/model-and-sizes.json` | memory_pool.bytes_per_token x 8 / (layers x kv_heads x head_dim x 2) |
| answer tokens a second, 100 people, own contexts | 1,142.4315 | `results/run-11.json` | phases.fill-262k.stored.decode_tokens_per_s_total |
| conversation memory used, 100 people plus one more | 0.7985 | `results/run-11.json` | max of fill-262k.cold.peak_kv_usage, fill-262k.stored.peak_kv_usage, one-more-user-262k.kv_usage.peak_after_extra |
| people pushed out of memory, run 11 | 0 | `results/run-11.json` | max of fill-262k.cold.preemptions, .stored.preemptions, .checks.preemptions_after, one-more-user-262k.preemptions_after |
| answer tokens a second, 100 people sharing one document | 1,280.1681 | `results/run-10.json` | phases.fill-262k.stored.decode_tokens_per_s_total |
| people pushed out of memory, run 10 | 0 | `results/run-10.json` | as run 11 |
| people at about a million tokens each | 25 | `results/run-09.json` | phases.fill-1m.users_stored |
| answer tokens a second, 25 people at about a million tokens, shared document | 401.7989 | `results/run-09.json` | phases.fill-1m.stored.decode_tokens_per_s_total |
| people pushed out of memory, run 9 | 0 | `results/run-09.json` | as run 11, fill-1m and one-more-user-1m |
| people pushed out of memory, run 12 | 0 | `telemetry/runs/run-12/engine-metrics.jsonl.gz` | max vllm:num_preemptions_total |
| answer tokens a second, 25 people each holding its own copy | 387.6602 | `results/run-14.json` | phases.fill-1m.stored.decode_tokens_per_s_total |
| prompt tokens read a second while loading 100 contexts | 6,889.9068 | `results/run-11.json` | phases.fill-262k.cold.prefill_tokens_per_s |
| every user's context more than 257,000 tokens | 257,176 | `results/run-11.json` | min of phases.fill-262k.user_rows[].prompt_tokens |
| one person alone, answer tokens a second | 76.4212 | `results/run-12.json` | phases.speed.levels[0].decode_tokens_per_s_per_request_median |
| one person alone, 32,768-token context | 75.6955 | `results/run-12.json` | phases.speed.levels[5].decode_tokens_per_s_per_request_median |
| 262,144-token prompt read, seconds | 47.0842 | `results/run-12.json` | phases.repeat-prompt-262k.cold.ttft_s |
| same prompt again, first token, seconds | 0.6933 | `results/run-12.json` | phases.repeat-prompt-262k.repeat.ttft_s |
| tokens already in memory | 261,632 | `results/run-12.json` | phases.repeat-prompt-262k.repeat.cached_prompt_tokens |
| of prompt tokens | 261,654 | `results/run-12.json` | phases.repeat-prompt-262k.repeat.prompt_tokens |
| 1,048,576-token prompt read, seconds | 223.5202 | `results/run-12.json` | phases.repeat-prompt-1m.cold.ttft_s |
| same prompt again, first token, seconds | 2.4754 | `results/run-12.json` | phases.repeat-prompt-1m.repeat.ttft_s |
| tokens already in memory | 1,048,064 | `results/run-12.json` | phases.repeat-prompt-1m.repeat.cached_prompt_tokens |
| of prompt tokens | 1,048,075 | `results/run-12.json` | phases.repeat-prompt-1m.repeat.prompt_tokens |
| 16 questions sent twice: positions compared, all identical | 2,036 | `results/run-12.json` | phases.panel-second-pass.repeatability: compared_positions, same_token_positions, changes, parity.token_exact |
| fresh engine start, seconds to ready | 430.0395 | `results/run-12.json` | start.ready_s |
| engine reused without reloading, seconds to ready | 0 | `results/run-13.json` | start.ready_s and start.engine |
| requests of runs 9 to 12 (all saved on the node; the requests and answers are not published) | 504 | `results/run-09 ... run-12.json` | request_statuses, summed: 28 + 103 + 101 + 272 |
| memory of one conversation at 262,144 tokens, ours, bytes | 4,294,967,296 | `results/model-and-sizes.json` | layers x kv_heads x head_dim x 2 x 4 bits / 8 x 262,144 |
| memory of one conversation at 262,144 tokens, 8-bit cache, bytes | 8,589,934,592 | `results/model-and-sizes.json` | layers x kv_heads x head_dim x 2 x 8 bits / 8 x 262,144 |
| memory of one conversation at 262,144 tokens, 16-bit cache, bytes | 17,179,869,184 | `results/model-and-sizes.json` | layers x kv_heads x head_dim x 2 x 16 bits / 8 x 262,144 |
| memory of one conversation at 1,048,576 tokens, ours, bytes | 17,179,869,184 | `results/model-and-sizes.json` | layers x kv_heads x head_dim x 2 x 4 bits / 8 x 1,048,576 |
| memory of one conversation at 1,048,576 tokens, 8-bit cache, bytes | 34,359,738,368 | `results/model-and-sizes.json` | layers x kv_heads x head_dim x 2 x 8 bits / 8 x 1,048,576 |
| memory of one conversation at 1,048,576 tokens, 16-bit cache, bytes | 68,719,476,736 | `results/model-and-sizes.json` | layers x kv_heads x head_dim x 2 x 16 bits / 8 x 1,048,576 |

Not checkable from this package: the stock MXFP4 figures on the one-page: 40 people with an
8-bit cache and 20 with a 16-bit cache at 262,144 tokens, 10 and
5 at about a million tokens; its answer tokens a second (567–681,
411–475, 243–254, 165–167); "1.15× to 1.21× faster for
each person"; and "needs 2.5 nodes for the same people: 4 GPUs instead of
10", which divides the measured 100 people by the estimated 40. They are
**estimates**, not measurements: no stock MXFP4 run was made on this node.
The vendor's MXFP4 build (4.25 bits a weight) is public, so anyone can run that side on the same hardware and
measure it.

The weight sizes, bits a weight and the two weight errors in `results/model-and-sizes.json` were measured when the
weights were converted, not in these runs. Both errors use one measure: the relative error of the weights against the
original 16-bit weights. The served model's size in these runs is the `checkpoint_bytes` of every run file, and its
75 files are fixed by SHA-256 in `integrity/model-files.tsv`.

## How to recompute the headlines

- **100 people at once, measured.** Run 11 served 100 people at once, each with its own
  prompt of 257,176 to 260,368 tokens (`results/run-11.json`, `phases.fill-262k.users_stored` and `user_rows`),
  then one more (phases.one-more-user-262k.finding = held). The pool's peak use was 0.7985
  (`kv_usage` figures are fractions; 0.7985 = 79.9 %) and 0 people were pushed out.
- **Room for 126.** The run's capacity record states room for 126 people at 262,144 tokens
  (`memory_pool.room_for_users_stated_by_the_run`), from the engine's pool of 531,456 blocks of
  64 tokens. It was also measured: run 2, with the prefix cache off, so each user's context was its
  own copy in memory, held 126 users at once (126 running) with prompts
  from one shared document of up to 262,144 tokens (28,763,194 prompt tokens in all, 228,279 on
  average), 0.875 of the pool used at the peak and
  0 people pushed out (`results/run-02.json`, `phases.fill-262k`).
- **Answer tokens a second.** `stored.decode_tokens_per_s_total` of the fill phase: the output tokens of all users
  during the pass in which every user was generating, divided by its seconds. The engine's own counter
  `vllm:generation_tokens_total` for the same window is in `telemetry/runs/run-NN/engine-metrics.jsonl.gz`.
- **Prompt read times.** `ttft_s` of each request is the seconds from sending to the first answer token, measured by
  the load generator; per request in the run files (for example `phases.repeat-prompt-262k.cold.ttft_s`).
- **Nothing pushed out.** The highest `vllm:num_preemptions_total` in each counted run's engine counters:
  run-02 0, run-05 0, run-09 0, run-10 0, run-11 0, run-12 0, run-13 0, run-14 0; the run files
  give the same per phase (`preemptions`). Engine exit codes and the count of fatal log lines are under `start`.
- **Identical answers.** Run 12 sent its 16-question panel twice; `phases.panel-second-pass.repeatability` in
  `results/run-12.json` records 2,036 positions
  compared, 2,036 the same and
  0 changes.
- **Size and bits.** 1 - 513,326,126,104 / 625,993,710,592 = 0.1800;
  1 - 3.4172 / 4.25 = 0.1959.
- **Memory of one conversation.** 16 global attention layers x
  8 KV heads x 128 numbers a head x 2 (keys and values) =
  32,768 numbers a token; at 4 bits a number that is
  16,384 bytes a token (8-bit: 32,768; 16-bit: 65,536); times the tokens.

## Read with care

- In run 12 the same long prompt was sent twice (`repeat-prompt-262k`, `repeat-prompt-1m`). The second answer
  first differs from the first answer at token position 49
  (262,144 tokens) and 21 (1,048,576 tokens);
  51 and 52 of
  256 positions are equal (`outputs` in `results/run-12.json`;
  run 13 shows the same for its repeated prompt). The
  claim of identical answers on the one-page refers to the 16-prompt panel, not to these two.
- Run 2's 1,048,576-token fill stopped at its time guard: 31 of its
  requests failed (`phases.fill-1m`, `phases.one-more-user-1m.finding`).
- Statuses `closed` mean the load generator closed a user's request after its readings were taken, by design.

The prompts and the model's answers are not published, for any run.

## What is deliberately absent

How the weights and the conversation memory are made smaller, and how they are read back; the add-ons, their
settings, the engine's launch command and environment, engine logs; the conversion records; the names of the model's
files; the prompts and the model's answers.

## Fingerprints

`integrity/SHA256SUMS` lets anyone check every file here, and the per-run telemetry files can be re-fingerprinted and
compared with the runs' sealed listings. The model's 75 files and the other files of each run are given only as
fingerprints: commitments that fix their content so it can be checked against the originals later.
`integrity/FINGERPRINTS.md` has the table.

## Folders

- `results/`: per counted run, the measured results (`run-NN.json`), one row a run (`all-runs.csv`), the sizes
  (`model-and-sizes.json`).
- `telemetry/`: GPU, host and engine-counter series; see `telemetry/DATA-DICTIONARY.md`.
- `hardware/hardware.json`: GPUs, CPU, memory, OS, engine version, rental price and hours.
- `integrity/`: `SHA256SUMS` of every file here, the fingerprints of each run's sealed files, the model files' fingerprints
  and `FINGERPRINTS.md`, what they fix.

Rental: 42.578125 USD an hour for the node; 7.1093 hours from its start at
2026-12-11T15:44:45Z to the provider's last record (price x hours = 302.7 USD,
before network charges).
