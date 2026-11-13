---
title: "Software 2.0"
type: explainer
line: "Software 2.0 is code written in a neural network's learned numbers instead of by hand. You program it by improving its data."
topic: "AI basics"
tags: [neural-network, data, programming, training]
aliases: ["software two point zero", "data engine"]
related: []
updated: 2026-10-26
---

# Software 2.0

_Software 2.0 is code written in a neural network's learned numbers instead of by hand. You program it by improving its data._

Software 2.0 means the program is not typed by a person. It is learned, and it lives in the numbers of a neural network. The AI researcher who coined the term, a former head of AI at Tesla, says neural networks are taking over more and more of software ([Lex Fridman, 1:05:45](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=3945s)).

## What a neural network is

A neural network is a simple mathematical expression: a chain of matrix multiplies with many adjustable "knobs". Training means finding the knob settings that make it do what you want, such as sorting images ([Lex Fridman, 1:00](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=60s)). More on training: How a model is trained.

## How you program it

You do not write commands. You collect data sets, set the objective the network is trained toward, and choose its architecture, which hints at the shape of the answer. Training fills in the rest ([Lex Fridman, 1:07:18](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=4038s), [1:10:23](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=4223s)).

The researcher compares it to compiling. Data, objective and architecture go in, and a binary (the finished program) comes out: the weights (the learned numbers) plus the forward pass (the steps that run them), ready to deploy ([Lex Fridman, 1:07:18](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=4038s)).

Image recognition moved this way. People first wrote the algorithm, then hand-made the features, and finally let the network learn nearly everything ([Lex Fridman, 1:07:18](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=4038s)).

## What the data needs

Supervised learning, in which each input comes with the desired output, is by far the most common method in industry. Its data must be large, accurate and diverse ([Lex Fridman, 1:13:29](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=4409s)).

## The data engine

At Tesla, the team ran a loop they called the data engine. Train the network, deploy it, and watch how it does. Collect the rare cases where it struggles, work out the true answer for them, and add them to the data set. Each pass improves the data, step by step ([Lex Fridman, 1:23:47](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=5027s)).

The researcher says most of the work here is excellent engineering execution, not new ideas ([Lex Fridman, 1:25:21](https://www.youtube.com/watch?v=cdiD-9MMpb0&t=5121s)).

## Close ideas

Programming by prompts written in English: [How to think about LLMs](how-to-think-about-llms.md). Adjusting a model that already exists: Fine-tuning today.

## Sources

- [Andrej Karpathy: Tesla AI, Self-Driving, Optimus, Aliens, and AGI | Lex Fridman Podcast #333](https://www.youtube.com/watch?v=cdiD-9MMpb0), Lex Fridman, 2022-10-29
