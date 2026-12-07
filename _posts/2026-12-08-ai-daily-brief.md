---
title: Cohere introduces open-weight Transcribe 2 speech models
date: 2026-12-08 06:03:10 +0900
kind: Daily brief
summary: Cohere announces two open-weight speech recognition models; Hugging Face publishes harness-adapter training results and llama.cpp updates Vulkan attention.
figures:
  - value: "2B"
    label: Parameters in Cohere Transcribe 2, according to Cohere
    url: https://cohere.com/blog/transcribe-2
  - value: "450M"
    label: Parameters in Transcribe 2 Nano, according to Cohere
    url: https://cohere.com/blog/transcribe-2
  - value: "42 of 50"
    label: SWE-bench Pro hard tasks solved in at least one of three tries by Hugging Face's Hermes Agent adapter in its two-hour-per-attempt evaluation
    url: https://huggingface.co/blog/harness-adapters-for-all
sources:
  - title: "Cohere Transcribe 2: Open-Weight Speech Recognition"
    url: https://cohere.com/blog/transcribe-2
    outlet: Cohere
  - title: Cohere Transcribe 2 model card
    url: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
    outlet: Cohere Labs / Hugging Face
  - title: Cohere Transcribe 2 Nano model card
    url: https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
    outlet: Cohere Labs / Hugging Face
  - title: Harness Adapters for All, Now!
    url: https://huggingface.co/blog/harness-adapters-for-all
    outlet: Hugging Face
  - title: Release b13053
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b13053
    outlet: llama.cpp / GitHub
---

## TOP 3

1. [Cohere announced Transcribe 2 and Transcribe 2 Nano](https://cohere.com/blog/transcribe-2), open-weight speech recognition models.
2. [Hugging Face published harness-adapter training results](https://huggingface.co/blog/harness-adapters-for-all) for open-weight coding agents.
3. [llama.cpp updated Vulkan flash attention](https://github.com/ggml-org/llama.cpp/releases/tag/b13053) in a new release.

## Models

- **Open-weight speech recognition:** In its [December 7 announcement](https://cohere.com/blog/transcribe-2), Cohere introduced Transcribe 2 (**2B parameters**) and Transcribe 2 Nano (**450M**), with weights under Apache 2.0 on [the main model card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) and [Nano's card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano). Both support **14 languages**, word-level timestamps, automatic language detection, and verbatim or clean transcripts. The announcement describes self-hosted and managed deployment; the model card says its Transformers support is on the main branch and will be in a future release, so a published PyPI release is not established here. Cohere's accuracy and throughput comparisons are its own evaluations, not independent validation across all recording conditions. The Hub repositories were created before the December 7 announcement, so this dates the announcement, not the first appearance of the weights.

## Agentic AI & Agent Skills

- **Adapters trained inside agent harnesses:** In its [December 7 article](https://huggingface.co/blog/harness-adapters-for-all), Hugging Face describes LoRA adapters trained for six harnesses while retaining each harness's tool loop. In the publisher's two-hour-per-attempt SWE-bench Pro hard-task comparison, its Hermes Agent adapter solved **42 of 50** tasks in at least one of three tries, versus **36** for the base model; this is a reported evaluation under that setup, not a general claim about every harness or task.

## Tools & Open Source

- **Vulkan attention changes:** The [December 7 llama.cpp b13053 release](https://github.com/ggml-org/llama.cpp/releases/tag/b13053) changes flash-attention split reduction and grouped-query handling for MLA on Vulkan. Its release notes report faster decode microbenchmarks on an RTX 5090 but results within noise for one RTX 4070 test; they do not establish a uniform gain across GPUs or workloads.
