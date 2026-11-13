---
title: "Qwen3.8 27B on a Mac"
type: guide
line: "Which build of Qwen's 27 billion parameter model fits a Mac with 16, 24, 32 or 48 GB of memory, and how much text it can hold."
topic: "AI models"
tags: [local, mac, qwen, quantization]
aliases: ["Qwen3.8-27B", "Qwen 3.8 27B", "27B on Apple silicon"]
related: []
updated: 2026-11-03
---

# Qwen3.8 27B on a Mac

_Which build of Qwen's 27 billion parameter model fits a Mac with 16, 24, 32 or 48 GB of memory, and how much text it can hold._

Pick the build of Qwen3.8-27B by your Mac's memory: 2-bit at 16 GB, 4-bit at 24 GB, 6-bit at 32 GB, 6 or 8-bit at 48 GB. This is the advice of one video, built on tests on Apple silicon ([RepoChad, 0:00](https://www.youtube.com/watch?v=dHK90xc9Q64&t=0s)). For the basics, see Local model. The bigger sibling: Qwen3.8 Max.

## Why it fits better than most

Qwen's card says it is a 27 billion parameter vision-language model. Of its 64 layers, 48 are Gated DeltaNet layers and only 16 are Gated Attention ([Qwen, Model Overview](https://huggingface.co/Qwen/Qwen3.8-27B#:~:text=Model%20Overview)). The video says only the 16 attention layers keep a growing memory of the text. On paper, 32,000 [tokens](token.md) then cost about 2 GB unshrunk, and 128,000 about 8 GB ([RepoChad, 0:00](https://www.youtube.com/watch?v=dHK90xc9Q64&t=0s), [1:03](https://www.youtube.com/watch?v=dHK90xc9Q64&t=63s)). Qwen lists a native [Context window](context-window.md) of 262,144 tokens ([Qwen, Model Overview](https://huggingface.co/Qwen/Qwen3.8-27B#:~:text=Model%20Overview)).

## By memory

Most of the video's builds are MLX builds ([RepoChad, 2:14](https://www.youtube.com/watch?v=dHK90xc9Q64&t=134s)). Bits are the [Quantization](quantization.md) level: fewer bits, smaller file, lower quality.

1. **16 GB.** A standard 4-bit build takes 15 to 16 GB and pages out at once. Use 2-bit and text-only: about 11 tokens a second, with 4,000 tokens of context tested ([RepoChad, 2:14](https://www.youtube.com/watch?v=dHK90xc9Q64&t=134s)).
2. **24 GB.** Standard 4-bit is comfortable at 4,000 to 8,000 tokens. 2-bit with a 4-bit cache reached 16,000 at 6.6 tokens a second ([RepoChad, 4:00](https://www.youtube.com/watch?v=dHK90xc9Q64&t=240s)).
3. **32 GB.** The video's sweet spot. Use 6-bit at most. 8-bit nears 30 GB at 4,000 tokens and pushes the Mac into swap. 4-bit ran 32,000 tokens at 15.8 a second ([RepoChad, 4:56](https://www.youtube.com/watch?v=dHK90xc9Q64&t=296s), [6:19](https://www.youtube.com/watch?v=dHK90xc9Q64&t=379s)).
4. **48 GB.** 8-bit works up to 32,000 tokens. 4-bit ran 128,000 at 9.3 a second ([RepoChad, 7:15](https://www.youtube.com/watch?v=dHK90xc9Q64&t=435s)).

Past about 130,000 tokens, the video says llama.cpp wrongly ends the answer silently, so use MLX instead ([RepoChad, 8:10](https://www.youtube.com/watch?v=dHK90xc9Q64&t=490s)).

Speeds vary by chip and settings ([RepoChad](https://www.youtube.com/watch?v=dHK90xc9Q64)). One creator measured these, and no second source confirms them.

## Sources

- [Run Qwen3.8-27B on ANY Mac (16GB to 48GB): Here's How](https://www.youtube.com/watch?v=dHK90xc9Q64), RepoChad, 2026-09-06
- [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), Qwen, 2026-11-03
