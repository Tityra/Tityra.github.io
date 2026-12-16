---
title: LangChain releases raven-1 to evaluate long agent trajectories
date: 2026-12-17 06:03:33 +0900
kind: Daily brief
summary: LangChain introduces a trajectory evaluator with evidence spans; Anthropic expands a hardware-agent standard, while Hugging Face, PyTorch and a small UI tool ship developer-facing work.
figures:
  - value: "5 million tokens"
    label: Maximum trajectory length LangChain says raven-1's two-step process handles
    url: https://blog.langchain.com/how-we-built-raven-1-million-token-trajectories/
  - value: "450×"
    label: LangChain's claimed lower cost than Opus 5.5 in its internal trajectory-evaluation benchmark
    url: https://blog.langchain.com/raven-1-evaluating-agent-trajectories/
  - value: "up to 50×"
    label: Hugging Face's measured tokenizers 1.0 encode speedup against its 0.23 release
    url: https://huggingface.co/blog/tokenizers-v1-release
sources:
  - title: "raven-1: a model for evaluating agent trajectories"
    url: https://blog.langchain.com/raven-1-evaluating-agent-trajectories/
    outlet: LangChain
  - title: How we built raven-1 to evaluate million-token agent trajectories
    url: https://blog.langchain.com/how-we-built-raven-1-million-token-trajectories/
    outlet: LangChain
  - title: Advancing the Model Hardware Standard with Arm
    url: https://www.anthropic.com/news/model-hardware-standard-arm
    outlet: Anthropic
  - title: "tokenizers v1.0.0: Faster. Correct. Everywhere."
    url: https://huggingface.co/blog/tokenizers-v1-release
    outlet: Hugging Face
  - title: Publish tokenizers v1 blog post
    url: https://github.com/huggingface/blog/commit/cb343c7bea30e0658242ae1fab9fda66a01f92f7
    outlet: Hugging Face / GitHub
  - title: "Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names"
    url: https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/
    outlet: PyTorch
  - title: TasteLab repository
    url: https://github.com/posthog/tastelab
    outlet: PostHog / GitHub
  - title: "Show HN: TasteLab, iterative UI design with agents"
    url: https://news.ycombinator.com/item?id=50922646
    outlet: Hacker News
  - title: "Show HN: LocalGPT – a ChatGPT-style iOS/Android app for your own LLM server"
    url: https://news.ycombinator.com/item?id=50914919
    outlet: Hacker News
---

## TOP 3

1. [LangChain released raven-1](https://blog.langchain.com/raven-1-evaluating-agent-trajectories/) to assess complete agent runs and point reviewers to supporting evidence.
2. [Anthropic detailed work with Arm](https://www.anthropic.com/news/model-hardware-standard-arm) to connect agents to more physical devices through the Model Hardware Standard.
3. [Hugging Face released tokenizers 1.0](https://huggingface.co/blog/tokenizers-v1-release) with faster encoding and WebAssembly bindings.

## Models

- **An evaluator for the whole run:** In its [December 16 release](https://blog.langchain.com/raven-1-evaluating-agent-trajectories/), LangChain says raven-1 evaluates agent trajectories rather than isolated responses, answers multiple questions in one pass and returns evidence spans pointing to the messages and tool calls behind a judgment. It is available through LangSmith Online Evaluators and OpenRouter's System One API; its [technical account](https://blog.langchain.com/how-we-built-raven-1-million-token-trajectories/) describes a two-step process for trajectories of up to **5 million tokens**. In LangChain's own benchmark it reports **90% of Opus 5.5's accuracy at 450× lower cost**; that comparison is an internal result, not an independent measure of performance on other agents or questions. The announcement does not establish how reliably its evidence spans or judgments generalize beyond the evaluation tasks LangChain tested.

## Agentic AI & Agent Skills

- **Physical-device access remains a preview:** Anthropic's [December 16 announcement](https://www.anthropic.com/news/model-hardware-standard-arm) says Arm helped extend the Model Hardware Standard from individual equipment to networked device fleets and low-power sensors; it names work with robot, chip and cloud partners. Anthropic says the standard is still in research preview and that open sourcing is being prepared, not completed.

## Tools & Open Source

- **A tokenizer upgrade with migration limits:** Hugging Face's [December 16 tokenizers 1.0 post](https://huggingface.co/blog/tokenizers-v1-release), corroborated by its [dated source commit](https://github.com/huggingface/blog/commit/cb343c7bea30e0658242ae1fab9fda66a01f92f7), reports up to **50×** faster encoding than 0.23 in its tests and matching token IDs in **99.99%** of encodes in its parity survey. It adds WebAssembly bindings, but Hugging Face says the training API and some earlier features are not yet ported, and Transformers still uses 0.23.
- **Kernel traces mapped back to layers:** In a [December 16 PyTorch engineering post](https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/), contributors describe compile-time annotations that associate CUDA Graph kernels with PyTorch layer names in profiler traces; they say the feature requires CUDA 13.1 or newer and is still being integrated into inference frameworks.
- **Human review before an agent writes UI code:** The [TasteLab repository](https://github.com/posthog/tastelab), [posted to Show HN on December 17 KST](https://news.ycombinator.com/item?id=50922646), describes a local browser interface and MCP server for reviewing UI sketches, motion and copy variants, then returning structured feedback to a coding agent. The repository predates the Show HN post; this is a newly surfaced project, not a newly released version.

## Community

- **Discussion of self-hosted mobile chat:** In a [December 16 Show HN thread](https://news.ycombinator.com/item?id=50914919) about LocalGPT, developers asked whether its gateway is required to connect to an OpenAI-compatible server and whether long PDFs could exceed a model's context. A participant described the gateway as optional for direct endpoint use; the PDF question remained a question in the thread, not a demonstrated defect.
