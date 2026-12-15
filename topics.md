# Topics

Every note, by topic, with what it gives you.

## AI basics

### What AI is

- [Predictive or generative AI](notes/predictive-vs-generative-ai.md): Predictive AI forecasts a measurable outcome from past data. Generative AI makes new content. Pick by whether you need a number or a draft.
- [How to think about LLMs](notes/how-to-think-about-llms.md): Four ideas from an AI researcher on language models: they are ghosts summoned from data; their skill is jagged; you program them in English; engineer, don't just vibe.
- [Software 2.0](notes/software-2-0.md): Software 2.0 is code written in a neural network's learned numbers instead of by hand. You program it by improving its data.
- [The LLM as an operating system](notes/llm-os.md): A way to picture a language model: not a chatbot but the core of a new operating system that coordinates memory and tools.
- [AI stack](notes/ai-stack.md): The layers an AI application is built from: hardware, model, data, orchestration and the app the user sees.
- [Why robot AI lags](notes/robot-ai-gap.md): Language models improved fast, but robots need continuous, reliable control and have no internet of training data. One creator says useful home robots are a decade off.
- [AI and open math problems](notes/ai-and-open-math-problems.md): In summer 2026, AI models disproved or advanced several famous open math problems. A coding YouTuber's tally of what fell and how.
- [AI in ten years](notes/ai-in-ten-years.md): One physicist's bold forecast: superintelligence, solved math, cured diseases and an answer on alien life within a decade, and the speaker's case that data drives AI progress.
- [Dream-RSI](notes/dream-rsi.md): A Google DeepMind technique that replays an AI's saved attempts to test thousands of search strategies for free. A YouTuber doubts it is real self-improvement.
- [Alien intelligence](notes/alien-intelligence.md): A historian's name for AI: the first non-human agent that invents stories, learns by itself and makes decisions. It may never rest and could erase privacy.

### How a model answers

- [Token](notes/token.md): The small piece of text an AI model reads and writes, and the unit its price and limits are counted in.
- [Context window](notes/context-window.md): Everything an AI model can see at once. It has a limit, it costs tokens, and clutter in it makes answers worse.

### RAG

- [Embeddings and vector search](notes/embeddings-and-vector-search.md): How text becomes lists of numbers so a database can find passages by meaning, the retrieval step behind RAG.
- [Duplicate detection](notes/duplicate-detection.md): Deciding whether two texts mean the same thing, or finding every such pair in a big set. Shared words are not enough.
- [Image embedding models](notes/image-embedding-models.md): Models that turn an image patch into numbers, to find similar regions. Template matching, DINOv2, DINOv3 or a field-specific model: which to pick when.
- [e-means](notes/e-means.md): Meta FAIR's k-means replacement in faiss. It beats Lloyd's loss in about 1.4 to 2.6 passes over the data, 10x faster in the README, 10–45x GPU wall-clock in the paper.
- [RAG](notes/rag.md): RAG looks up the right passages in your documents first and adds them to the prompt, so the model answers from facts it was never trained on.
- [RAG from scratch](notes/rag-from-scratch.md): Build a small RAG in plain Python under 50 lines, with Ollama running the models and no vector database. Five steps, then what production adds.
- [Better questions for RAG](notes/rag-query-tricks.md): Ways to rewrite, split, route and structure a user's question before the search, so RAG finds the right passages.
- [Smarter RAG indexes](notes/rag-indexing-tricks.md): Three ways to store documents for RAG so that one search can find a whole document, a broad answer or a precise phrase.
- [Self-correcting RAG](notes/self-correcting-rag.md): RAG that checks its own work: it grades the passages it found, falls back to a web search, and checks the answer before returning it.
- [Hybrid search](notes/hybrid-search.md): Search that runs keyword search and meaning search side by side, then merges their two rankings into one list, so you get the exact word and the close idea.
- [QMD](notes/qmd.md): A command-line search engine for your markdown notes. It runs keyword, meaning and reranked search on your own computer, and plugs into Claude Code.
- [RAG or a long context?](notes/rag-or-long-context.md): Search for the right passages first, or paste everything into a model with a huge context window. What each risks, and which to pick when.
- [Agentic search or vector index](notes/agentic-search-or-vector-index.md): When an agent can search with grep and when a vector index pays off: Claude Code's team on code, and IBM's four-level rule for any workload.
- [Raw-RAG](notes/raw-rag.md): Plain search over a chat's untouched history, with no memory layer on top. One study found it matched or beat complex agent memory systems on most tests.
- [Memory layer or RAG](notes/memory-layer-or-rag.md): RAG fetches passages from documents and starts cold each time. A memory layer keeps facts about a person and replaces old ones. Which to use when.

### What models get wrong

- [Hallucination](notes/hallucination.md): When an AI states something false with confidence. Two kinds, two different fixes: give it the facts, or give it less to read.

## Agents

### What an agent is

- [AI agent](notes/ai-agent.md): An AI model that acts: it has tools and decides by itself which to use until the job is done.

## AI models

### Claude

- [Claude Opus](notes/claude-opus.md): Anthropic's family of models for heavy, open-ended work: long reports and hard code. It sits between Sonnet and Fable.

