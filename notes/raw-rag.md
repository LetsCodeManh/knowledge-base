---
title: "Raw-RAG"
type: explainer
line: "Plain search over a chat's untouched history, with no memory layer on top. One study found it matched or beat complex agent memory systems on most tests."
topic: "AI basics"
tags: [rag, memory, retrieval, agent, benchmark]
aliases: ["naive RAG baseline", "raw history retrieval"]
related: []
updated: 2026-11-01
---

# Raw-RAG

_Plain search over a chat's untouched history, with no memory layer on top. One study found it matched or beat complex agent memory systems on most tests._

Raw-RAG is [RAG](rag.md) run over the raw record of past conversations, with nothing rewritten first. A memory layer, by contrast, is software that rewrites a chat into facts or summaries before storing it. A research team used Raw-RAG as a yardstick for such agent memory systems, and it held up better than expected ([Zhengye Bao et al., Is Complex Agentic Memory Always Needed?](https://arxiv.org/html/2610.30755#:~:text=Is%20Complex%20Agentic%20Memory%20Always%20Needed%3F)).

## How it works

- The history is not summarized, turned into facts or put into a graph. It is cut into windows of 256 [tokens](token.md) (small pieces of text), with 32 tokens of overlap ([Zhengye Bao et al., 3. The RAW-RAG](https://arxiv.org/html/2610.30755#:~:text=3.%20The%20RAW%2DRAG)).
- A question finds the 128 closest windows by meaning. A second model, a cross-encoder, scores each window against the question and keeps the best 15 ([Zhengye Bao et al., 3. The RAW-RAG](https://arxiv.org/html/2610.30755#:~:text=3.%20The%20RAW%2DRAG)). See [Embeddings and vector search](embeddings-and-vector-search.md).
- The answering model gets those windows and works out the order of events and any changes itself ([Zhengye Bao et al., 3. The RAW-RAG](https://arxiv.org/html/2610.30755#:~:text=3.%20The%20RAW%2DRAG)).

## What the study found

It ranked first in six of seven settings across four benchmarks (sets of test questions). It beat the best agentic system by 0.13 to 5.53 points ([Zhengye Bao et al., Is Complex Agentic Memory Always Needed?](https://arxiv.org/html/2610.30755#:~:text=Is%20Complex%20Agentic%20Memory%20Always%20Needed%3F)). Full-context, where the model reads everything, led it by 19.98 points in one setting ([Zhengye Bao et al., 4.2. Main results](https://arxiv.org/html/2610.30755#:~:text=4.2.%20Main%20results)).

- **Speed.** On 10 test episodes with 110 questions, Raw-RAG took 305.91 seconds to add the history and search it. Five other memory systems took 1,561.97 to 9,301.48 seconds ([Zhengye Bao et al., 4.3. Ablation studies and efficiency](https://arxiv.org/html/2610.30755#:~:text=4.3.%20Ablation%20studies%20and%20efficiency)).
- **Added memory work hurt.** Extracting atomic facts (single short statements pulled from the chat), adding summaries or expanding through a graph (a map of linked facts) each lowered the score. Fact extraction cost 19.62 points ([Zhengye Bao et al., 4.3. Ablation studies and efficiency](https://arxiv.org/html/2610.30755#:~:text=4.3.%20Ablation%20studies%20and%20efficiency)).
- **Updating facts did little.** In one memory system, updates and deletes were under 5% of its write decisions. Switching them off raised accuracy from 67.36% to 69.42% ([Zhengye Bao et al., 1. Introduction](https://arxiv.org/html/2610.30755#:~:text=1.%20Introduction)).
- **Why it wins.** It finds more of the evidence a question needs, which offsets a reader that uses the evidence less well than the best systems do ([Zhengye Bao et al., 5.1. Raw-RAG offsets lower utilization with high coverage](https://arxiv.org/html/2610.30755#:~:text=5.1.%20Raw%2DRAG%20offsets%20lower%20utilization%20with%20high%20coverage)). Raw text also keeps the order and links between facts ([Zhengye Bao et al., 5.2. Raw history preserves the paths needed for reasoning](https://arxiv.org/html/2610.30755#:~:text=5.2.%20Raw%20history%20preserves%20the%20paths%20needed%20for%20reasoning)).
- **Even a complete memory store falls short.** Giving a model the whole transformed store left it below raw evidence ([Zhengye Bao et al., 5.3. Preserving raw evidence supports downstream recovery](https://arxiv.org/html/2610.30755#:~:text=5.3.%20Preserving%20raw%20evidence%20supports%20downstream%20recovery)).

## What it is not

- **Not proof memory layers are useless.** The tests were offline chats on public benchmarks, not interactive chats, settings beyond text, or wider settings. Keeping raw history also raises storage and privacy concerns ([Zhengye Bao et al., 6.1. Limitations and future work](https://arxiv.org/html/2610.30755#:~:text=6.1.%20Limitations%20and%20future%20work)).
- **Not the same as a memory layer.** For when each fits, see [Memory layer or RAG](memory-layer-or-rag.md).

## Sources

- [Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought](https://arxiv.org/html/2610.30755), Zhengye Bao et al., 2026-10-22
