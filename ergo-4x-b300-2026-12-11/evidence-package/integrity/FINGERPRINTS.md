# What the fingerprints fix

A fingerprint is a SHA-256: it identifies bytes exactly and shows nothing of them. Some of the fingerprints here can be
recomputed from this package; the others are commitments to files that are not shared, so those files can be checked
later against the originals.

| Fingerprint | Where | Recomputable from this package? | How |
|---|---|---|---|
| (a) every file of the package | `integrity/SHA256SUMS` | yes | `shasum -a 256 -c integrity/SHA256SUMS` from the package's top folder |
| (b) sealed-listing entries of the telemetry files in the package | `integrity/sealed-listings/run-NN.json`, entries with a file name | yes | `gunzip -c telemetry/runs/run-NN/<name>.gz \| shasum -a 256` (and `wc -c` for `bytes`) |
| (d1) the 75 files of the served model | `integrity/model-files.tsv` | no: commitment | the files are not shared |
| (d3) the files of a run's listing that are not in the package | `sealed-listings/run-NN.json`, entries named `file-NN` | no: commitment | the files are not shared |
| (d4) each listing's own SHA-256 | `run-seals.tsv`, `listing_sha256` | no: commitment | it covers the original file names, which are withheld |

Details:

- The 75 model files (513,364,783,716 bytes in all; 65 weight files of
  513,326,379,584 bytes, which is the `checkpoint_bytes` of every run) were fingerprinted on the node at
  2026-12-11T21:56:03Z while the engine of run 12 loaded them, and committed to a private repository at
  2026-12-11T21:56:39Z (pushed 2026-12-11T21:56:43Z). File names are replaced by index numbers.
- Each run, when it ended, wrote a listing of its folder (name, size and SHA-256 of each file) and printed the
  listing's SHA-256. Runs 1 to 11 were committed at 2026-12-11T21:56:39Z, runs 12 to 15 at
  2026-12-11T22:52:13Z, after the last run ended. Run 1 was an internal measurement: only its listing's SHA-256
  is given. In `sealed-listings/run-NN.json` a file's name is given only when that file is in this package (the
  telemetry files); every other file is `file-NN`. The listing's SHA-256 covers the original names, which are withheld,
  so it is a commitment that a later audit can open by showing the original listing.
