# Field notes: a 125B MoE on one 32 GB GPU

Qwen3.8-Flash-Next has 125B parameters, but only about 6B are active for each token. We ran a 111 GB Q4 file on one RTX 5090 by keeping the experts in system RAM. That gave about 19 tokens/s. Letting llama.cpp cache the busy experts on the GPU raised it to about 58.

We measured speed and memory only. We did not run a quality test, so this note does not say how good the model is.

**Measured on:** RTX 5090 32 GB, Ryzen 9 9950X3D, 192 GB DDR5 at 5800 MT/s, Windows 11. Model: unsloth UD-Q4_K_XL. Context 32K, one user, thinking off. 2 December 2026. One machine.

## Results

Four short prompts per row: Russian, French, code and JSON. The average is the plain mean of the four.

| llama.cpp build | Setup | VRAM, GiB | Tokens/s, range | Average |
|---|---|---|---|---|
| b10717 (August) | CPU only | 0.4 | 4 to 5 | 5 |
| b10717 | all experts in RAM | 8.5 | 8 to 18 | 13 |
| b10717 | experts of 10 layers on the GPU | 23.6 | 7 to 18 | 14 |
| b12728 (November) | all experts in RAM | 8.3 | 18 to 19 | 19 |
| b12728 | 8 GB expert cache | 16.1 | 41 to 48 | 45 |
| b12728 | 16 GB expert cache | 24.0 | 49 to 56 | 53 |
| **b12728** | **20 GB expert cache** | **27.9** | **49 to 66** | **58** |
| b12728 | 16 GB cache + MTP, draft length 2 | 27.6 | 67 to 70 | 69 |

- **The cache matters more than its size.** The first 8 GB took us from 19 to 45 tokens/s. The next 12 GB added about 14 more.
- **Moving whole layers to the GPU barely helped.** It used 15 GB more VRAM for about the same speed on the old build. The cache keeps the experts that are actually used.
- **Sharing cache misses with the CPU was slower** (`--moe-cache-cpu-share 0.5`: 45 against 53).

Our starting point, every expert in RAM, is the slowest sensible setup on the new build. The [pull request that added the cache](https://github.com/ggml-org/llama.cpp/pull/29887) compares it with the default automatic placement on an RTX 5090 and reports 30.8 to 67.8 tokens/s, or 2.2 times faster. That is the fairer number for the gain.

## The command

```bash
llama-server -m Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf \
  -ngl 99 --cpu-moe -lm none --moe-cache-mib 20000 \
  -c 32768 -b 4096 -ub 4096 -t 16 -fa on --jinja
```

- `--cpu-moe` keeps the experts in RAM.
- `--moe-cache-mib` sets the size of the expert cache on the GPU. It needs a build from after 7 October 2026.
- `-lm none` reads the whole model into RAM instead of mapping the file. Loading took about a minute.

## With MTP drafting

MTP lets the model draft a few tokens ahead and then check them. We gave up 4 GB of cache to fit the draft file.

| Draft length | Code, tokens/s | Average of four prompts |
|---|---|---|
| none, 20 GB cache | 56 | 58 |
| 2 | 70 | 69 |
| 3 | 77 | 67 |
| 5 | 82 | 62 |

Longer drafts help code and hurt JSON and prose. We would use 2 for mixed work and 3 for mostly code.

Only the full MTP file (4.1 GB) loaded. The smaller "shared" one failed on both builds.

## Long prompts: raise the batch size

One prompt of 3,201 tokens, 20 GB cache:

| `-ub` | Reading speed, tokens/s |
|---|---|
| 512 | 350 |
| 2048 | 854 |
| 4096 | 1407 |

The prompt was one paragraph repeated 60 times, so real documents may read at a different speed. Generation stayed at 57 to 59 tokens/s.

## What it needs from the rest of the machine

- **RAM.** The process held about 78 GB, and Windows had set aside about 110 GB for it. We have 192 GB and did not test a 128 GB machine.
- **The GPU was not the limit.** It drew at most 245 W of its 550 W limit in our readings.
- **Little VRAM is left.** With a 20 GB cache you cannot run another model next to it. A longer context also needs a smaller cache.

## What we did not check

- Answer quality, or how much Q4 costs it.
- Contexts longer than 32K.
- Several users at once.
- Repeat runs: most rows are one run. The JSON answers were only 39 to 95 tokens long, so those speeds are the noisiest.

Check the license before commercial use: the [Qwen Community License 1.0](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE) asks some businesses, such as those selling model access, for a separate agreement.

## What we would tell someone trying this

- **Update llama.cpp first.** The new build and an 8 GB cache did more than anything else we changed.
- **Start with an 8 GB cache**, then grow it if you have VRAM to spare.
- **Set `-ub 4096`** if your prompts are long.
- **Count RAM, not only VRAM.** That is where most of this model lives.

Related: [MTP drafting, second look](field-notes-mtp-head-second-look.md) and [VRAM requirements](vram-requirements.md).

---

*Part of [Awesome Local AI](https://github.com/CastelDazur/awesome-local-ai), a list of tools for running AI on your own hardware. Corrections are welcome as an issue or PR.*
