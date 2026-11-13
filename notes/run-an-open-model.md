---
title: "Run an open model"
type: guide
line: "Six ways to run an open model, from a browser tab to your own rented server. Pick by how much setup, privacy and scale you need."
topic: "AI models"
tags: [open-weights, local, hosting, ollama]
aliases: ["ways to run open source AI"]
related: []
updated: 2026-10-26
---

# Run an open model

_Six ways to run an open model, from a browser tab to your own rented server. Pick by how much setup, privacy and scale you need._

To run an open model, pick one of four ways, plus two advanced ones. An AI teacher says it is easier than many think: no fancy hardware or coding is needed to start ([Tina Huang, 0:00](https://www.youtube.com/watch?v=vehYE1DfkZg&t=0s)).

1. **Try it in a browser.** The easiest way. Someone else hosts the model, so you need no setup and no hardware. Sites such as arena.ai or groq.com let you pick a model and chat, mostly free and with no sign-up ([Tina Huang, 7:48](https://www.youtube.com/watch?v=vehYE1DfkZg&t=468s)). Hugging Face Spaces also hosts models you can try in the browser ([Tina Huang, 7:48](https://www.youtube.com/watch?v=vehYE1DfkZg&t=468s)).
2. **Call it by API, to build something.** Providers such as Groq, Together AI or Fireworks AI host open models. You get an API key, a secret code that proves the request is yours, and call the provider's API (the way programs talk to it) from your code in about five lines, as with a closed model ([Tina Huang, 10:45](https://www.youtube.com/watch?v=vehYE1DfkZg&t=645s)).
3. **Run it on your own machine.** Download [Ollama](ollama.md), install it, pick a model, and chat. It takes about two minutes ([Tina Huang, 1:40](https://www.youtube.com/watch?v=vehYE1DfkZg&t=100s)). To use it from your own code, call localhost, meaning your own computer, on port 11434 (the numbered door Ollama listens on by default) ([Tina Huang, 3:11](https://www.youtube.com/watch?v=vehYE1DfkZg&t=191s)). A 4B model, meaning 4 billion parameters (a measure of size), runs on most usable computers. On a 16 GB laptop the teacher also runs most 8B models ([Tina Huang, 1:40](https://www.youtube.com/watch?v=vehYE1DfkZg&t=100s)). See Local model.
4. **Rent a server (a VPS).** A virtual machine you rent, often about $5 a month. You log in over SSH, a secure way to control another computer from afar, install Ollama, and build ([Tina Huang, 11:58](https://www.youtube.com/watch?v=vehYE1DfkZg&t=718s)). It suits private data, such as healthcare, legal or finance. Most come with no GPU, a chip that runs models fast, so a big model needs one rented hourly from RunPod or Vast.ai ([Tina Huang, 11:58](https://www.youtube.com/watch?v=vehYE1DfkZg&t=718s)).
5. **Advanced: a managed cloud.** The cloud runs the infrastructure and scales for you. It fits only when you need to scale, such as heavy, unpredictable traffic or a fine-tuned custom model for others to use ([Tina Huang, 15:20](https://www.youtube.com/watch?v=vehYE1DfkZg&t=920s)).
6. **Advanced: on the device.** The model ships inside an app and runs on the user's device. The teacher calls it niche and tricky: the model must be small enough ([Tina Huang, 16:01](https://www.youtube.com/watch?v=vehYE1DfkZg&t=961s)).

**Careful:** Browser sites are not private, so keep sensitive text out of them ([Tina Huang, 7:48](https://www.youtube.com/watch?v=vehYE1DfkZg&t=468s)).

## Mixing them

A popular mix keeps the model on your own machine, such as a Mac mini, and puts the app on a VPS. Tailscale links the two, and no GPU rental is needed ([Tina Huang, 13:32](https://www.youtube.com/watch?v=vehYE1DfkZg&t=812s)).

## Free GPU, with strings

Google Colab lends a free GPU, but sessions expire and wipe unsaved work. Your data goes to Google, and use is rate-limited ([Tina Huang, 9:10](https://www.youtube.com/watch?v=vehYE1DfkZg&t=550s)).

To choose between your own hardware and a hosted model, see Local or hosted model?.

## Sources

- [Every Way To Run Open Source AI Models](https://www.youtube.com/watch?v=vehYE1DfkZg), Tina Huang, 2026-03-24
