---
title: "Embeddings and vector search"
type: explainer
line: "How text becomes lists of numbers so a database can find passages by meaning, the retrieval step behind RAG."
topic: "AI basics"
tags: [embeddings, vector-database, rag, search]
aliases: ["embedding", "embeddings", "vector database", "vector search", "vector"]
related: []
updated: 2026-11-08
---

# Embeddings and vector search

_How text becomes lists of numbers so a database can find passages by meaning, the retrieval step behind RAG._

An embedding is a long list of numbers that captures what a piece of text means. A vector database stores them and
finds text by meaning, not by matching words ([Better Stack, 5:48](https://www.youtube.com/watch?v=ZTmZOdB5o0U&t=348s)).

## How it works

- **The picture.** Chart things on two directions, say how round and how much of a fruit. An orange and an apple land close
  together and a car far away. An embedding does the same with thousands of directions. The list of numbers is a
  vector, which is where the database gets its name ([Better Stack, 5:48](https://www.youtube.com/watch?v=ZTmZOdB5o0U&t=348s)).
- **Search by meaning.** "How do I get my money back" can find a document called "refund policy", though they share
  no words ([Better Stack, 5:48](https://www.youtube.com/watch?v=ZTmZOdB5o0U&t=348s)).
- **The lookup.** The database stores each embedding next to its original text. Your question becomes an embedding too, and
  the database hands back the text that sits closest ([Better Stack, 5:48](https://www.youtube.com/watch?v=ZTmZOdB5o0U&t=348s)).

## Where RAG uses it

[RAG](rag.md) (retrieval augmented generation) searches the vector
database for the most relevant chunks, then pastes them into the prompt with your question. The model can then answer about a
document it was never trained on ([Better Stack, 6:33](https://www.youtube.com/watch?v=ZTmZOdB5o0U&t=393s)). A course on RAG says this grounds answers in real documents
and so reduces [Hallucination](hallucination.md) ([freeCodeCamp.org, 2:33](https://www.youtube.com/watch?v=mHxLXzYjQRE&t=153s)).

## Chunk size matters

The same course says a chunk too small means nothing alone and adds noise in
retrieval, and one too large gives a vague embedding and wastes [Token](token.md) budget. It puts the sweet spot at about 200 to
1,000 tokens ([freeCodeCamp.org, 34:33](https://www.youtube.com/watch?v=mHxLXzYjQRE&t=2073s)).

Chunking also depends on the documents. A KodeKloud video says legal documents have long structured paragraphs worth
keeping whole. Chat transcripts do fine with sentence-sized chunks that overlap a lot, to keep the context
([KodeKloud, 4:50](https://www.youtube.com/watch?v=_HQ2H_0Ayy0&t=290s)).

## Small embedding models to run yourself

Three small models can run on your own computer. [QMD](qmd.md) uses embeddinggemma by default ([Tobi Lütke, GGUF Models (via node-llama-cpp](https://github.com/tobi/qmd#:~:text=GGUF%20Models%20%28via%20node%2Dllama%2Dcpp))).

- **Qwen3-Embedding-0.6B.** Its card reports a mean task score of 70.70 on MTEB English v2, a public leaderboard of embedding tests ([Qwen, MTEB (Eng v2](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B#:~:text=MTEB%20%28Eng%20v2))). It lists 0.6B parameters and a 32k context ([Qwen, Model Overview](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B#:~:text=Model%20Overview)).
- **embeddinggemma-300m.** Google's card reports 69.67 on MTEB English v2 at 768 dimensions ([Google, Full Precision Checkpoint](https://huggingface.co/google/embeddinggemma-300m#:~:text=Full%20Precision%20Checkpoint)). Its input limit is 2048 tokens ([Google, Inputs and outputs](https://huggingface.co/google/embeddinggemma-300m#:~:text=Inputs%20and%20outputs)). To get the files you must log in to Hugging Face and agree to Google's usage license ([Google, Access EmbeddingGemma on Hugging Face](https://huggingface.co/google/embeddinggemma-300m#:~:text=Access%20EmbeddingGemma%20on%20Hugging%20Face)).
- **nomic-embed-text-v1.5.** Its card lists an MTEB score of 62.28 at 768 dimensions and a length of 8192 ([Nomic AI, Adjusting Dimensionality](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5#:~:text=Adjusting%20Dimensionality)). The card does not say which MTEB version that is.

## Sources

- [What Really Happens Inside ChatGPT (AI Explained)](https://www.youtube.com/watch?v=ZTmZOdB5o0U), Better Stack, 2026-10-07
- [Production RAG with LangChain & Vector Databases – Full Course](https://www.youtube.com/watch?v=mHxLXzYjQRE), freeCodeCamp.org, 2026-05-26
- [RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0), KodeKloud, 2025-08-13
- [QMD - Query Markup Documents](https://github.com/tobi/qmd), Tobi Lütke, 2026-11-08
- [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B), Qwen, 2026-11-08
- [google/embeddinggemma-300m · Hugging Face](https://huggingface.co/google/embeddinggemma-300m), Google, 2026-11-08
- [nomic-embed-text-v1.5: Resizable Production Embeddings with Matryoshka Representation Learning](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5), Nomic AI, 2026-11-08
