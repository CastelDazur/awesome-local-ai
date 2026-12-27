# Field notes: when a VRAM check says "fits" and is wrong

Checking free VRAM before loading a model is cheap and worth doing. It can still give the wrong answer. Here are two ways it did for us, and what we check now.

## 1. "CPU-only" vision model that still used the GPU

We started a small vision-language model in llama.cpp with `-ngl 0`, meaning to keep it off the RTX 5090. The card was nearly full at the time (32.0 of 32.6 GB in use by another job).

`-ngl 0` moves only the language model layers to the CPU. The vision projector, the `--mmproj` file, is still offloaded to the GPU by default. The server loaded fine. The failure came later, on the first image: llama.cpp logged a CUDA allocation assert (`GGML_ASSERT(stat == cudaSuccess)`) and shortly after Windows stopped with a blue screen (`PFN_LIST_CORRUPT`). We treat the allocation on a full card as the trigger. We did not prove it from the crash dump.

What keeps it off the GPU, measured with `nvidia-smi` on our Windows machine:

| Setting | GPU memory during the first image |
|---|---|
| `-ngl 0` only | projector on the GPU |
| `-ngl 0 --no-mmproj-offload`, `CUDA_VISIBLE_DEVICES=""` | still +580 MiB: an empty value did not hide the card |
| `-ngl 0 --no-mmproj-offload`, `CUDA_VISIBLE_DEVICES=-1` | no change from baseline, process not listed |

So: `--no-mmproj-offload` plus a device index that does not exist. Then check `nvidia-smi --query-compute-apps=pid,used_memory --format=csv` before start, after start and **during the first image**, because loading is not where it broke.

## 2. Two cards, one sum

With two cards that have 6 and 10 GB free, a check that adds them up reports 16 GB and says a 12 GB model fits. It fits on neither card unless the runtime splits it. Our own tool, [gpu-memory-guard](https://github.com/CastelDazur/gpu-memory-guard), did exactly this until 0.2.0, which added `--per-gpu`: compare the model with the single card that has the most free memory.

```bash
pip install -U gpu-memory-guard
gpu-guard --model-size 12 --buffer 1 --per-gpu
```

Our workstation has one NVIDIA card, so the numbers above are an example, not a measurement. The tests cover it with mocked cards.

## What we check now

- **Free now is not peak later.** Size for the peak: weights, the mmproj file, KV cache at your real context length, and runtime overhead. Then add a buffer.
- **Flags describe intent, `nvidia-smi` describes reality.** After any "CPU-only" change, confirm the process is not on the GPU.
- **Test the first real request, not only the load.** The vision model loaded fine and failed on its first image.
- **Do not start a GPU-capable process on a full card,** even one you believe is CPU-only.

---

*Part of [Awesome Local AI](https://github.com/CastelDazur/awesome-local-ai), a list of tools for running AI on your own hardware. Corrections are welcome as an issue or PR.*