### Running a model yourself

- [Run an open model](notes/run-an-open-model.md): Six ways to run an open model, from a browser tab to your own rented server. Pick by how much setup, privacy and scale you need.
- [Ollama](notes/ollama.md): A free tool that downloads and runs local models with one command, and serves them to other tools on your machine.
- [Open WebUI](notes/open-webui.md): Put a chat window on top of Ollama so you and others can use local models in a browser, with sign-ups you approve and models you limit.
- [Apfel](notes/apfel.md): A free command-line tool that lets you use the AI model already built into your Mac. No download, no API key, and it works offline.
- [Local model speed](notes/local-model-speed.md): Two waits decide how fast a local model feels: the wait for the first word, set by the graphics chip, and the writing speed, set by memory bandwidth.
- [Qwen3.8 27B on a Mac](notes/qwen3-8-27b-on-a-mac.md): Which build of Qwen's 27 billion parameter model fits a Mac with 16, 24, 32 or 48 GB of memory, and how much text it can hold.
- [llmfit](notes/llmfit.md): A terminal tool that reads your computer's hardware and ranks which local AI models, at which size, will run on it and how fast.
- [Quantization](notes/quantization.md): Storing a model's numbers at lower precision, such as 8 or 4 bits, so it needs far less memory and runs faster, for a small loss of accuracy.
- [Ternary Bonsai 2 27B](notes/ternary-bonsai-2-27b.md): A 27-billion-parameter model squeezed to about 1.7 bits per weight, so it fits in about 6 GB and runs on a laptop.
- [Magnitude](notes/magnitude.md): A local engine that runs a model on your own computer. It tests settings on your hardware, keeps the fastest, and plugs into coding agents in one click.

## Building with AI

### Evals

- [Evals](notes/evals.md): A structured test of how well an AI system does its job. Not a unit test: it expects some misses and aims at the ways your system fails.

## Claude Code

### Getting started

- [Claude Code](notes/claude-code.md): Claude working on your computer: you say what you want in plain words, it reads files, runs commands and makes the changes.

## Automation

### n8n

- [iPaaS](notes/ipaas.md): An integration platform as a service is one cloud layer that connects a company's apps, so each pair needs no custom link of its own.
- [n8n](notes/n8n.md): An open-source tool that connects apps: when something happens in one, it does something in another. Drawn as boxes, free to self-host.
- [Your first n8n workflow](notes/first-n8n-workflow.md): A daily news digest in n8n: read a feed, keep five articles, have AI summarise each, post them to a chat channel.
- [Item linking](notes/item-linking-in-n8n.md): How n8n remembers which input item each output item came from, so a later step can reach back to an earlier one.
- [Google credentials in n8n](notes/google-credentials-in-n8n.md): Connect Drive, Gmail, Docs and Sheets to n8n: make a Google Cloud project, a client ID and secret, then switch on each Google app you want.
- [Your first AI agent in n8n](notes/first-ai-agent-in-n8n.md): Build an agent in n8n with the AI Agent node: a model, memory and a tool, then a job description, a schedule and an approval step.
- [WhatsApp with n8n](notes/whatsapp-with-n8n.md): Build a WhatsApp automation in n8n on Meta's test number first, then move to your live number without losing replies.

### n8n with Claude Code

- [Let Claude Code build n8n workflows](notes/claude-code-builds-n8n-workflows.md): Describe a workflow in plain words and Claude Code builds it in your n8n, using the n8n MCP server and n8n skills.
- [n8n MCP troubleshooting](notes/n8n-mcp-troubleshooting.md): Fix the n8n MCP server when Claude Code cannot reach your n8n: variable names, local addresses, a stale setup, and a key that stays private.
- [Run Claude Code from an n8n workflow](notes/claude-code-inside-n8n.md): n8n logs in to a machine over SSH and runs Claude Code there, so a workflow gets its files, skills and agents, and can hold a conversation.
- [n8n or Claude Code for an automation?](notes/n8n-or-claude-code.md): Draw an automation in n8n, or describe it to Claude Code and get code? What each is good at, and which to pick when.

### Beyond n8n

- [Host an automation outside Codex](notes/host-an-automation-outside-codex.md): Have Codex build a scheduled or event-triggered automation, then run it on Trigger.dev so it stops using your Codex weekly allowance.
- [Automate a browser](notes/automate-a-browser.md): Let Claude Code open a real browser, click through a site, test an app and fix its bugs, then repeat the job on a schedule.
- [Web scraping automations](notes/web-scraping-automations.md): Web scraping pulls listings off websites by machine. One creator pairs it with Apify and Make.com to find leads, jobs and content ideas.

## Programming

### Learning to code

- [Design patterns](notes/design-patterns.md): Named, reusable ways to solve problems that keep coming up in code. Ten of the best known, in a line each, and when not to use them.

## Cooking

### Sweets

- [Chocolate chip cookies from scratch](notes/chocolate-chip-cookie-levels.md): Six from-scratch chocolate chip cookie recipes, each built on the one before: upgraded Toll House, aged, loaded, Levain-style and a toasted-flour finale.
