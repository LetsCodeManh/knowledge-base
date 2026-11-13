---
title: "Predictive or generative AI"
type: comparison
line: "Predictive AI forecasts a measurable outcome from past data. Generative AI makes new content. Pick by whether you need a number or a draft."
topic: "AI basics"
tags: [predictive-ai, generative-ai, machine-learning]
aliases: ["predictive vs generative", "predictive AI", "generative AI"]
related: []
updated: 2026-10-26
---

# Predictive or generative AI

_Predictive AI forecasts a measurable outcome from past data. Generative AI makes new content. Pick by whether you need a number or a draft._

An IBM explainer says the two are different tools that answer different questions. Predictive AI asks what will happen. Generative AI asks what it could look like ([IBM Technology, 0:00](https://www.youtube.com/watch?v=phOhGqpXss4&t=0s)).

## What each gives you

Predictive AI looks at historical data and forecasts an outcome, such as whether a transaction is fraud or how many units will sell next quarter ([IBM Technology, 0:00](https://www.youtube.com/watch?v=phOhGqpXss4&t=0s)). Its output is a number, a category or a probability you can check later, so it can be right or wrong ([IBM Technology, 1:19](https://www.youtube.com/watch?v=phOhGqpXss4&t=79s)).

Generative AI creates new content that resembles its training data, such as an email, an image or code. Often there is no single correct answer ([IBM Technology, 1:19](https://www.youtube.com/watch?v=phOhGqpXss4&t=79s), [2:08](https://www.youtube.com/watch?v=phOhGqpXss4&t=128s)).

## How they differ

- **Data.** Predictive AI mostly uses structured data: rows, columns and sensor readings. Generative AI mostly uses unstructured data, such as words, photos and code snippets ([IBM Technology, 2:27](https://www.youtube.com/watch?v=phOhGqpXss4&t=147s)).
- **Repeatability.** A predictive model is usually deterministic: the same input gives the same prediction. A generative model is probabilistic, so asking twice probably gives two answers. A temperature setting controls how much randomness it uses when picking the next [Token](token.md) ([IBM Technology, 4:09](https://www.youtube.com/watch?v=phOhGqpXss4&t=249s)).
- **Under the hood.** Predictive AI uses statistical and machine learning models: regression for a number, classification for a category, time series for a value that changes over time ([IBM Technology, 4:54](https://www.youtube.com/watch?v=phOhGqpXss4&t=294s), [5:47](https://www.youtube.com/watch?v=phOhGqpXss4&t=347s)). Most generative AI for text uses the transformer architecture, which uses attention to weigh which parts of the input matter ([IBM Technology, 8:09](https://www.youtube.com/watch?v=phOhGqpXss4&t=489s)). For images it uses a diffusion model, trained to remove noise ([IBM Technology, 8:09](https://www.youtube.com/watch?v=phOhGqpXss4&t=489s)).

A large language model does predict the next token. The IBM speaker says that is true of the mechanism but not of its purpose, which is generative ([IBM Technology, 3:16](https://www.youtube.com/watch?v=phOhGqpXss4&t=196s)). See How a model answers.

## Uses

Predictive: fraud detection, demand forecasting, predictive maintenance and credit scoring ([IBM Technology, 6:34](https://www.youtube.com/watch?v=phOhGqpXss4&t=394s), [7:30](https://www.youtube.com/watch?v=phOhGqpXss4&t=450s)). The speaker says it quietly runs most of enterprise AI today ([IBM Technology, 4:54](https://www.youtube.com/watch?v=phOhGqpXss4&t=294s)).

Generative: content creation, code help, conversational bots and summarizing long documents ([IBM Technology, 9:08](https://www.youtube.com/watch?v=phOhGqpXss4&t=548s), [10:02](https://www.youtube.com/watch?v=phOhGqpXss4&t=602s)).

## Together

One example: a predictive model finds the customers likely to leave, and a generative model writes each a retention email. Or a generative model makes synthetic training data for a predictive one when real data is scarce or sensitive ([IBM Technology, 10:37](https://www.youtube.com/watch?v=phOhGqpXss4&t=637s)).

## Which to pick

- You need a checkable number, label or probability: predictive ([IBM Technology, 1:19](https://www.youtube.com/watch?v=phOhGqpXss4&t=79s)).
- You need text, an image or code, and many answers are valid: generative ([IBM Technology, 2:08](https://www.youtube.com/watch?v=phOhGqpXss4&t=128s)).
- You need both a finding and a response: a predictive model finds the problem, then a generative one writes the response ([IBM Technology, 10:37](https://www.youtube.com/watch?v=phOhGqpXss4&t=637s)).

## Sources

- [Predictive vs Generative AI: How They Work and When to Use Each](https://www.youtube.com/watch?v=phOhGqpXss4), IBM Technology, 2026-05-11
