---
title: "Dream-RSI"
type: explainer
line: "A Google DeepMind technique that replays an AI's saved attempts to test thousands of search strategies for free. A YouTuber doubts it is real self-improvement."
topic: "AI basics"
tags: [ai, agents, search, deepmind, rsi]
aliases: ["Dream RSI", "exploration policy", "RSI"]
related: []
updated: 2026-11-01
---

# Dream-RSI

_A Google DeepMind technique that replays an AI's saved attempts to test thousands of search strategies for free. A YouTuber doubts it is real self-improvement._

Dream-RSI is a technique from Google DeepMind and the University of Maryland. It turns an AI's old attempt logs into a simulator, so the AI can test thousands of search strategies without changing the model ([Fireship, 0:48](https://www.youtube.com/watch?v=LoLYw--s-5w&t=48s)).

## RSI

RSI means recursive self-improvement: an AI good enough to improve itself, so each improvement makes it better at improving. A 1965 paper imagined the first such machine as the last invention people would need to make ([Fireship, 0:00](https://www.youtube.com/watch?v=LoLYw--s-5w&t=0s)). See Pacing the Frontier for the worry.

## The loop it improves

Recent math breakthroughs used one loop. A coding [agent](ai-agent.md) gets a problem and a scoring function. It proposes a solution, scores it, reads the feedback and tries again thousands of times ([Fireship, 0:48](https://www.youtube.com/watch?v=LoLYw--s-5w&t=48s)). [AI and open math problems](ai-and-open-math-problems.md) lists some results. Ralph loop is a similar loop.

The exploration policy decides what to try next. It might build on a good attempt or start over. Until now, whoever set up the loop hard-coded it ([Fireship, 2:04](https://www.youtube.com/watch?v=LoLYw--s-5w&t=124s)).

## Dreaming

Save the code, score and crash status of every attempt. Then a new policy can be tested against the cached runs, which costs nothing. The agent tries thousands of policies. It keeps the one that would have reached the best result in the fewest attempts, and uses it on the next run ([Fireship, 2:04](https://www.youtube.com/watch?v=LoLYw--s-5w&t=124s)).

The team tested Gemini on eight problems against a fixed policy. For one solver, the dreaming version needed about 300 tries, against 550 for the fixed policy ([Fireship, 2:04](https://www.youtube.com/watch?v=LoLYw--s-5w&t=124s)).

## Is it RSI?

A coding YouTuber says no. The model writing each policy is still the same Gemini, so it cannot find what it could not already write. It finds solutions faster ([Fireship, 2:04](https://www.youtube.com/watch?v=LoLYw--s-5w&t=124s)).

They add that this holds for every AI math result this year: static models in a custom harness. Weights improve only when a human trains the next model ([Fireship, 3:34](https://www.youtube.com/watch?v=LoLYw--s-5w&t=214s)).

## Sources

- [Did Google just kickstart the intelligence explosion?](https://www.youtube.com/watch?v=LoLYw--s-5w), Fireship, 2026-09-17
