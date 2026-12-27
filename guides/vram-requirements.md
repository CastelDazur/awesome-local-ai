# VRAM Requirements for Local AI Models

How to tell whether a model fits on your graphics card, and what to do when it does not.

## The short answer

```
VRAM needed ≈ size of the model file + context + about 1 GB
```

The model file is the number to trust. Look at its size on Hugging Face or Ollama before you download. For most cards, leave about 3 GB free on top of the file.

## File size by quantization

Quantization stores the model with fewer bits. Smaller files need less memory and lose some quality.

| Format | Bits per weight | 8B model | 70B model |
|---|---|---|---|
| F16 | 16.0 | 16.1 GB | 141.1 GB |
| Q8_0 | 8.5 | 8.5 GB | 75.0 GB |
| Q6_K | 6.6 | 6.6 GB | 57.9 GB |
| Q5_K_M | 5.7 | 5.7 GB | 49.9 GB |
| **Q4_K_M** | **4.9** | **4.9 GB** | **42.5 GB** |
| IQ4_XS | 4.5 | 4.4 GB | 37.9 GB |
| Q3_K_M | 4.0 | 4.0 GB | 34.3 GB |
| IQ3_M | 3.8 | 3.8 GB | 31.9 GB |
| Q2_K | 3.2 | 3.2 GB | 26.4 GB |

Bits per weight are from the [llama.cpp quantize docs](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md). File sizes are real GGUF files of Llama 3.1 8B and Llama 3.3 70B. "Q4" is closer to 5 bits than to 4, which is why the simple "parameters divided by two" rule comes out too low.

Q4_K_M is a common starting point. If you have room, go up to Q5 or Q6 before you go up in context.

## Context needs memory too

The model keeps notes about everything it has read (the KV cache). Longer context, more memory:

| Context | 8B model | 70B model |
|---|---|---|
| 8K tokens | 1.1 GB | 2.7 GB |
| 32K tokens | 4.3 GB | 10.7 GB |
| 128K tokens | 17.2 GB | 42.9 GB |

These are calculated for Llama 3.1 8B and 3.3 70B with the default 16-bit cache. An 8-bit cache (`--cache-type-k q8_0 --cache-type-v q8_0` in llama.cpp) needs about half. We [measured q8_0 against q4_0](field-notes-kv-cache.md), and q8_0 was the better choice.

Newer models can need much less. Some, such as Qwen3.5 and later, use full attention only in part of their layers.

## What fits on your card

Models at the default Ollama size, with a context of about 8K:

| VRAM | Comfortable | Tight |
|---|---|---|
| 8 GB | qwen3.5:4b (3.3 GB) | llama3.1:8b (4.9 GB) |
| 12 GB | qwen3.5:9b (6.6 GB), gemma4:12b (8.0 GB) | |
| 16 GB | gemma4:12b with longer context | gpt-oss:20b (13.8 GB) |
| 24 GB | qwen3.8:27b (17.7 GB), qwen3-coder:30b (18.6 GB) | gemma4:31b (20.4 GB) |
| 32 GB | the 24 GB models with long context, qwen3.6:35b (22.6 GB) | |
| 48 GB | the 32 GB models at higher quality | llama3.3:70b (42.5 GB) |
| 96 GB | gpt-oss:120b (65.4 GB), qwen3.5:122b (81.4 GB) | |

This is arithmetic from the file sizes, not a test on every card. File sizes were read from the Ollama registry on 27 December 2026. What we have run ourselves is a 27B model at Q5_K_M on a 32 GB card: 22.6 GB in use with a 96K context and an 8-bit cache.

**Macs** share one memory between the system and the GPU, and macOS keeps part of it for itself. Do not plan to fill all of it with a model.

**Two cards** add up only if the engine splits the model between them. Two 24 GB cards can hold a 40 GB model in llama.cpp or vLLM, but no single part of it can be larger than one card.

## Mixture of Experts (MoE) models

A model described as "125B, 6B active" uses only 6B parameters per token, so it can be fast. All 125B still have to be stored somewhere.

The useful trick is to keep the experts in system RAM and only the rest on the GPU. We ran [a 125B MoE on one 32 GB card](field-notes-moe-expert-cache.md) that way at up to 69 tokens/s. It needed about 80 GB of system RAM.

## When it does not fit

1. Shorten the context. This is free and often enough.
2. Use an 8-bit KV cache.
3. Take the next smaller file, for example Q4_K_M instead of Q5_K_M.
4. Close the browser and other programs that use the GPU.
5. Choose a smaller model. A 9B that fits is usually more useful than a 27B that half fits.
6. Put some layers on the CPU (`-ngl` in llama.cpp). It works, but it is much slower.

## Check before you load

- `nvidia-smi` shows how much memory is free right now.
- `ollama ps` shows loaded models and whether part of one is on the CPU.
- [gpu-memory-guard](https://github.com/CastelDazur/gpu-memory-guard) checks free VRAM from a script before a model loads.
- [Hardware Guides](../README.md#hardware-guides) lists calculators and measured results.

A check can still be wrong. [When a VRAM check says "fits"](field-notes-vram-check-lies.md) describes two cases that caught us.

---

*Part of [Awesome Local AI](https://github.com/CastelDazur/awesome-local-ai), a list of tools for running AI on your own hardware. Corrections are welcome as an issue or PR.*
