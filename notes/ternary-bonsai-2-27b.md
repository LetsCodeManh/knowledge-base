---
title: "Ternary Bonsai 2 27B"
type: explainer
line: "A 27-billion-parameter model squeezed to about 1.7 bits per weight, so it fits in about 6 GB and runs on a laptop."
topic: "AI models"
tags: [model, quantization, local-model, prism-ml, ternary]
aliases: ["Bonsai 2 27B", "Ternary Bonsai", "Bonsai 27B"]
related: []
updated: 2026-11-12
---

# Ternary Bonsai 2 27B

_A 27-billion-parameter model squeezed to about 1.7 bits per weight, so it fits in about 6 GB and runs on a laptop._

Ternary Bonsai 2 27B is a compressed copy of Qwen3.8-27B made by Prism ML. Each weight is stored as -1, 0 or +1, which shrinks the language model from about 54 GB to about 5.9 GB ([Prism ML, Highlights](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Highlights)).

## How the squeeze works

A weight is one of the model's numbers. Here each is one of three values, with one shared 16-bit scale for every group of 128 weights. Three values carry about 1.585 bits. With the scales, the format costs about 1.71 bits per weight ([Prism ML, Weight Representation: Ternary g128](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Weight%20Representation%3A%20Ternary%20g128)). The card also quotes 1.72 for the whole model ([Prism ML, Model Overview](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Model%20Overview)). This is an extreme case of [Quantization](quantization.md).

## What Prism ML claims

It says the model keeps 98.2% of the full-size model's score, an average of 84.78 over 14 thinking-mode tests ([Prism ML, Highlights](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Highlights)). Tool calling scores 74.92, against 76.74 at full size. Knowledge and reasoning drop further, from 85.55 to 79.86 ([Prism ML, By Skill Category](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=By%20Skill%20Category)). Prism ML says the gap is concentrated in the most demanding categories ([Prism ML, Limitations](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Limitations)). These are the maker's own figures.

A hosting page for a model it calls Ternary Bonsai 27B says it keeps 95% of full-precision quality across 15 tests ([Together AI, Ternary Bonsai 27B](https://www.together.ai/models/prism-ml-ternary-bonsai-27b#:~:text=Ternary%20Bonsai%2027B)). It says that build is based on Qwen3.6 27B ([Together AI, About model](https://www.together.ai/models/prism-ml-ternary-bonsai-27b#:~:text=About%20model)). So its figures do not carry over.

## What you need

The ternary files need Prism ML's fork of llama.cpp, a program that runs models locally. Stock llama.cpp rejects them as unknown types ([Prism ML, Which llama.cpp runs which file](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Which%20llama.cpp%20runs%20which%20file)). A third file, Q2_0, runs on stock llama.cpp release b11556 or newer. It is a little bigger, at 7.63 GB ([Prism ML, Memory Requirement](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Memory%20Requirement)).

The licence is Apache 2.0, and the context length is 262K tokens ([Prism ML, Model Overview](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Model%20Overview)). The card reports about 47 tokens a second on an Apple M5 Max laptop ([Prism ML, Bonsai 2 27B — GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Bonsai%202%2027B%20%E2%80%94%20GGUF)). See Local model for why that matters.

Older stock llama.cpp loads the Q2_0 file without a warning and writes garbage ([Prism ML, Which llama.cpp runs which file](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Which%20llama.cpp%20runs%20which%20file)).

## Sources

- [prism-ml/Ternary-Bonsai-2-27B-gguf · Hugging Face](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf), Prism ML, 2026-11-12
- [Ternary Bonsai 27B API: Pricing, Benchmarks & Docs | Together AI](https://www.together.ai/models/prism-ml-ternary-bonsai-27b), Together AI, 2026-11-12
