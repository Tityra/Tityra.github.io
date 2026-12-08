---
title: Google introduces Nano Banana 3 with object-level image editing
date: 2026-12-09 06:03:50 +0900
kind: Daily brief
summary: Google's new image model emphasizes editable layers and targeted revisions; the MCP TypeScript SDK adds extensions and opt-in tracing, while Ai2 releases scientific-search embeddings.
figures:
  - value: "8K"
    label: Maximum optional image upscaling in Google's Nano Banana 3 announcement
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
  - value: "32,000"
    label: Maximum paper length in tokens described for Ai2's SPECTER3 embeddings
    url: https://huggingface.co/blog/allenai/specter3
sources:
  - title: Nano Banana 3 brings precise creative control to your images
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
    outlet: Google
  - title: Release 2.5.0
    url: https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.5.0
    outlet: Model Context Protocol / GitHub
  - title: "SPECTER3: Embeddings for scientific search and patent retrieval"
    url: https://huggingface.co/blog/allenai/specter3
    outlet: Ai2 / Hugging Face
  - title: Building Persistent Agents
    url: https://www.langchain.com/blog/building-persistent-agents
    outlet: LangChain
  - title: Post-quantum SSH on the Hub
    url: https://huggingface.co/blog/ssh-post-quantum
    outlet: Hugging Face
---

## TOP 3

1. [Google introduced Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) for targeted image edits and layered outputs.
2. [The MCP TypeScript SDK released version 2.5.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.5.0) with extensions and optional telemetry.
3. [Ai2 released SPECTER3](https://huggingface.co/blog/allenai/specter3), embedding models for scientific and patent retrieval.

## Models

- **Editing individual objects rather than regenerating a scene:** In its [December 8 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), Google introduced Nano Banana 3 with object isolation by tap, doodle or prompt; separation of a flat image into background, objects and text layers; transparent backgrounds; and editable SVG text and scene effects through the API or Google Flow. Google also describes improved consistency over successive edits, native 1K and 2K output and optional upscaling to **4K or 8K**. The model is rolling out across Google products and creative integrations; API use is on the paid tier, while AI Studio requires a paid API key or eligible subscription. Those product-specific conditions matter: the announcement does not say every editing feature is present in every product, nor does it give an independently evaluated measure of editing fidelity.

## Agentic AI & Agent Skills

- **A design framework, not a new agent release:** In [“Building Persistent Agents” (December 8)](https://www.langchain.com/blog/building-persistent-agents), LangChain describes agents that resume work across runs and proposes three design lenses—designed, observed and governed behavior—covering context management, evaluation and deterministic permissions.

## MCP & Plug-in

- **TypeScript SDK changes:** The [December 8 MCP TypeScript SDK 2.5.0 release](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.5.0) adds experimental client/server extensions, opt-in OpenTelemetry, and stricter `x-mcp-header` validation. It also adds `@opentelemetry/api` as a dependency, but tracing remains off unless enabled; these are SDK changes, not a new protocol specification.

## Tools & Open Source

- **Scientific retrieval models:** In its [December 8 SPECTER3 release article](https://huggingface.co/blog/allenai/specter3), Ai2 presents four embedding models for papers and patents plus SPECTER-Bench datasets and evaluation code. It says SPECTER3 can embed papers of up to **32,000 tokens** and uses task instructions, while its earlier SPECTER2 reads up to **512 tokens**; any retrieval comparisons in the article are the publisher's own evaluations.
- **SSH host-key rotation ahead:** [Hugging Face's December 8 notice](https://huggingface.co/blog/ssh-post-quantum) says it will rotate SSH host keys for Git, Spaces and Jobs at **09:00 UTC on December 9**. SSH users and CI jobs with pinned host keys should prepare the published new keys; HTTPS and token access are unaffected. The rotation had not yet occurred at this brief's publication time.
