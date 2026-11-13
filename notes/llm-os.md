---
title: "The LLM as an operating system"
type: explainer
line: "A way to picture a language model: not a chatbot but the core of a new operating system that coordinates memory and tools."
topic: "AI basics"
tags: [mental-model, llm, tools]
aliases: ["LLM OS", "LLM operating system"]
related: []
updated: 2026-10-27
---

# The LLM as an operating system

_A way to picture a language model: not a chatbot but the core of a new operating system that coordinates memory and tools._

An AI researcher offers this picture in a 2023 talk: a language model is better seen as the kernel process of an emerging operating system than as a chatbot or word generator ([Andrej Karpathy, 42:15](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2535s)). The kernel is the core of an operating system, which coordinates its resources.

## What the kernel coordinates

The researcher lists what such a model might do in a few years ([Andrej Karpathy, 42:15](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2535s)):

- Read and write text, with more knowledge than any one human.
- Browse the internet or look up local files.
- Use existing software, such as a calculator or Python. See Harness and tools.
- See and make images, hear and speak (Multimodal model).
- Think for a long time, and perhaps improve itself in narrow domains.
- Be customized, with many expert models in an app store.

## The memory comparison

Disk or the internet maps to browsing. Random access memory maps to the [Context window](context-window.md): the finite, precious working memory of the model. The kernel can page information in and out of it ([Andrej Karpathy, 43:46](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2626s)).

## The ecosystem comparison

Desktop systems have proprietary ones (Windows, macOS) and an open ecosystem built on Linux. The researcher sees the same split: closed models (GPT, Claude, Bard) and open ones, mostly based on Llama then ([Andrej Karpathy, 43:46](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2626s)).

## The picture in 2025

In a 2025 talk the same researcher says language models are most like operating systems, and that we are in their 1960s. Compute is costly, so models sit in the cloud, we are thin clients and share time on them ([Y Combinator, 11:04](https://www.youtube.com/watch?v=LCEmiRjPEtQ&t=664s)). Chatting with one in plain text feels like using an operating system through a terminal. A general graphical interface has not been invented yet ([Y Combinator, 11:04](https://www.youtube.com/watch?v=LCEmiRjPEtQ&t=664s), [12:24](https://www.youtube.com/watch?v=LCEmiRjPEtQ&t=744s)). Apps that add one: Autonomy slider. Making software readable to models: Build for agents.

## What it is not

It is an analogy, not a literal operating system: the researcher says we can potentially borrow ideas from the earlier computing stack ([Andrej Karpathy, 45:21](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2721s)). For more mental models, see [How to think about LLMs](how-to-think-about-llms.md).

## Sources

- [(1hr Talk) Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g), Andrej Karpathy, 2023-11-23
- [Andrej Karpathy: Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ), Y Combinator, 2025-06-19
