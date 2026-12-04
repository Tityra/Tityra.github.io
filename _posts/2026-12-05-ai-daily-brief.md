---
title: Hugging Face details local and hosted deployment paths for Qwen 4
date: 2026-12-05 06:02:47 +0900
kind: Daily brief
summary: Hugging Face explains Qwen 4's multimodal architecture and deployment; MiniMax details its agent-training stack, while Anthropic examines capability measures and Ash targets edge robotics.
figures:
  - value: "1M"
    label: Qwen 4 native context tokens, according to Hugging Face and Qwen
    url: https://huggingface.co/blog/qwen4
  - value: "10,000"
    label: Accelerators in MiniMax's reported M4 training cluster
    url: https://huggingface.co/blog/MiniMaxAI/forge-v2
  - value: "1.51B"
    label: Parameters in Multiverse Computing's Ash-Droid model
    url: https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
sources:
  - title: "Welcome Qwen 4: Cutting-edge intelligence on-device"
    url: https://huggingface.co/blog/qwen4
    outlet: Hugging Face
  - title: Qwen/Qwen4-35B-A3B model card
    url: https://huggingface.co/Qwen/Qwen4-35B-A3B
    outlet: Qwen / Hugging Face
  - title: "Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4"
    url: https://huggingface.co/blog/MiniMaxAI/forge-v2
    outlet: MiniMax / Hugging Face
  - title: Measuring model capabilities for pacing the frontier
    url: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
    outlet: Anthropic
  - title: "Ash: a leading Physical AI model built for the edge"
    url: https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
    outlet: Multiverse Computing / Hugging Face
---

## TOP 3

1. [Hugging Face detailed Qwen 4 deployment](https://huggingface.co/blog/qwen4) across local runtimes and hosted inference.
2. [MiniMax explained Forge V2.0](https://huggingface.co/blog/MiniMaxAI/forge-v2), the reinforcement-learning infrastructure behind M4.
3. [Anthropic published a capability-pacing analysis](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) that questions using pretraining loss alone as a limit.

## Models

- **Qwen 4, from weights to running systems:** In its [December 4 technical article](https://huggingface.co/blog/qwen4), Hugging Face describes Qwen4-35B-A3B as a multimodal mixture-of-experts model accepting text, image and video input and producing text. It reports about **35B main parameters**, about **3.8B active per token**, a further **20.5B per-layer embedding parameters**, and a native **1M-token context window**. The [Qwen model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) makes the weights available under Apache-2.0. Hugging Face describes BF16 and FP8 checkpoints, quantized variants, and support in Transformers, llama.cpp, MLX, vLLM and SGLang, as well as hosted inference; its article also outlines fine-tuning and deployment routes rather than just publishing a benchmark table.
  - **What is not established:** The context specification is not a measured promise that every local device can serve a full **1M tokens**, and the article's benchmark comparisons are the publishers' reported evaluations rather than independent validation. The model repository's creation timestamp predates this article, so the dated news here is the **December 4** deployment write-up, not a claim that the weights first appeared that day.
- **A smaller vision-language-action model for robots:** In its [December 4 Ash article](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model), Multiverse Computing described Ash-Droid (**1.51B parameters**) and Ash-Libero (**1.46B**), compressed from a released **3.62B-parameter** robotic model. Its reported benchmark and latency comparisons are the company's own tests, including an edge-device configuration on which it says the original checkpoint did not fit.
- **Measuring model progress:** In a [December 4 article](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier), Anthropic published its pretraining-loss trend and argued that loss alone misses gains from reinforcement learning and could create incentives to shift capability growth into that stage. The curves from Anthropic and OpenAI use different datasets and units, the article says, so their absolute loss values are not directly comparable.

## Agentic AI & Agent Skills

- **Inside MiniMax's training system:** In its [December 4 Forge V2.0 article](https://huggingface.co/blog/MiniMaxAI/forge-v2), MiniMax described predictive rollout scheduling, separate vision-encoder capacity, checkpointing and an AFlow gateway for agent harnesses in its M4 reinforcement-learning stack. MiniMax says its development used a **10,000-accelerator** cluster; the article explains its system design, not an independently audited efficiency gain.
