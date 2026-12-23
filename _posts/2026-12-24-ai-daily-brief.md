---
title: Z.ai publishes GLM-5.4 weights and introduces its Loop Transformer
date: 2026-12-24 01:08:48 +0900
kind: Daily brief
summary: Z.ai puts GLM-5.4 weights and deployment guidance online; a new Apple Silicon inference engine surfaces, while developers debate Claude's refusals.
figures:
  - value: "754B"
    label: Total parameters listed for GLM-5.4 on Z.ai's Hugging Face model page
    url: https://huggingface.co/zai-org/GLM-5.4
  - value: "23.19 GiB"
    label: Inferrax author's measured peak footprint for its Mistral 5 configuration on an M5 Max
    url: https://github.com/erfanzar/inferrax/blob/main/BENCHMARKS.md
sources:
  - title: GLM-5.4 model card
    url: https://huggingface.co/zai-org/GLM-5.4
    outlet: Z.ai on Hugging Face
  - title: GLM-5.4 commit history
    url: https://huggingface.co/zai-org/GLM-5.4/commits/main
    outlet: Z.ai on Hugging Face
  - title: GLM-5.4 developer guide
    url: https://docs.z.ai/guides/llm/GLM-5.4
    outlet: Z.ai
  - title: Inferrax repository
    url: https://github.com/erfanzar/inferrax
    outlet: erfanzar on GitHub
  - title: Inferrax benchmark methodology
    url: https://github.com/erfanzar/inferrax/blob/main/BENCHMARKS.md
    outlet: erfanzar on GitHub
  - title: "Show HN: Inferrax"
    url: https://news.ycombinator.com/item?id=51022963
    outlet: Hacker News
  - title: "Tell HN: Claude Is Stopping My Everything"
    url: https://news.ycombinator.com/item?id=51019938
    outlet: Hacker News
---

## TOP 3

1. [Z.ai put GLM-5.4 weights on Hugging Face](https://huggingface.co/zai-org/GLM-5.4/commits/main) and documented the model's new architecture and API.
2. [Inferrax appeared on Show HN](https://news.ycombinator.com/item?id=51022963) as an Apple Silicon inference server for sparse models.
3. A [Tell HN discussion](https://news.ycombinator.com/item?id=51019938) drew developer complaints about Claude refusing authorized work.

## Models

- **GLM-5.4 weights and a different execution design:** Z.ai's [model repository](https://huggingface.co/zai-org/GLM-5.4) received its initial GLM-5.4 commit on [December 23](https://huggingface.co/zai-org/GLM-5.4/commits/main). Its [developer guide](https://docs.z.ai/guides/llm/GLM-5.4) describes a Loop Transformer that reuses 28 layers of the GLM-5 base model in two iterations, alongside sparse attention and KV-cache changes. The model page lists **754B** total parameters and deployment paths through SGLang, vLLM, TokenSpeed and Transformers; the guide lists image and video inputs, a **1M-token** context and access through the API and GLM Coding Plan. Z.ai describes broader coding and visual-work capabilities, but its model card does not provide a new GLM-5.4 technical report or independent evaluation of those claims; it links to an earlier GLM-5 report. The Hugging Face repository existed before this window, so the dated event here is the GLM-5.4 weight commit, not the repository's creation.

## Tools & Open Source

- **Selective expert residency on Mac:** [Inferrax, shown on Hacker News on December 23](https://news.ycombinator.com/item?id=51022963), [says its repository](https://github.com/erfanzar/inferrax) serves MLX SafeTensors checkpoints through a Rust/Metal engine with OpenAI- and Anthropic-compatible endpoints. Its [author-run benchmarks](https://github.com/erfanzar/inferrax/blob/main/BENCHMARKS.md) report a **23.19 GiB** peak footprint for a Mistral 5 sparse-model configuration on an M5 Max; this is not an independently reproduced measurement, and the runtime is text-only and macOS/Apple Silicon-only.

## Community

- **Discussion, not a verified product change:** In a [December 23 Tell HN thread](https://news.ycombinator.com/item?id=51019938), a developer says Claude refused their protocol-fuzzing work; commenters debate reliance on hosted AI and self-hosting alternatives. The thread documents the complaint, not the cause or frequency of refusals.
