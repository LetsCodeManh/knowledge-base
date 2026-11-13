---
title: "How to think about LLMs"
type: explainer
line: "Four ideas from an AI researcher on language models: they are ghosts summoned from data; their skill is jagged; you program them in English; engineer, don't just vibe."
topic: "AI basics"
tags: [llm, mental-model, jagged, agentic-engineering]
aliases: ["ghosts not animals", "jagged intelligence", "software 3.0", "agentic engineering"]
related: []
updated: 2026-10-26
---

# How to think about LLMs

_Four ideas from an AI researcher on language models: they are ghosts summoned from data; their skill is jagged; you program them in English; engineer, don't just vibe._

Four ideas help you use a language model (an AI that reads and writes text, like ChatGPT) well: what it is, where it fails, how you program it, and how to build with it. All four come from one AI researcher.

## Summoned ghosts

The researcher's essay is summed up as: we are not building animals, we are summoning ghosts. They are shaped by data and by reward functions (scores for good answers), not by curiosity or drive ([Sequoia Capital, 23:21](https://www.youtube.com/watch?v=96jN2OCOfLs&t=1401s)). Yelling at a model changes nothing ([Sequoia Capital, 24:28](https://www.youtube.com/watch?v=96jN2OCOfLs&t=1468s)). How that shaping works: How a model is trained.

## Jagged ability

A model can rewrite a huge program and still advise walking to a car wash 50 metres away to wash the car ([Sequoia Capital, 10:38](https://www.youtube.com/watch?v=96jN2OCOfLs&t=638s)). The researcher says training gives a model scores on answers that can be checked, such as maths and code. Its ability peaks there and is rougher elsewhere ([Sequoia Capital, 9:41](https://www.youtube.com/watch?v=96jN2OCOfLs&t=581s)). So stay in the loop, and test the model where you work, because it comes with no manual ([Sequoia Capital, 11:47](https://www.youtube.com/watch?v=96jN2OCOfLs&t=707s), [12:35](https://www.youtube.com/watch?v=96jN2OCOfLs&t=755s)). Wrong answers: [Hallucination](hallucination.md).

See also [The LLM as an operating system](llm-os.md). Keeping your own judgement while using one: Think with AI.

## Three ways to program

The researcher counts three ([Sequoia Capital, 2:28](https://www.youtube.com/watch?v=96jN2OCOfLs&t=148s)):

1. **Software 1.0:** you write code.
2. **[Software 2.0](software-2-0.md):** you gather data and train an AI model, so the program is its learned numbers (weights).
3. **Software 3.0:** you write instructions in plain English, a prompt. What you put in the [context window](context-window.md) is how you steer the model.

## Engineer, don't only vibe

The researcher says vibe coding lets anyone build software. Agentic engineering is using [agents](ai-agent.md), AI that acts with tools, to go faster while keeping professional software's quality: no new security holes, and you stay responsible ([Sequoia Capital, 15:47](https://www.youtube.com/watch?v=96jN2OCOfLs&t=947s)).

## Sources

- [Andrej Karpathy: From Vibe Coding to Agentic Engineering w/ Stephanie Zhan](https://www.youtube.com/watch?v=96jN2OCOfLs), Sequoia Capital, 2026-04-29
