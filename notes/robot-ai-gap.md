---
title: "Why robot AI lags"
type: explainer
line: "Language models improved fast, but robots need continuous, reliable control and have no internet of training data. One creator says useful home robots are a decade off."
topic: "AI basics"
tags: [robotics, vla, hype]
aliases: ["robot hype", "vision language action model"]
related: []
updated: 2026-10-26
---

# Why robot AI lags

_Language models improved fast, but robots need continuous, reliable control and have no internet of training data. One creator says useful home robots are a decade off._

Robots have not improved as fast as text and image models. A developer spent days at MIT's robotics lab. They say the researchers there, who have no need to raise money, put a maid-replacing robot more than ten years away ([Fireship, 0:00](https://www.youtube.com/watch?v=aB5LGrHISqY&t=0s)).

## Demos are not the frontier

The creator says the demos from startups are made to generate hype and lift valuations ([Fireship, 1:25](https://www.youtube.com/watch?v=aB5LGrHISqY&t=85s)). Companies like 1X, Figure and Tesla show videos, but you cannot buy those robots, so nobody can check them ([Fireship, 4:23](https://www.youtube.com/watch?v=aB5LGrHISqY&t=263s)).

## The model: vision, language, action

Google DeepMind's Gemini Robotics 2 includes a vision language action model, or VLA. It takes camera pixels and plain English and outputs motor commands, and it runs a whole humanoid body under one learned policy ([Fireship, 2:01](https://www.youtube.com/watch?v=aB5LGrHISqY&t=121s)). The creator says walking and backflips are close to solved. Human-hand dexterity is not: success rates in robot demos range from 0% to 90%, and the creator says they would need to be well above 95% ([Fireship, 2:01](https://www.youtube.com/watch?v=aB5LGrHISqY&t=121s), [2:56](https://www.youtube.com/watch?v=aB5LGrHISqY&t=176s)).

## Why it is hard

- **Output.** A language model emits discrete [tokens](token.md), can take its time, and nobody is hurt by an error. A robot emits continuous values, such as joint angles and torques, hundreds of times a second to many motors. A small error makes it fall ([Fireship, 2:56](https://www.youtube.com/watch?v=aB5LGrHISqY&t=176s)).
- **Data.** No internet-sized source of robot data exists. Researchers use simulations or synthetic data ([Fireship, 4:23](https://www.youtube.com/watch?v=aB5LGrHISqY&t=263s)). See Robot training data.
- **Training.** The open debate is imitation learning against reinforcement learning. In the first, a human operates the robot and the model clones it, which is hard to scale. In the second, the robot learns by trial and error from a reward, which is not yet good enough for safe general-purpose robots ([Fireship, 4:23](https://www.youtube.com/watch?v=aB5LGrHISqY&t=263s)).

The creator ties this to a paradox: the hard problems are easy and the easy ones hard. AI beats a chess champion but cannot beat a two-year-old at stacking blocks ([Fireship, 2:56](https://www.youtube.com/watch?v=aB5LGrHISqY&t=176s)).

## Sources

- [I spent 3 days at MIT... the robot hype is worse than you think](https://www.youtube.com/watch?v=aB5LGrHISqY), Fireship, 2026-08-11
