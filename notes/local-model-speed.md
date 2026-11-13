---
title: "Local model speed"
type: explainer
line: "Two waits decide how fast a local model feels: the wait for the first word, set by the graphics chip, and the writing speed, set by memory bandwidth."
topic: "AI models"
tags: [local, hardware, speed]
aliases: ["time to first token", "tokens per second", "memory bandwidth"]
related: []
updated: 2026-10-26
---

# Local model speed

_Two waits decide how fast a local model feels: the wait for the first word, set by the graphics chip, and the writing speed, set by memory bandwidth._

A local model has two speeds. One is the wait before the first word appears. The other is how fast the words come after that. One creator tested both on two Mac Studios, and each speed turned out to depend on a different part of the machine ([NetworkChuck, 2:42](https://www.youtube.com/watch?v=CbWySQdAM60&t=162s)).

## The wait for the first word

The model reads your whole prompt at once. That is heavy matrix maths that needs a lot of graphics-chip (GPU) power, and the industry calls the wait "time to first [Token](token.md)" ([NetworkChuck, 2:42](https://www.youtube.com/watch?v=CbWySQdAM60&t=162s)). On a 32,000-token essay, the newer M5 Ultra answered in 21.66 seconds and the older M3 Ultra in 82.85 ([NetworkChuck, 2:42](https://www.youtube.com/watch?v=CbWySQdAM60&t=162s)). Both have 80 GPU cores. The creator guesses the gap comes from a neural accelerator the new chip puts in each core ([NetworkChuck, 2:42](https://www.youtube.com/watch?v=CbWySQdAM60&t=162s)).

## The writing speed

The model then writes one token at a time. Each one is easy maths, but the GPU pulls the whole model, about 15 GB here, out of memory for every token ([NetworkChuck, 4:00](https://www.youtube.com/watch?v=CbWySQdAM60&t=240s)). So the limit is memory bandwidth, how fast data moves from memory to the chip ([NetworkChuck, 4:47](https://www.youtube.com/watch?v=CbWySQdAM60&t=287s)). It rose from 819 GB/s to 1.2 TB/s, about 50%, and writing was 1.5 times faster: 43.3 tokens per second against 28.1 ([NetworkChuck, 2:42](https://www.youtube.com/watch?v=CbWySQdAM60&t=162s), [4:47](https://www.youtube.com/watch?v=CbWySQdAM60&t=287s)).

## Model size

A bigger model means more data moved each time. A 14 billion parameter model, about 8 GB, made the gap wider: a 14-second wait against 57, and 1.7 times the writing speed ([NetworkChuck, 6:37](https://www.youtube.com/watch?v=CbWySQdAM60&t=397s)). The creator adds that dense models and mixture-of-experts models give different numbers ([NetworkChuck, 6:37](https://www.youtube.com/watch?v=CbWySQdAM60&t=397s)).

These are one creator's tests on a machine Apple loaned them ([NetworkChuck, 0:46](https://www.youtube.com/watch?v=CbWySQdAM60&t=46s)).

[llmfit](llmfit.md) guesses the writing speed for your own machine from its memory bandwidth ([Better Stack, 2:23](https://www.youtube.com/watch?v=zf8jpD77sKY&t=143s)).

## Sources

- [i got one....and it's FAST!!!](https://www.youtube.com/watch?v=CbWySQdAM60), NetworkChuck, 2026-09-23
- [This Tool Finds the Perfect AI Model for Your Hardware (llmfit)](https://www.youtube.com/watch?v=zf8jpD77sKY), Better Stack, 2026-08-26
