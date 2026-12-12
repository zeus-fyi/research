# Telemetry data dictionary

All times are UTC unless a column says otherwise. Files ending `.gz` are gzip-compressed text.

## Per run: `telemetry/runs/run-NN/`

These files are byte-for-byte the files the run sealed (compressed here); their SHA-256 after decompression appear in
`integrity/sealed-listings/run-NN.json`. `windows.csv` gives each run's first and last GPU sample in UTC.

- `gpu-telemetry.csv` (no header, about one row a second per GPU): `t` (monotonic clock, seconds), GPU index,
  utilisation %, memory used MiB, power W, temperature C. `t` maps to UTC by `start.clock_utc` and
  `start.clock_monotonic_s` in `results/run-NN.json`: utc = clock_utc + (t - clock_monotonic_s).
- `host-telemetry.csv` (no header): `t`, CPU busy % since the previous row, RAM used MiB, RAM total MiB.
- `engine-metrics.jsonl`: one object a reading: `t` and the engine's public Prometheus counters and gauges
  (`vllm:...`). `vllm:kv_cache_usage_perc` is the fraction of the conversation-memory pool in use (0 to 1);
  `vllm:num_preemptions_total` counts requests pushed out of memory.
- `fill262k-*-series.csv`, `fill1m-*-series.csv`: the fill phases' gauges by seconds since the pass started:
  requests running, requests waiting, memory pool used (fraction).

## Whole day: `telemetry/day/`

The window of run 1 (an internal measurement, not published) is left out of every day file.

- `gpu.csv`: `nvidia-smi` once a second per GPU, with its own header (UTC timestamps).
- `host.csv`: every 6 s: load averages, memory total and available (bytes), shared memory used (bytes; the model's
  files were held there), count of engine processes.
- `host-raw-1hz.csv`: once a second from the host's `/proc`: CPU busy %, memory total and available (KiB), load,
  pressure-stall averages (10 s) for CPU, memory and I/O.
- `engine-counters.jsonl`: the engine's public counters every few seconds (`vllm:` names; request counts, tokens,
  memory pool use, pushes out of memory, latency sums and counts).
- `engine-processes.csv`: start and stop of each engine process (API server, engine core, one GPU worker per GPU) with
  its process id, and when the engine's API came up and went down. Run 13 used the engine run 12 started: the engine core process 326664 started at 2026-12-11T21:53:53.059Z (run 12) and stopped at 2026-12-11T22:25:17.122Z, after run 13's last sample at 2026-12-11T22:25:15.836Z.
