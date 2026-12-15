---
title: "e-means"
type: explainer
line: "Meta FAIR's k-means replacement in faiss. It beats Lloyd's loss in about 1.4 to 2.6 passes over the data, 10x faster in the README, 10–45x GPU wall-clock in the paper."
topic: "AI basics"
tags: [clustering, k-means, faiss, embeddings]
aliases: ["emeans", "e_means", "faiss e-means", "mini-batch k-means"]
related: []
updated: 2026-11-13
---

# e-means

_Meta FAIR's k-means replacement in faiss. It beats Lloyd's loss in about 1.4 to 2.6 passes over the data, 10x faster in the README, 10–45x GPU wall-clock in the paper._

e-means is a faster way to run k-means, the standard method that sorts many vectors into k groups. Meta FAIR built it, and the README calls it a replacement for k-means
([Meta FAIR, What e-means is](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=What%20e%2Dmeans%20is)). It ships inside faiss, a library for searching lists of numbers
([Meta FAIR, Installation](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=Installation)).

## What it is

K-means sorts [embeddings](embeddings-and-vector-search.md) into k clusters, each with a centroid at its centre. It is
used in search, [Quantization](quantization.md) and data curation ([Bessa, Mazaré, Szilvasy, Touvron, Picard, Douze, Jégou, Title: e-means](https://arxiv.org/abs/2611.09501#:~:text=Title%3A%20e%2Dmeans)).

The classic method is Lloyd's. Take the whole dataset as one batch with a step of 1, and e-means does exactly one Lloyd
step ([Meta FAIR, How the centroid updates work](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=How%20the%20centroid%20updates%20work)).

e-means works on small batches of the data instead. Each centroid is the ratio of two running averages, one that counts
its points and one that sums them. Each batch moves those averages a step, and the step shrinks as training goes. The
result is an exponential moving average, which weighs recent batches most
([Meta FAIR, How the centroid updates work](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=How%20the%20centroid%20updates%20work)).

## What you get

- **Speed.** The README says about 10 times fewer passes, and 10 times faster by the clock, with a lower loss than
  Lloyd's ([Meta FAIR, What e-means is](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=What%20e%2Dmeans%20is)).
- **The paper.** The authors say it beats Lloyd's loss at 25 passes in 1.4 to 2.6 passes. They say that is 10 to
  45 times faster on a GPU than the best k-means code ([Bessa, Mazaré, Szilvasy, Touvron, Picard, Douze, Jégou, Title: e-means](https://arxiv.org/abs/2611.09501#:~:text=Title%3A%20e%2Dmeans)).
- **Scale.** The authors split 10 billion vectors into 16 million clusters in 2.5 passes
  ([Bessa, Mazaré, Szilvasy, Touvron, Picard, Douze, Jégou, Title: e-means](https://arxiv.org/abs/2611.09501#:~:text=Title%3A%20e%2Dmeans)).
- **Few settings.** Two scaling laws pick the batch size and the first step size from the data's size, the cluster
  count and the number of passes ([Meta FAIR, Scaling laws](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=Scaling%20laws)).
  The default is 5 passes ([Meta FAIR, Settings and results](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=Settings%20and%20results)).

## Dead clusters

A cluster that gets too few points is revived: e-means splits a busy cluster in two. This is off by default in two
dimensions or fewer ([Meta FAIR, How the centroid updates work](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=How%20the%20centroid%20updates%20work)).

## When to use a GPU

e-means runs on a CPU, which suits a first try. The README advises a GPU when the number of vectors
times the number of clusters is above 10^10 ([Meta FAIR, On the CPU](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means#:~:text=On%20the%20CPU)).

## Sources

- [e-means: outperforming k-means in one-tenth the epochs](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means), Meta FAIR, 2026-11-13
- [(2611.09501) e-means: outperforming k-means (in one-tenth the epochs)](https://arxiv.org/abs/2611.09501), Bessa, Mazaré, Szilvasy, Touvron, Picard, Douze, Jégou, 2026-11-06
