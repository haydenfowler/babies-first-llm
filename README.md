# babies-first-llm

Building a GPT from scratch to understand how these things actually work under the hood — not using any ML frameworks beyond PyTorch.

Trained on Shakespeare. Generates Shakespeare. It's not going to replace GPT-4, but it will (hopefully) produce something vaguely coherent.

This is a personal learning project worked through alongside [this workshop](https://github.com/angelos-p/llm-from-scratch), which itself is inspired by Andrej Karpathy's [nanoGPT](https://github.com/karpathy/nanoGPT).

## What's Being Built

A small transformer-based language model (~10M parameters) trained from scratch:

- **Tokenizer** — character-level encoding of the input text
- **Model** — embeddings, multi-head self-attention, feed-forward layers, the works
- **Training loop** — loss, backprop, AdamW, learning rate scheduling
- **Text generation** — autoregressive sampling from the trained model

## Setup

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
# Install uv (if you don't have it)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Clone and install dependencies
git clone https://github.com/haydenfowler/babies-first-llm.git
cd babies-first-llm
uv sync
```

### Train

```bash
uv run python train.py
```

### Generate text

```bash
uv run python generate.py
```

Training automatically uses Apple Silicon (MPS), NVIDIA (CUDA), or CPU — whichever is available.

## References

- [llm-from-scratch workshop](https://github.com/angelos-p/llm-from-scratch) — the guide this project follows
- [nanoGPT](https://github.com/karpathy/nanoGPT) — Karpathy's minimal GPT implementation
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — the original transformer paper
