---
title: Black Forest Labs launches FLUX 3.1 Image for generation and targeted edits
date: 2026-12-04 06:04:26 +0900
kind: Daily brief
summary: FLUX 3.1 Image adds mask-based editing and a fast API; Salesforce publishes a speech-to-action model, MiniMax previews M4, and Rex opens its terminal to everyone.
figures:
  - value: "3 seconds"
    label: Black Forest Labs' claimed FLUX 3.1 Image generation time at 1 MP
    url: https://bfl.ai/blog/flux-3-1
  - value: "44.9%"
    label: Salesforce's reported SOV-Omni-1-Mini resolution rate on tau-Voice 2.0
    url: https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini
  - value: "2.74T"
    label: Total parameters stated in MiniMax's M4 technical-report summary
    url: https://github.com/MiniMax-AI/MiniMax-M4
sources:
  - title: Introducing FLUX 3.1 Image
    url: https://bfl.ai/blog/flux-3-1
    outlet: Black Forest Labs
  - title: "Welcome Salesforce SOV-Omni-1-Mini: An Open-Weight Speech Understanding & Reasoning Model"
    url: https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini
    outlet: Salesforce / Hugging Face
  - title: MiniMax-M4
    url: https://github.com/MiniMax-AI/MiniMax-M4
    outlet: MiniMax / GitHub
  - title: Rex is now available to everyone
    url: https://www.superlogical.com/updates/rex-available-to-everyone
    outlet: Superlogical
---

## TOP 3

1. [Black Forest Labs launched FLUX 3.1 Image](https://bfl.ai/blog/flux-3-1) with mask-based editing and API access.
2. [Salesforce published SOV-Omni-1-Mini](https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini), an open-weight speech model designed for voice agents.
3. [MiniMax introduced M4](https://github.com/MiniMax-AI/MiniMax-M4), a multimodal model whose weights are not yet released.

## Models

- **Fast generation with localized edits:** In its [December 3 announcement](https://bfl.ai/blog/flux-3-1), Black Forest Labs introduced FLUX 3.1 Image for text-to-image generation and image editing. Developers can use a mask to confine an edit to a selected area, specify bounding boxes or colors, and supply multiple reference images. The company offers fast and quality API modes, priced at **$0.015** and **$0.030 per 1 MP image**, respectively, with input images included. It claims **1 MP output in 3 seconds** and output up to **16 MP in under 15 seconds**; these are the vendor's stated timings, not a guarantee for every request or deployment. The article describes licensing weights for customization, not a public download of this model's weights, and its quality comparisons do not establish an independent performance ranking across all image tasks.
- **Speech input for tool-using assistants:** In its [December 3 release](https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini), Salesforce described Apache-2.0-licensed SOV-Omni-1-Mini, which combines a speech encoder and Gemma 4 31B backbone for speech-to-action and speech-to-speech workflows. It supplies an initial voice-agent harness; Salesforce reports **44.9%** scenario resolution on the simulated tau-Voice 2.0 benchmark, not a measured success rate on live customer calls.
- **Multimodal model announced before the weights:** In its [December 3 repository announcement](https://github.com/MiniMax-AI/MiniMax-M4), MiniMax described M4 as a mixture-of-experts model with **2.74T total parameters**, **66B active parameters per token** and a **1M-token context window**. Its repository says the weights will be released soon, so this is a technical preview rather than an available open-weight download; the performance statements are MiniMax's own.

## Tools & Open Source

- **Terminal sessions across devices:** In its [December 3 announcement](https://www.superlogical.com/updates/rex-available-to-everyone), Superlogical removed the Rex waitlist and made its macOS terminal client available without an account. Its server runs on Linux, Windows and FreeBSD, and its CLI can start commands, wait on them and capture output for agent workflows. The company says the product is free; it does not describe the application as open source.
