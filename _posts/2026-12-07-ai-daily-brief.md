---
title: llama.cpp adds native F8 support to its Metal backend
date: 2026-12-07 06:03:04 +0900
kind: Daily brief
summary: llama.cpp's Metal release changes how an F8-quantized model runs on Apple hardware; Opsh publishes a release, while developers debate AI-generated interface conventions.
figures:
  - value: "2"
    label: Graph splits for Qwen3.8-27B-NVFP4 after the Metal change, according to llama.cpp
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b13030
  - value: "~340 t/s"
    label: Prompt-processing rate for Qwen3.8-27B-NVFP4 in llama.cpp's reported Metal test
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b13030
sources:
  - title: Release b13030
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b13030
    outlet: llama.cpp / GitHub
  - title: opsh v0.1.4
    url: https://github.com/opsh-dev/opsh/releases/tag/v0.1.4
    outlet: Opsh / GitHub
  - title: Opsh repository
    url: https://github.com/opsh-dev/opsh
    outlet: Opsh / GitHub
  - title: LLM UI Smells and How to Avoid Them — discussion
    url: https://news.ycombinator.com/item?id=50783703
    outlet: Hacker News
  - title: LLM UI Smells & How to Avoid Them
    url: https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb
    outlet: birep / GitHub Gist
---

## TOP 3

1. [llama.cpp added native F8 support for Metal](https://github.com/ggml-org/llama.cpp/releases/tag/b13030), changing the execution path for a quantized Qwen model.
2. [Opsh published a new release](https://github.com/opsh-dev/opsh/releases/tag/v0.1.4) of its SSH-based terminal assistant.
3. [Developers discussed common AI-generated UI patterns](https://news.ycombinator.com/item?id=50783703) and whether AI alone is responsible for them.

## Tools & Open Source

- **F8 kernels on Apple GPUs:** The [December 6 llama.cpp b13030 release](https://github.com/ggml-org/llama.cpp/releases/tag/b13030) adds native F8_E4M3 dequantization and Metal kernels for matrix operations, row selection, copying, addition and flash attention. The release says Qwen3.8-27B-NVFP4 can now run fully on Metal: in the project's reported configuration, graph splits fell from **290 to 2**, prompt processing rose from **4.5 to ~340 tokens/s**, and generation from **~3 to ~25 tokens/s**. Its validation lists backend-operation tests, but it does not establish that these rates generalize to other models, Macs or workloads. This is a runtime change, not a new Qwen model release.
- **An SSH operations assistant:** The [December 6 Opsh v0.1.4 release](https://github.com/opsh-dev/opsh/releases/tag/v0.1.4) follows the project's [repository description](https://github.com/opsh-dev/opsh) of an open-source terminal AI assistant for Linux system administrators; its release note links a changelog but does not describe a headline feature in this version.

## Community

- **Discussion about interface defaults:** In the [December 6 Hacker News thread](https://news.ycombinator.com/item?id=50783703) about a [guide to LLM UI patterns](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb), developers debated decorative effects and status indicators, with some arguing that the design problem predates generative AI. The thread records opinions, not a measured account of what causes those patterns.
