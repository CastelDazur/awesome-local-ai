# Getting Started with Local AI

Run an AI model on your own computer, from install to a working API. No cloud account needed.

## Before you start

- 8 GB of RAM is the minimum, 16 GB or more is comfortable.
- A graphics card helps a lot but is not required. Without one, stick to the small models below.
- NVIDIA users: install a current [driver](https://www.nvidia.com/drivers). You do not need the full CUDA toolkit for Ollama.
- Keep 10 to 50 GB of disk space free for models.

## Step 1: Install Ollama

[Ollama](https://github.com/ollama/ollama) is the shortest way to a running model.

**Linux / WSL:**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**macOS and Windows:** download the app from [ollama.com/download](https://ollama.com/download).

## Step 2: Run your first model

```bash
ollama run qwen3.5:4b
```

This downloads 3.3 GB once and opens a chat. Type a message and press Enter. Type `/bye` to leave.

## Step 3: Pick a model that fits

The size is the download. The whole file should fit in your graphics memory (VRAM) with about 3 GB to spare. If it does not fit, Ollama puts part of it on the CPU and it gets much slower.

| Command | Download | Card it suits |
|---|---|---|
| `ollama run qwen3.5:2b` | 2.7 GB | 6 GB, or no card |
| `ollama run qwen3.5:4b` | 3.3 GB | 8 GB |
| `ollama run qwen3.5:9b` | 6.6 GB | 12 GB |
| `ollama run gemma4:12b` | 8.0 GB | 12 GB |
| `ollama run gpt-oss:20b` | 13.8 GB | 16 GB (tight) or 24 GB |
| `ollama run qwen3.8:27b` | 17.7 GB | 24 GB |
| `ollama run qwen3-coder:30b` | 18.6 GB | 24 GB |

Sizes were read from the Ollama registry on 27 December 2026. For the arithmetic behind the last column, see [VRAM Requirements](vram-requirements.md). All models: [ollama.com/library](https://ollama.com/library).

## Step 4: Add a chat window

[Open WebUI](https://github.com/open-webui/open-webui) gives you a chat page in the browser.

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
```

Open http://localhost:3000, create an account (it is stored on your machine) and choose a model.

No Docker? [Jan](https://github.com/janhq/jan) is an open-source desktop app that does the same job.

## Step 5: Use it from your code

Ollama has an OpenAI-compatible API at `http://localhost:11434/v1`:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="unused")
response = client.chat.completions.create(
    model="qwen3.5:4b",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

## If something goes wrong

- **It is slow.** Run `ollama ps`. If it shows part of the model on the CPU, choose a smaller model or a shorter context.
- **Out of memory.** Close other programs that use the graphics card, then try a smaller model.
- **The card is not used.** On NVIDIA, check that `nvidia-smi` works. If it does not, reinstall the driver.
- **"File does not exist" when you run a model.** The tag is wrong. Copy it from the model's page on ollama.com.

## Where to go next

| You want to | Look at |
|---|---|
| Choose something other than Ollama | [Choosing an Inference Engine](choosing-inference-engine.md) |
| Know what fits on your card | [VRAM Requirements](vram-requirements.md) |
| Chat with your documents | [Privacy-First Tools](../README.md#privacy-first-tools) and [RAG & Knowledge](../README.md#rag--knowledge) |
| Get code completion in VS Code | [Continue](https://github.com/continuedev/continue) |
| Turn speech into text | [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper) |
| Generate images | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) |

---

*Part of [Awesome Local AI](https://github.com/CastelDazur/awesome-local-ai), a list of tools for running AI on your own hardware. Corrections are welcome as an issue or PR.*
