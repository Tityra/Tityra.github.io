---
title: Google releases Gemini Transcribe models for live and long-form speech
date: 2026-12-11 06:03:34 +0900
kind: Daily brief
summary: Google launches streaming and batch transcription models; Zyphra releases a diffusion language model, while agent-rule testing and local inference gain updates.
figures:
  - value: "8 hours"
    label: Maximum batch audio duration for Gemini Transcribe 1, according to Google
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
  - value: "1,000"
    label: Maximum custom vocabulary terms per request for Google's Gemini Transcribe models
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
  - value: "2.1×"
    label: Zyphra's maximum reported speedup over autoregressive decoding with the same weights
    url: https://www.zyphra.com/our-work/zaya1.5-8b-diffusion
sources:
  - title: "Accurate, robust transcription for real-world audio"
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
    outlet: Google
  - title: "ZAYA1.5-8B-Diffusion: Fast Agentic Diffusion"
    url: https://www.zyphra.com/our-work/zaya1.5-8b-diffusion
    outlet: Zyphra
  - title: "RuleCheck"
    url: https://github.com/moelsaka01/rulecheck
    outlet: RuleCheck / GitHub
  - title: "Show HN: RuleCheck – does Claude Code follow your Claude.md and AGENTS.md?"
    url: https://news.ycombinator.com/item?id=50842441
    outlet: Hacker News
  - title: "Release b13146"
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b13146
    outlet: llama.cpp / GitHub
---

## TOP 3

1. [Google released Gemini Transcribe Live 1 and Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) for streaming and batch speech recognition.
2. [Zyphra introduced ZAYA1.5-8B-Diffusion](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion), an open-weight diffusion language model for agent tasks.
3. [RuleCheck surfaced on Show HN](https://news.ycombinator.com/item?id=50842441) as a tool for testing coding-agent instruction compliance.

## Models

- **Live calls and long recordings have different models:** In its [December 10 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/), Google introduced Gemini Transcribe Live 1 for streaming voice agents and phone audio, and Gemini Transcribe 1 for prerecorded audio of up to **8 hours**. The batch model supplies word-level timestamps; speaker separation supports up to **8 speakers** only for recordings shorter than **15 minutes**. Both models accept up to **1,000** custom vocabulary terms per request. Google says developers can use them through Google AI Studio and the Gemini API now, while consumer availability varies by product: the Gemini app and YouTube are available today, with Chrome and Antigravity still rolling out. Its accuracy and processing-speed comparisons are reported by Google; the announcement does not establish independent performance on a particular customer's audio, and its speaker-separation limit does not extend to the full eight-hour input.
- **Diffusion for agent workloads:** [Zyphra's December 10 ZAYA1.5-8B-Diffusion announcement](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) describes an Apache-licensed model with **8.8B total** and **1.3B active parameters** that drafts and verifies tokens with shared weights. In Zyphra's own tests it reaches **61.1%** on SWE-bench Verified and decodes up to **2.1 times** faster than autoregressive decoding of those same weights; these are publisher-reported results under its setup, not an independent cross-model speed ranking.

## Agentic AI & Agent Skills

- **Testing whether repository rules stick:** [RuleCheck's repository](https://github.com/moelsaka01/rulecheck), [posted by its author to Show HN on December 10](https://news.ycombinator.com/item?id=50842441), describes compiling checkable `CLAUDE.md` and `AGENTS.md` rules into deterministic checks, comparing Claude Code runs with and without those instructions, and generating hooks and CI checks for rules it finds ignored. Its README describes a workflow, not an independently verified compliance improvement.

## Tools & Open Source

- **Local MoE inference cache:** The [December 10 llama.cpp b13146 release](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) moves MoE cache lookup and filling inside the compute graph. Its notes do not report a measured speedup.
