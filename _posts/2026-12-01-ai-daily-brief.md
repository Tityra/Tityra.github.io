---
title: Mistral releases an open multimodal embedding model for images, video and text
date: 2026-12-01 06:03:54 +0900
kind: Daily brief
summary: Mistral's Clipstral leads a day of open model releases from IBM and Ai2, alongside new agent and evaluation tools.
figures:
  - value: "1.24B"
    label: Parameters in Mistral's Clipstral embedding model
    url: https://mistral.ai/news/mistral-multimodal-embed/
  - value: "18.49 pages/s"
    label: Granite Docling V2 500M throughput on a single GPU, in IBM's own test
    url: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
  - value: "1,707"
    label: Intermediate Olmicro checkpoints released, according to Ai2
    url: https://huggingface.co/blog/allenai/olmicro
sources:
  - title: Introducing Mistral Multimodal Embed
    url: https://mistral.ai/news/mistral-multimodal-embed/
    outlet: Mistral
  - title: "Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion"
    url: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
    outlet: IBM Granite / Hugging Face
  - title: "Introducing Olmicro: Small, efficient hybrid models built in the open"
    url: https://huggingface.co/blog/allenai/olmicro
    outlet: Ai2 / Hugging Face
  - title: "Show HN: Symphony – sandboxed coding agents you manage like tickets"
    url: https://news.ycombinator.com/item?id=50699367
    outlet: Symphony developer / Hacker News
  - title: "GitHub - skorokithakis/symphony: A self-hosted web UI that runs your coding agent on tickets"
    url: https://github.com/skorokithakis/symphony
    outlet: Symphony / GitHub
  - title: "AutoFA: Towards Targeted AI Improvement"
    url: https://huggingface.co/blog/nvidia/autofa
    outlet: NVIDIA / Hugging Face
---

## TOP 3

1. [Mistral released Clipstral](https://mistral.ai/news/mistral-multimodal-embed/), an open embedding model that places image, video and multilingual text in a shared search space.
2. [IBM introduced Granite Docling V2](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models) for structured conversion of document pages.
3. [Ai2 released the Olmicro model family](https://huggingface.co/blog/allenai/olmicro) with training artifacts for research.

## Models

- **One embedding space across media:** In its [November 30 announcement](https://mistral.ai/news/mistral-multimodal-embed/), Mistral released Clipstral, an Apache-2.0-licensed **1.24B-parameter** model with weights and inference code for embedding images, video clips and multilingual text. Its intended jobs include cross-modal retrieval, classification and dataset curation: a text query can retrieve media, while the shared embeddings also let images or clips serve as queries. Mistral says it preserves native image and video resolution and aspect ratio and accepts text without a fixed length limit.
  - **What the comparison establishes:** Mistral evaluated Clipstral against **14** open-weight encoders across **37** benchmarks, choosing each model's best tested input resolution and transform. It reports the strongest image and video retrieval results among the models in its comparison with up to **4B** parameters; the same article identifies larger models that score higher on particular tasks. These are Mistral's own benchmark results, not an independently established ranking or a measurement of end-to-end search performance in a deployed collection.
- **Document conversion models:** In its [November 30 release article](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models), IBM introduced Apache-2.0-licensed Granite Docling V2 **2B** and **500M** vision-language models for turning pages into structured DocLang, convertible to Markdown, HTML or JSON. IBM reports **18.49 pages/s** for the smaller model on a single GPU; that is its own throughput measurement, not a cross-hardware guarantee.
- **Small research models:** In its [November 30 announcement](https://huggingface.co/blog/allenai/olmicro), Ai2 released five Olmicro base models from **275M** to **2.7B** parameters, along with training data, code, evaluations and **1,707** intermediate checkpoints. Ai2 says the hybrid recurrent-attention family supports context lengths up to **64K** tokens; its comparative scores are the team's own evaluations.

## Agentic AI & Agent Skills

- **Ticket-based coding agents:** In a [November 30 Show HN introduction](https://news.ycombinator.com/item?id=50699367), Symphony's developer presented a [self-hosted ticket interface](https://github.com/skorokithakis/symphony) that clones a repository for a coding agent, posts its reply to the ticket and resumes the same session after a user's response. The README says its bubblewrap sandbox is Linux-only; a Mac trial runs without that sandbox, a material limitation to the project's isolation claim.

## Tools & Open Source

- **Failure analysis beyond a score:** In a [November 30 article](https://huggingface.co/blog/nvidia/autofa), NVIDIA introduced AutoFA, an open-source toolkit that examines failed evaluation trajectories with a taxonomy-based agentic judge and a second review pass. Its examples distinguish model behavior from harness or task-grader faults; the article's failure shares and proposed interventions are the authors' analysis of their evaluated runs, not general failure rates.
