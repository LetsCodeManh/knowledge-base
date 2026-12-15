---
title: "Duplicate detection"
type: explainer
line: "Deciding whether two texts mean the same thing, or finding every such pair in a big set. Shared words are not enough."
topic: "AI basics"
tags: [embeddings, search, dedup, similarity]
aliases: ["paraphrase detection", "duplicate question detection", "paraphrase mining", "DSPy"]
related: []
updated: 2026-11-02
---

# Duplicate detection

_Deciding whether two texts mean the same thing, or finding every such pair in a big set. Shared words are not enough._

Duplicate detection is deciding whether two texts mean the same thing. Mining is the large-scale form: given a big set of texts, find all pairs that are duplicates ([Sentence Transformers, Quora Duplicate Questions](https://sbert.net/examples/cross_encoder/training/quora_duplicate_questions/README.html#:~:text=Quora%20Duplicate%20Questions)).

## At scale

Scoring every pair is slow. The work grows with the square of the list size, so it fails to scale past about 10,000 sentences ([Sentence Transformers, Paraphrase Mining](https://sbert.net/examples/sentence_transformer/applications/paraphrase-mining/README.html#:~:text=Paraphrase%20Mining)).

The fix is two steps. First, an [embedding](embeddings-and-vector-search.md) model turns each text into numbers. Sentence Transformers' `paraphrase_mining()` then keeps each text's closest matches, ranked by cosine similarity, which measures how close two lists of numbers are ([Sentence Transformers, Paraphrase Mining](https://sbert.net/examples/sentence_transformer/applications/paraphrase-mining/README.html#:~:text=Paraphrase%20Mining)).

Second, a cross-encoder rescores those candidates. It reads both texts together, so it works only on pairs. That is why it runs after the first filter, reranking, for example, the top 100 candidates into the top 10 ([Sentence Transformers, Quora Duplicate Questions](https://sbert.net/examples/cross_encoder/training/quora_duplicate_questions/README.html#:~:text=Quora%20Duplicate%20Questions)). Comparing the two texts directly, it can rate pairs better than the embedding model ([Sentence Transformers, Quora Duplicate Questions](https://sbert.net/examples/cross_encoder/training/quora_duplicate_questions/README.html#:~:text=Quora%20Duplicate%20Questions)).

## The standard example

The Quora Duplicate Questions dataset has over 500,000 sentences and over 400,000 pairs labelled duplicate or not ([Sentence Transformers, Quora Duplicate Questions](https://sbert.net/examples/cross_encoder/training/quora_duplicate_questions/README.html#:~:text=Quora%20Duplicate%20Questions)). Ready-made cross-encoders exist for it. `cross-encoder/quora-distilroberta-base` rated "How do I get good at programming?" and "How to become a good programmer?" at 0.97. "What do apples consist of?" and "What are in Apple devices?" got near 0 ([Sentence Transformers, Inference](https://sbert.net/examples/cross_encoder/training/quora_duplicate_questions/README.html#:~:text=Inference)).

## The trap

High word overlap does not mean the same meaning. "Flights from New York to Florida" and "flights from Florida to New York" share every word. Google researchers say models trained on existing datasets fail on such pairs ([Google Research, Title: PAWS: Paraphrase Adversaries from Word Scrambling](https://arxiv.org/abs/1904.01130#:~:text=Title%3A%20PAWS%3A%20Paraphrase%20Adversaries%20from%20Word%20Scrambling)).

Their dataset, PAWS, has 108,463 pairs with high overlap. State-of-the-art models trained on existing data scored under 40% accuracy on it. Adding PAWS to their training raised that to 85% ([Google Research, Title: PAWS: Paraphrase Adversaries from Word Scrambling](https://arxiv.org/abs/1904.01130#:~:text=Title%3A%20PAWS%3A%20Paraphrase%20Adversaries%20from%20Word%20Scrambling)).

## DSPy

DSPy is a library that tunes a program's prompts by search. Its optimizer takes three things: your program, a metric (a function that grades the output, higher is better), and a few training inputs, as few as 5 or 10 ([DSPy, DSPy Optimizers (formerly Teleprompters](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/optimizers.md#:~:text=DSPy%20Optimizers%20%28formerly%20Teleprompters))). DSPy's overview says 30 examples can already give substantial value, but aims for at least 300 ([DSPy, Optimization in DSPy](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/overview.md#:~:text=Optimization%20in%20DSPy)).

It then tunes the prompts, the model weights, or both, to maximize the metric ([DSPy, DSPy Optimizers (formerly Teleprompters](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/optimizers.md#:~:text=DSPy%20Optimizers%20%28formerly%20Teleprompters))). It can write good few-shot examples (sample answers placed in the prompt) or better instructions ([DSPy, What does a DSPy Optimizer tune? How does it tune them?](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/optimizers.md#:~:text=What%20does%20a%20DSPy%20Optimizer%20tune%3F%20How%20does%20it%20tune%20them%3F)). `BootstrapFinetune` instead turns the prompted program into weight updates, a form of Fine-tuning today ([DSPy, Automatic Finetuning](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/optimizers.md#:~:text=Automatic%20Finetuning)). For how to split your examples, see DSPy optimization data.

## What changed

- 2026-10-28 · small: 5 or 10 examples is a floor, not the advised size.
  Was: the note gave "as few as 5 or 10" training inputs. Now: DSPy's overview says 30 examples can already give substantial value and aims for at least 300 ([DSPy, Optimization in DSPy](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/overview.md#:~:text=Optimization%20in%20DSPy)).

## Sources

- [Quora Duplicate Questions — Sentence Transformers documentation](https://sbert.net/examples/cross_encoder/training/quora_duplicate_questions/README.html), Sentence Transformers, 2026-10-28
- [Paraphrase Mining — Sentence Transformers documentation](https://sbert.net/examples/sentence_transformer/applications/paraphrase-mining/README.html), Sentence Transformers, 2026-10-28
- [(1904.01130) PAWS: Paraphrase Adversaries from Word Scrambling](https://arxiv.org/abs/1904.01130), Google Research, 2019-04-01
- [DSPy Optimizers](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/optimizers.md), DSPy, 2026-10-28
- [DSPy Optimization overview](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/overview.md), DSPy, 2026-10-28
