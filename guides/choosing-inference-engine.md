# Choosing an Inference Engine

The choice depends mostly on two things: your hardware, and whether one person or many will use the model.

## Quick decision table

| Your situation | Start with | Why |
|---|---|---|
| New to this | [Ollama](https://github.com/ollama/ollama) | One command to install, one to run a model |
| One user, full control | [llama.cpp](https://github.com/ggml-org/llama.cpp) | Runs on nearly any hardware, and can split a model between GPU and RAM |
| Apple Silicon Mac | [MLX LM](https://github.com/ml-explore/mlx-lm) | Built on Apple's own framework, uses unified memory |
| One user, model fits fully on the GPU | [ExLlamaV3](https://github.com/turboderp-org/exllamav3) | EXL3 files come in many sizes, so you can fill your VRAM closely |
| Many users at once | [vLLM](https://github.com/vllm-project/vllm) | Batches requests and shares memory between them |
| Many requests with the same beginning | [SGLang](https://github.com/sgl-project/sglang) | Reuses the shared part of the prompt from cache |
| Intel GPU | [llama.cpp](https://github.com/ggml-org/llama.cpp) | SYCL and Vulkan backends. Intel archived its own IPEX-LLM in 2026 |
| Text, speech and images behind one API | [LocalAI](https://github.com/mudler/LocalAI) | One OpenAI-compatible server over many backends |
| Send a model to someone as one file | [llamafile](https://github.com/mozilla-ai/llamafile) | A single executable, nothing to install |

## Decision flowchart

```
Will several people use it at the same time?
├── Yes → vLLM or SGLang
└── No
    ├── Mac with Apple Silicon → MLX LM or llama.cpp
    ├── Model is bigger than your VRAM → llama.cpp
    ├── NVIDIA or AMD, model fits → llama.cpp or ExLlamaV3
    └── Not sure → Ollama
```

## Which model files each engine takes

Look for the right format before you download 20 GB.

| Engine | Download this |
|---|---|
| llama.cpp, Ollama | GGUF |
| ExLlamaV3 | EXL3 |
| MLX LM | MLX, for example from [mlx-community](https://huggingface.co/mlx-community) |
| vLLM | Original Hugging Face weights, or GPTQ, AWQ and compressed-tensors quants |
| SGLang | Original Hugging Face weights, or quantized checkpoints it supports |

vLLM can also load GGUF, but only with a [separate plugin](https://github.com/vllm-project/vllm-gguf-plugin), and its docs call that support highly experimental.

## How they use memory

- **llama.cpp and Ollama** reserve memory for the model and the context when the model loads. A longer context costs more from the start.
- **vLLM and SGLang** take most of the free VRAM when they start and use it as a cache for requests. A nearly full card is normal there.

## Speed

We do not publish a speed ranking of engines, because we have not measured them side by side on the same model. Results change with the model, the quantization, the context length and the build.

What we did measure on an RTX 5090, all with llama.cpp:

- [KV cache q8_0 vs q4_0](field-notes-kv-cache.md): q8_0 was 65% faster at long context.
- [MTP drafting](field-notes-mtp-head-second-look.md): 66 to 117 tokens/s on a 27B model.
- [A 125B MoE on one card](field-notes-moe-expert-cache.md): 19 to 58 tokens/s with an expert cache.

For results from other people's cards, see [Hardware Guides](../README.md#hardware-guides).

## Commands to start each one

**Ollama**

```bash
ollama run qwen3.5:4b
```

**llama.cpp** (install options are at [llama.app](https://llama.app))

```bash
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

**MLX LM**

```bash
pip install mlx-lm
mlx_lm.chat
```

**vLLM**

```bash
pip install vllm
vllm serve Qwen/Qwen3-0.6B
```

**ExLlamaV3**, through its official server [TabbyAPI](https://github.com/theroyallab/tabbyAPI)

```bash
git clone https://github.com/theroyallab/tabbyAPI
cd tabbyAPI
./start.sh download turboderp/LFM2.5-8B-A1B-exl3 --revision 4.10bpw
./start.sh --model-name LFM2.5-8B-A1B-exl3
```

These commands follow each project's own documentation as of 27 December 2026. The model names are small examples to test your setup.

---

*Part of [Awesome Local AI](https://github.com/CastelDazur/awesome-local-ai), a list of tools for running AI on your own hardware. Corrections are welcome as an issue or PR.*
