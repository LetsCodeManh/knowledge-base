---
title: "llmfit"
type: explainer
line: "A terminal tool that reads your computer's hardware and ranks which local AI models, at which size, will run on it and how fast."
topic: "AI models"
tags: [local, hardware, cli]
aliases: ["LLM Fit"]
related: []
updated: 2026-10-28
---

# llmfit

_A terminal tool that reads your computer's hardware and ranks which local AI models, at which size, will run on it and how fast._

llmfit is a terminal tool that tells you which AI models will run well on your computer. It reads your graphics chip (GPU), memory and processor, then ranks hundreds of models against them ([Better Stack, 0:39](https://www.youtube.com/watch?v=zf8jpD77sKY&t=39s)).

## The problem it solves

Hugging Face, the main site for sharing models, lists over 3 million of them. One model often comes in several sizes and several quantizations, with no sign of which will run on your machine ([Better Stack, 0:00](https://www.youtube.com/watch?v=zf8jpD77sKY&t=0s)). Quantization stores a model's numbers in fewer bits, so it needs less memory: see Local model.

## How it works

- **One command.** It detects your hardware, even several GPUs, and scores it against the models in its own database ([Better Stack, 1:13](https://www.youtube.com/watch?v=zf8jpD77sKY&t=73s)).
- **A guess at speed and size.** It estimates how many [tokens](token.md) a second each model would write, and the quantization that fits your machine ([Better Stack, 1:13](https://www.youtube.com/watch?v=zf8jpD77sKY&t=73s)).
- **Four scores.** Quality, speed, fit and [context](context-window.md) add up to one score. Their weights change with the job: chat weighs speed more, reasoning weighs quality more ([Better Stack, 2:01](https://www.youtube.com/watch?v=zf8jpD77sKY&t=121s)).
- **Speed from [memory bandwidth](local-model-speed.md).** Each token means reading all the model's weights from memory once. So it sets your card's real memory bandwidth against the model's size ([Better Stack, 2:23](https://www.youtube.com/watch?v=zf8jpD77sKY&t=143s)).

## How well it guessed

One reviewer tried it on several machines, old and new ([Better Stack, 3:30](https://www.youtube.com/watch?v=zf8jpD77sKY&t=210s)).

- On a 2012 Raspberry Pi with 512 MB of memory, it put first a model of almost 400 billion parameters ([Better Stack, 3:40](https://www.youtube.com/watch?v=zf8jpD77sKY&t=220s)). For a small model the reviewer had seen run there at about 0.3 tokens a second, it predicted 241 ([Better Stack, 4:46](https://www.youtube.com/watch?v=zf8jpD77sKY&t=286s)).
- On a 2015 MacBook with 8 GB, it listed small models at 8 bits, at 40 to 170 tokens a second. The reviewer thought that too generous ([Better Stack, 6:15](https://www.youtube.com/watch?v=zf8jpD77sKY&t=375s)).
- On an M2 Max MacBook, its top coding pick matched the reviewer's own experience of that model ([Better Stack, 7:43](https://www.youtube.com/watch?v=zf8jpD77sKY&t=463s)).

The reviewer's view: it is not meant for tiny development boards, but it makes picking a model easier ([Better Stack, 6:00](https://www.youtube.com/watch?v=zf8jpD77sKY&t=360s), [9:52](https://www.youtube.com/watch?v=zf8jpD77sKY&t=592s)).

## Sources

- [This Tool Finds the Perfect AI Model for Your Hardware (llmfit)](https://www.youtube.com/watch?v=zf8jpD77sKY), Better Stack, 2026-08-26
