# Field notes: MTP drafting, second look (+77% on a fine-tuned 27B)

In September we measured no worthwhile gain from MTP drafting on our Qwen3.8-based 27B and turned it off. In December we tried again with the head exported as a separate draft file. Generation went from 66 to 117 tokens/s, and scores on 200 benchmark tasks stayed the same. A q4 copy of the head was faster than the f16 one.

**Measured on:** RTX 5090 32 GB, Windows 11, llama.cpp b10717 (31 August 2026), our fine-tune of Qwen3.8-27B at Q5_K_M, q8_0 KV cache, 96K context unless stated. Prompts in Russian, French, code, JSON and one long input. 2 December 2026. One machine.

## What changed

The MTP head comes from the **base** model's checkpoint, not from our fine-tune. `convert_hf_to_gguf.py --mtp` writes it out as its own small GGUF, which llama.cpp loads as a draft model:

```bash
llama-server -m finetune-q5_k_m.gguf \
  -md mtp-head-q4_k_m.gguf --spec-type draft-mtp --spec-draft-n-max 2
```

The head never saw our fine-tuning data. It still guessed right about three times in four (73% of drafted tokens accepted at n-max 2).

We did not isolate why September showed no gain. We have the result, not the cause.

## Head precision and draft length

| Head | Draft length | Tokens/s | Accepted | VRAM, GB |
|---|---|---|---|---|
| none | | 66.7 | | 22.6 |
| f16 (5.7 GB) | 2 | 104.2 | 74% | 27.0 |
| q8 (3.0 GB) | 2 | 110.2 | 71% | 25.4 |
| **q4_k_m (1.9 GB)** | **2** | **117.1** | **73%** | **24.9** |
| q4_k_m | 3 | 116.1 | 61% | 25.0 |
| q4_k_m | 4 | 118.2 | 52% | 25.2 |

- Quantizing the head did not hurt acceptance, and the smaller head is faster: each draft step is cheaper.
- Draft length 2, 3 or 4 gave about the same average speed. Longer drafts are wasted more often. We kept 2, which was also best on Russian text.
- No gain from adding `--spec-type ngram-mod` on top, `-ub 2048`, or `GGML_CUDA_GRAPH_OPT=1`.
- Reading a long prompt got a bit slower with drafting (about 14% with the f16 head). Generation is where it pays.

## Did quality change?

Drafting is supposed to give the same output as running without it. In practice batched verification changes the order of floating-point operations, so text can take a different path. We re-ran the same 200 tasks we use as our regression baseline, at temperature 0:

| | No head | q4 head, n-max 2, 192K context |
|---|---|---|
| IFEval prompt strict / loose | 0.869 / 0.900 | 0.862 / 0.885 |
| IFEval instruction strict / loose | 0.911 / 0.931 | 0.901 / 0.921 |
| HumanEval pass@1 | 0.900 (63/70) | 0.929 (65/70) |
| Tasks passed, of 200 | 176 | 177 |
| Wall time for all 200 | 3820 s | 2047 s |

7 tasks of 200 changed result: 3 worse, 4 better. About 15% of answers matched the old ones word for word; the rest differ in wording at the same quality. We read this as no change, from one run.

## Context with the head loaded

The VRAM the head saves went into a longer context window. With the q4 head, a 192K window filled with 186K tokens used 29.3 GB, leaving 3.3 GB free. Generation slows as the window fills (about 55 tokens/s near the end, measured with the f16 head) because of the full-attention layers, not because of the window size itself. A 262K window did not fit even with a q8 head: about 1.9 GB spilled into shared system memory and reading a long prompt became 3.6 times slower.

## What we would tell someone trying this

- **Re-measure when the setup changes.** A "no gain" result from three months ago was wrong for our current setup.
- **Try the head as a separate draft file** if the one inside your model file does nothing.
- **Try a quantized head.** On our card q4 beat f16 on speed and VRAM with the same acceptance.
- **Check quality with a fixed task set, not by reading a few answers.** Drafting changes the text even when it does not change the score.

Earlier note on the same feature: [MTP speculative decoding in llama.cpp](field-notes-mtp-speculative-decoding.md).

---

*Part of [Awesome Local AI](https://github.com/CastelDazur/awesome-local-ai), a list of tools for running AI on your own hardware. Corrections are welcome as an issue or PR.*
