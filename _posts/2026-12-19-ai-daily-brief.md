---
title: Google introduces Gemini Helium for high-volume coding and agent work
date: 2026-12-19 06:02:32 +0900
kind: Daily brief
summary: Google launches a faster, lower-cost Gemini model; OpenAI adds live video to its voice model, and PyTorch and vLLM distribute images through a new container registry.
figures:
  - value: "over 40% fewer"
    label: Output tokens for Gemini Helium versus Hydrogen at default thinking, according to Google
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
  - value: "$1.50 / $7.50"
    label: Google's Gemini Helium input and output prices per million tokens, respectively
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
  - value: "62% less"
    label: PyTorch nightly upload bytes in the PyTorch, vLLM and Hugging Face six-nightly comparison
    url: https://pytorch.org/blog/pytorch-and-vllm-partner-with-hugging-face-on-xet-optimized-container-images/
sources:
  - title: "Introducing Gemini Helium"
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
    outlet: Google
  - title: "Introducing GPT-Live-1.2 with full-duplex video"
    url: https://openai.com/index/introducing-gpt-live-1-2/
    outlet: OpenAI
  - title: "PyTorch and vLLM partner with Hugging Face on Xet-optimized container images"
    url: https://pytorch.org/blog/pytorch-and-vllm-partner-with-hugging-face-on-xet-optimized-container-images/
    outlet: PyTorch, vLLM and Hugging Face
---

## TOP 3

1. [Google introduced Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) for high-volume workloads and parallel agent tasks.
2. [OpenAI launched GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) with simultaneous video, speech input and speech output.
3. [PyTorch, vLLM and Hugging Face opened an Xet-backed container registry](https://pytorch.org/blog/pytorch-and-vllm-partner-with-hugging-face-on-xet-optimized-container-images/).

## Models

- **A faster model for frequent tool calls:** In its [December 18 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), Google introduced Gemini Helium for coding, parallel subagents and high-volume workflows, with API and AI Studio access and rollout across Antigravity, Gemini and eligible business and Search products. Google lists **$1.50 per million input tokens**, **$7.50 per million output tokens** and a **1 million-token context window**; it is also bringing back a minimal thinking setting for latency-sensitive API use. At the default setting, Google says Helium matches its Hydrogen model's top intelligence score while using **over 40% fewer output tokens**. Its internal live coding tests estimate **20% to 30%** lower cost at medium thinking and up to **two times** faster coding turns at xhigh. These are Google's own comparisons, not independent evidence of equivalent results across workloads; the announcement also says free Gemini users receive Helium through automatic model selection when appropriate, rather than unrestricted selection of the model.
- **Live video enters voice conversations:** OpenAI's [December 18 GPT-Live-1.2 announcement](https://openai.com/index/introducing-gpt-live-1-2/) says the model can process camera or shared-screen video while listening and speaking; it is available through the API and is the default ChatGPT voice model on Plus, Pro, Business and Enterprise plans. OpenAI warns that live video can miss quick movements, misread small text or claim a step was completed when it was not.

## Tools & Open Source

- **Chunked images, with a client-side caveat:** In a [December 18 joint post](https://pytorch.org/blog/pytorch-and-vllm-partner-with-hugging-face-on-xet-optimized-container-images/), PyTorch, vLLM and Hugging Face say the Xet-backed `cr.hf.co` registry now hosts PyTorch nightly and vLLM release/nightly images. Their six-nightly comparison found **62% fewer uploaded bytes** for PyTorch versus conventional gzip layers; the faster pull example used `hf containers pull`, while a standard Docker pull remains available but does not get its parallel-chunk download benefit.
