---
title: "Ollama"
type: explainer
line: "A free tool that downloads and runs local models with one command, and serves them to other tools on your machine."
topic: "AI models"
tags: [local, tool, api]
aliases: ["ollama run"]
related: []
updated: 2026-10-26
---

# Ollama

_A free tool that downloads and runs local models with one command, and serves them to other tools on your machine._

Ollama is a tool that downloads and runs local models on your own machine
([IBM Technology, 0:00](https://www.youtube.com/watch?v=5RIOQuHOihY&t=0s)). One creator says it is completely free ([Tech With Tim, 4:14](https://www.youtube.com/watch?v=73UEJxAWzb0&t=254s)). One command does the
work: `ollama run`, then a model's name. It downloads the model and opens a chat in your terminal, the text window for
typing commands ([IBM Technology, 1:31](https://www.youtube.com/watch?v=5RIOQuHOihY&t=91s), [2:31](https://www.youtube.com/watch?v=5RIOQuHOihY&t=151s)).

## What you get

- **Many models, one place.** Its website lists many models, such as Qwen and DeepSeek ([Better Stack, 2:45](https://www.youtube.com/watch?v=LPDWUWP9SCk&t=165s)).
  IBM's explainer names Llama and Mistral too
  ([IBM Technology, 0:00](https://www.youtube.com/watch?v=5RIOQuHOihY&t=0s)). `ollama pull` downloads one, and `ollama list`
  shows what you have ([Tech With Tim, 10:10](https://www.youtube.com/watch?v=73UEJxAWzb0&t=610s)).
- **A local server other tools can call.** Every request goes to Ollama's server on your own machine, at port 11434
  ([IBM Technology, 5:02](https://www.youtube.com/watch?v=5RIOQuHOihY&t=302s)). So other software can use your model as if it were a service. The server can also run on
  another machine ([IBM Technology, 5:56](https://www.youtube.com/watch?v=5RIOQuHOihY&t=356s)).
- **[n8n](n8n.md) can use it.** n8n has an Ollama chat model node, and one creator pulled DeepSeek R1 into it
  ([Nate Herk | AI Automation, 4:16](https://www.youtube.com/watch?v=MGaR7i35KhA&t=256s), [5:50](https://www.youtube.com/watch?v=MGaR7i35KhA&t=350s)).
- **[Claude Code](claude-code.md) can use it.** A Better Stack presenter points Claude Code at Ollama by changing the
  address it sends requests to. It then runs on a local Gemma 4 and costs nothing
  ([Better Stack, 0:57](https://www.youtube.com/watch?v=LPDWUWP9SCk&t=57s), [1:53](https://www.youtube.com/watch?v=LPDWUWP9SCk&t=113s)). One creator found that a question about a project took 4 minutes this way ([Nate Herk | AI Automation, 10:19](https://www.youtube.com/watch?v=O2k_qwZA8HU&t=619s)).
- **A chat window.** Open WebUI adds a browser chat on top of Ollama ([NetworkChuck, 8:19](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=499s)). See [Open WebUI](open-webui.md).
- **Tools support.** For [agents](ai-agent.md), one creator says to pick a model marked as able to call tools ([Tech With Tim, 7:58](https://www.youtube.com/watch?v=73UEJxAWzb0&t=478s)).

## What it is not

- **Not a model.** It runs models; Llama, for instance, is a model family it can run ([IBM Technology, 0:00](https://www.youtube.com/watch?v=5RIOQuHOihY&t=0s)).
- **Not the only such tool.** IBM's explainer says so ([IBM Technology, 6:28](https://www.youtube.com/watch?v=5RIOQuHOihY&t=388s)). Better Stack names LM Studio, with a
  window to click in, and vLLM, better for serving many users ([Better Stack, 4:19](https://www.youtube.com/watch?v=LPDWUWP9SCk&t=259s)). More on those: Inference engine.
- **Not always local.** Ollama also lists models that run in its cloud, not on your machine ([Nate Herk | AI Automation, 7:50](https://www.youtube.com/watch?v=O2k_qwZA8HU&t=470s)).

## In Docker with an NVIDIA GPU

Docker runs Ollama in a sealed box called a container. On a server with an NVIDIA graphics card (GPU):

1. Install the NVIDIA Container Toolkit, then run `sudo nvidia-ctk runtime configure --runtime=docker` and restart Docker ([Ollama, Configure Docker to use Nvidia driver](https://docs.ollama.com/docker#:~:text=Configure%20Docker%20to%20use%20Nvidia%20driver)).
2. Start the container with `--gpus=all` ([Ollama, Start the container](https://docs.ollama.com/docker#:~:text=Start%20the%20container)). In Compose, reserve the device and set `capabilities: [gpu]`, or it errors ([Docker, Enabling GPU access to service containers](https://docs.docker.com/compose/how-tos/gpu-support/#:~:text=Enabling%20GPU%20access%20to%20service%20containers)).

**Silent CPU fallback.** Ollama can start on the GPU, then drift to the processor, with GPU discovery errors in its server log. Docs say a fix is to set `"exec-opts": ["native.cgroupdriver=cgroupfs"]` in `/etc/docker/daemon.json` ([Ollama, Linux docker](https://docs.ollama.com/troubleshooting#:~:text=Linux%20docker)). To tell which you have, read the server log for those errors. Test the box with `docker run --gpus all ubuntu nvidia-smi`: if that fails, Ollama cannot see the GPU either ([Ollama, Linux NVIDIA Troubleshooting](https://docs.ollama.com/troubleshooting#:~:text=Linux%20NVIDIA%20Troubleshooting)).

## Sources

- [What is Ollama? Running Local LLMs Made Simple](https://www.youtube.com/watch?v=5RIOQuHOihY), IBM Technology, 2025-04-08
- [Local Models Got a HUGE Upgrade - Full Guide (Ollama/OpenClaw)](https://www.youtube.com/watch?v=73UEJxAWzb0), Tech With Tim, 2026-04-24
- [Run Claude Code with Ollama for 99% Cheaper AI](https://www.youtube.com/watch?v=LPDWUWP9SCk), Better Stack, 2026-07-16
- [How to Locally Host DeepSeek R1 for FREE in Under 10 Minutes in n8n](https://www.youtube.com/watch?v=MGaR7i35KhA), Nate Herk | AI Automation, 2025-01-31
- [Ollama + Claude Code = 99% CHEAPER](https://www.youtube.com/watch?v=O2k_qwZA8HU), Nate Herk | AI Automation, 2026-04-04
- [host ALL your AI locally](https://www.youtube.com/watch?v=Wjrdr0NU4Sk), NetworkChuck, 2024-05-03
- [Docker - Ollama](https://docs.ollama.com/docker), Ollama, 2026-10-27
- [Run Docker Compose services with GPU access | Docker Docs](https://docs.docker.com/compose/how-tos/gpu-support/), Docker, 2026-10-27
- [Troubleshooting - Ollama](https://docs.ollama.com/troubleshooting), Ollama, 2026-10-27
