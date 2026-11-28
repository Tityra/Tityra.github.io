---
title: A browser-only Qwen demo runs on a small WebAssembly inference engine
date: 2026-11-29 06:03:48 +0900
kind: Daily brief
summary: A browser-local Qwen demo leads a day of small builder releases, including SSD-assisted MoE inference and a control plane for agents on multiple machines.
figures:
  - value: "~52 KB"
    label: WebAssembly inference engine in Tesseracted Labs' browser demo
    url: https://tesseracted.com/experiments-llm-os/
  - value: "~39 tok/s"
    label: Qwen3.5-2B generation on an Apple M3 Max in Tesseracted Labs' own test
    url: https://tesseracted.com/experiments-llm-os/
  - value: "3.66 tok/s"
    label: gpt-oss-20b decoding on an 8 GB M1 Mac in ramgod's own test
    url: https://github.com/Ri4dH/ramgod
sources:
  - title: LLM.OS | Qwen in your browser tab
    url: https://tesseracted.com/experiments-llm-os/
    outlet: Tesseracted Labs
  - title: "Show HN: A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab"
    url: https://news.ycombinator.com/item?id=50673018
    outlet: Hacker News / Tesseracted Labs
  - title: "GitHub - Ri4dH/ramgod: Run Mixture-of-Experts LLMs bigger than your RAM on a Mac"
    url: https://github.com/Ri4dH/ramgod
    outlet: ramgod / GitHub
  - title: "Show HN: Ramgod – Run MoE LLMs bigger than RAM on an 8GB Mac"
    url: https://news.ycombinator.com/item?id=50678956
    outlet: Hacker News / ramgod
  - title: Fleetlayer — your AI agents, across every machine and account
    url: https://fleetlayer.ai/
    outlet: Fleetlayer
  - title: "Show HN: Fleetlayer – Framework for running many AI agents on multiple machines"
    url: https://news.ycombinator.com/item?id=50675831
    outlet: Hacker News / Fleetlayer
  - title: Code-driven AI illustrations are more useful than images from dedicated image models
    url: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
    outlet: Simon Willison
---

## TOP 3

1. [Tesseracted Labs demonstrated a browser-local Qwen inference engine](https://news.ycombinator.com/item?id=50673018) on November 28.
2. [The ramgod developer introduced SSD-assisted MoE inference](https://news.ycombinator.com/item?id=50678956) for memory-constrained Macs.
3. [Fleetlayer's builder presented a multi-machine agent control plane](https://news.ycombinator.com/item?id=50675831).

## Agentic AI & Agent Skills

- **Agent sessions across machines:** In its [November 28 Show HN introduction](https://news.ycombinator.com/item?id=50675831), Fleetlayer's builder presented a [source-available control plane](https://fleetlayer.ai/) for messaging between Claude Code and Codex sessions on different machines, routing webhooks and sharing browser access subject to access rules. The project describes itself as early and built in public; its advertised access and security properties are the builder's claims, not an independent audit.

## Tools & Open Source

- **Local inference in a browser tab:** A [November 28 Show HN debut](https://news.ycombinator.com/item?id=50673018) points to Tesseracted Labs' [LLM.OS demonstration](https://tesseracted.com/experiments-llm-os/): a Zig-to-WebAssembly inference engine of about **52 KB** that downloads quantized Qwen weights into the browser cache and computes tokens on the CPU rather than calling an inference service. The page offers Qwen3.5-2B and smaller models, with an optional network-disabled Python sandbox for calculations; the author reports about **39 tokens/s** for Qwen3.5-2B using eight threads on an Apple M3 Max.
  - **What the demo does not establish:** Its own comparison with native llama.cpp covers older Qwen3 variants, not a Qwen3.5 head-to-head. The author warns that these small models can confidently get facts wrong, and [said in the launch discussion](https://news.ycombinator.com/item?id=50673018) that the engine's source code had not yet been published. The displayed throughput is a setup-specific claim, not a general browser-versus-native result.
- **Streaming MoE experts from SSD:** In a [November 28 Show HN debut](https://news.ycombinator.com/item?id=50678956), the [ramgod repository](https://github.com/Ri4dH/ramgod) describes prefetching selected experts into the macOS page cache while llama.cpp performs model computation. In the author's 8 GB M1 test, gpt-oss-20b ran at **3.66 tokens/s** versus **0.72 tokens/s** with the best llama.cpp settings the author found; the project is Apple-Silicon-only for now, and its README says models that fit in RAM run faster with ordinary GPU-backed llama.cpp.

## Community

- **Analysis — editable illustrations:** In a [November 28 essay](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/), Simon Willison shares an iterative SVG-poster experiment and argues that code-generated graphics are easier to edit element by element than flat image-model output. He notes the SVG needed manual visual feedback because his AI Studio workflow did not render it for the model; this is his design judgment and experiment, not a new model release or a comparative benchmark.
