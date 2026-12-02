---
title: Ai2 releases MolmoWeb 2 with an open recipe for visual web agents
date: 2026-12-03 06:02:35 +0900
kind: Daily brief
summary: Ai2 opens its visual web-agent training stack; Mistral hosts GLM-5.4, while PyTorch and ServiceNow release multimodal tooling and evaluation updates.
figures:
  - value: "46.0%"
    label: Perfect completion on Odysseys for MolmoWeb 2 27B, in Ai2's evaluation
    url: https://huggingface.co/blog/allenai/molmoweb2
  - value: "1M"
    label: GLM-5.4 input context tokens supported on Mistral Cloud, according to Mistral
    url: https://mistral.ai/news/glm-5-4/
  - value: "213"
    label: Enterprise scenarios in ServiceNow's EVA-Multilingual release
    url: https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual
sources:
  - title: "Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning"
    url: https://huggingface.co/blog/allenai/molmoweb2
    outlet: Ai2 / Hugging Face
  - title: GLM 5.4 is now available on Mistral Cloud
    url: https://mistral.ai/news/glm-5-4/
    outlet: Mistral
  - title: "TorchCodec 1.0: The Media Layer of PyTorch"
    url: https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/
    outlet: PyTorch
  - title: Content authenticity and detection tools for generative AI transparency
    url: https://mistral.ai/news/content-authenticity/
    outlet: Mistral
  - title: "EVA-Bench Goes Multilingual: What English Scores Don't Tell You"
    url: https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual
    outlet: ServiceNow AI / Hugging Face
---

## TOP 3

1. [Ai2 released MolmoWeb 2](https://huggingface.co/blog/allenai/molmoweb2), a family of visual web agents with weights and training materials.
2. [Mistral Cloud added Z.ai's GLM-5.4](https://mistral.ai/news/glm-5-4/) for coding and agent workloads.
3. [PyTorch published TorchCodec 1.0](https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/) for media decoding and encoding.

## Models

- **Another model on Mistral Cloud:** In its [December 2 announcement](https://mistral.ai/news/glm-5-4/), Mistral said it is serving Z.ai's GLM-5.4 through EU regional endpoints with image input, function calling, context caching and up to **1M input tokens**. Mistral lists **$1.4 per million input tokens** and **$4.4 per million output tokens**; these are its hosted prices, not self-hosting costs.

## Agentic AI & Agent Skills

- **A web agent with its training stack:** In its [December 2 release](https://huggingface.co/blog/allenai/molmoweb2), Ai2 introduced MolmoWeb 2 visual agents from **4B to 27B** parameters that navigate websites through page images and ordinary browser controls. Ai2 released model weights, training data, a data-generation pipeline, training code and an evaluation harness; its recipe adds reinforcement learning on live websites after supervised training, rather than supplying only inference weights. In Ai2's own evaluation, the 27B model's perfect completion on the Odysseys browsing benchmark rose from **37.8% to 46.0%** after reinforcement learning, and its Online-Mind2Web task success rose from **64.8% to 75.3%**. These are reported benchmark results from Ai2's setup, not independent evidence that an agent will complete arbitrary real-world website workflows or avoid every unsafe action.

## Tools & Open Source

- **Media tensors in both directions:** The [December 2 PyTorch article](https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/) says TorchCodec **1.0** formalizes stable APIs for decoding video, audio and images to tensors and encoding tensors back to media. It also describes low-level decoding interfaces for custom pipelines and CPU or supported NVIDIA GPU paths; the announcement does not establish universal speed gains.
- **Output provenance controls:** In its [December 2 release](https://mistral.ai/news/content-authenticity/), Mistral introduced output watermarking and C2PA-style signed metadata alongside detection tools. Marking is on in Vibe, except for OCR and speech transcription models, but off by default in the API and Studio unless enabled; the two methods may not both apply to every output.
- **Voice-agent evaluation beyond English:** In a [December 2 article](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual), ServiceNow AI released EVA-Multilingual across **213** enterprise scenarios in **9** languages, with localized data and language-aware judging for entity recognition, grammatical usage and cross-language interactions. Its published system results are its own benchmark evaluations.
