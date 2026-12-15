---
title: "AI stack"
type: explainer
line: "The layers an AI application is built from: hardware, model, data, orchestration and the app the user sees."
topic: "AI basics"
tags: [architecture, infrastructure, rag]
aliases: ["AI technology stack"]
related: []
updated: 2026-10-26
---

# AI stack

_The layers an AI application is built from: hardware, model, data, orchestration and the app the user sees._

An AI stack is the set of layers an AI application sits on. IBM's explainer names five: infrastructure, models, data, orchestration and the application. The model is only one piece ([IBM Technology, 0:00](https://www.youtube.com/watch?v=RRKwmeyIc24&t=0s), [2:06](https://www.youtube.com/watch?v=RRKwmeyIc24&t=126s)).

## The five layers

- **Infrastructure.** [LLMs](how-to-think-about-llms.md), the large language models behind chatbots, generally need GPUs, chips built for heavy maths. You can own them (on premise, in your own building), rent them (cloud) or use your laptop (local). Only the smaller models run on a laptop ([IBM Technology, 2:58](https://www.youtube.com/watch?v=RRKwmeyIc24&t=178s)). See Local model.
- **Models.** Choose open or proprietary, large or small, and specialised or general. Some do better at reasoning, tool calling or code ([IBM Technology, 3:44](https://www.youtube.com/watch?v=RRKwmeyIc24&t=224s)).
- **Data.** Sources that add to what the model knows, the pipelines that prepare them, and a vector database for retrieval. Retrieval means looking up your own documents before the model answers. The practice is called [RAG](rag.md). Models are usually trained on public data that may not be enough ([IBM Technology, 4:57](https://www.youtube.com/watch?v=RRKwmeyIc24&t=297s)). See [Embeddings and vector search](embeddings-and-vector-search.md).
- **Orchestration.** It splits a request into smaller tasks: planning, doing with tool calls, and reviewing. The model can critique its own draft and loop to improve it. It changes fast, with new protocols such as MCP ([IBM Technology, 5:53](https://www.youtube.com/watch?v=RRKwmeyIc24&t=353s)).
- **Application.** The interface and the integrations. The interface may take images, audio or data, and should allow edits and citations. Integrations let other tools send input or take the output ([IBM Technology, 7:06](https://www.youtube.com/watch?v=RRKwmeyIc24&t=426s)).

## Why it matters

Choices at each layer affect the solution's quality, speed, cost and safety. IBM says this holds whether you build every layer or buy a service that manages several ([IBM Technology, 2:06](https://www.youtube.com/watch?v=RRKwmeyIc24&t=126s)).

The tool calls in the orchestration layer are what an [agent](ai-agent.md) and its harness handle ([IBM Technology, 5:53](https://www.youtube.com/watch?v=RRKwmeyIc24&t=353s)).

## Sources

- [What Is an AI Stack? LLMs, RAG, & AI Hardware](https://www.youtube.com/watch?v=RRKwmeyIc24), IBM Technology, 2025-11-03
