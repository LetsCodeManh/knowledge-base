---
title: "Quantization"
type: explainer
line: "Storing a model's numbers at lower precision, such as 8 or 4 bits, so it needs far less memory and runs faster, for a small loss of accuracy."
topic: "AI models"
tags: [quantization, local-model, inference]
aliases: ["quantize", "quantized model", "INT4", "INT8"]
related: []
updated: 2026-11-12
---

# Quantization

_Storing a model's numbers at lower precision, such as 8 or 4 bits, so it needs far less memory and runs faster, for a small loss of accuracy._

Quantization stores numbers at a lower precision to save space or computation. For an AI model, it shrinks a large model's memory footprint without losing much accuracy ([IBM Technology, 0:00](https://www.youtube.com/watch?v=mmns33BsBcY&t=0s), [0:23](https://www.youtube.com/watch?v=mmns33BsBcY&t=23s)). An IBM presenter explains it with a 70-billion-parameter model ([IBM Technology, 0:57](https://www.youtube.com/watch?v=mmns33BsBcY&t=57s)).

## Why it is needed

A model is a huge set of parameters, small dials set in training. Each one must be stored. Most models store a parameter in 16 bits, two bytes. For 70 billion that is about 140 GB, more memory than many single data-centre GPUs have ([IBM Technology, 0:57](https://www.youtube.com/watch?v=mmns33BsBcY&t=57s), [1:38](https://www.youtube.com/watch?v=mmns33BsBcY&t=98s)).

## How it works

You cannot just cut digits off a number. Cut the wrong bits and you get a different number ([IBM Technology, 2:21](https://www.youtube.com/watch?v=mmns33BsBcY&t=141s)). Instead, each layer of the model is handled on its own. Take the range of values in the layer, scale it onto a smaller range and round. Their toy example maps 0 to 100 onto 0 to 10, so 53 becomes 5.3 and then 5 ([IBM Technology, 2:56](https://www.youtube.com/watch?v=mmns33BsBcY&t=176s)).

## The sizes

The 70-billion model needs 140 GB at 16 bits. At 8 bits (FP8 or INT8) it needs about 70 GB, and at 4 bits (INT4) 35 GB ([IBM Technology, 4:38](https://www.youtube.com/watch?v=mmns33BsBcY&t=278s)).

A model name often shows it: 8 billion parameters at FP8 ([IBM Technology, 4:38](https://www.youtube.com/watch?v=mmns33BsBcY&t=278s)).

## The cost

Less precision means less detail, like a photo going pixelated. At INT8 most models keep their accuracy and get faster. INT4 is a bigger cut with a real risk, but with careful rounding it stays close. The presenter says the loss is tenths of a percent to 1%, and accuracy typically stays above 90% of the original ([IBM Technology, 5:36](https://www.youtube.com/watch?v=mmns33BsBcY&t=336s)).

## How far it can go

One maker stores each weight as -1, 0 or +1, about 1.7 bits. Its 27-billion-parameter model shrinks from about 54 GB to about 5.9 GB ([Prism ML, Highlights](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf#:~:text=Highlights)). See [Ternary Bonsai 2 27B](ternary-bonsai-2-27b.md).

## When you do it

- **After training (PTQ).** Compress a finished model. It is fast and the more common way ([IBM Technology, 6:33](https://www.youtube.com/watch?v=mmns33BsBcY&t=393s)).
- **During training (QAT).** The model learns with the lower precision, so it adjusts. It costs more time and compute but holds up better at INT4 ([IBM Technology, 6:33](https://www.youtube.com/watch?v=mmns33BsBcY&t=393s)).

Why it matters at home: Local model.

## Sources

- [What Is Quantization? How AI Models Get Smaller & Faster](https://www.youtube.com/watch?v=mmns33BsBcY), IBM Technology, 2026-10-29
- [prism-ml/Ternary-Bonsai-2-27B-gguf · Hugging Face](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf), Prism ML, 2026-11-12
