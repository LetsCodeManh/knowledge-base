---
title: "Magnitude"
type: explainer
line: "A local engine that runs a model on your own computer. It tests settings on your hardware, keeps the fastest, and plugs into coding agents in one click."
topic: "AI models"
tags: [local, inference, agent, claude-code]
aliases: ["Magnitude engine"]
related: []
updated: 2026-10-28
---

# Magnitude

_A local engine that runs a model on your own computer. It tests settings on your hardware, keeps the fastest, and plugs into coding agents in one click._

Magnitude is a local inference engine: a program that runs an AI model on your own computer. A Better Stack short says it tunes itself to your machine and connects to coding agents with one click ([Better Stack, 0:00](https://www.youtube.com/watch?v=Ee6GWfaJkqA&t=0s)).

## It measures your machine

A kernel is a small program that does one piece of the model's maths. The short says Magnitude does not ship the same prebuilt kernels to every machine or guess your hardware. It tries different kernel settings on your machine and keeps the fastest ([Better Stack, 0:00](https://www.youtube.com/watch?v=Ee6GWfaJkqA&t=0s)). Why speed depends on the machine: [Local model speed](local-model-speed.md).

## It connects to agents

Magnitude offers an OpenAI-compatible API and an Anthropic-compatible API on localhost, the address of your own machine ([Better Stack, 0:00](https://www.youtube.com/watch?v=Ee6GWfaJkqA&t=0s)). An API is the door other programs use to talk to it. With one click it connects to [Claude Code](claude-code.md) and other coding agents ([Better Stack, 0:00](https://www.youtube.com/watch?v=Ee6GWfaJkqA&t=0s)). The presenter clicked connect and restarted Claude Code. It then talked to a model running on their Mac, with no complicated setup ([Better Stack, 0:00](https://www.youtube.com/watch?v=Ee6GWfaJkqA&t=0s)).

## What it is not

- **Not a chat app.** The presenter says it is built around [agents](ai-agent.md) ([Better Stack, 0:00](https://www.youtube.com/watch?v=Ee6GWfaJkqA&t=0s)).

One short, one presenter's demo. The speed gain from tuning is claimed, not measured. Another local tool: [Ollama](ollama.md). To try running a model yourself, see [Run an open model](run-an-open-model.md).

## Sources

- [This Local AI Engine Optimizes Itself #ai #programming #localai](https://www.youtube.com/watch?v=Ee6GWfaJkqA), Better Stack, 2026-10-12
