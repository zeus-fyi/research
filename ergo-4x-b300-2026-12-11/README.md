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

## Folders

| Folder | What it holds |
|---|---|
| [`one-page/`](one-page/) | The results on one page: `onepager.pdf` and the same page as a picture, `onepager.png`. |
| [`video/`](video/) | `ergo-demo-60s.mp4`: the results in 60 seconds, with the recorded 100-person and 25-person runs shown sped up. |

## What is not here

How the technology works, the model's files, the engine's settings and logs, and the prompts and the model's
answers.
