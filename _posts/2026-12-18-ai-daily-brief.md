---
title: Mistral previews Nano and Flash in its new Mistral 5 family
date: 2026-12-18 06:02:59 +0900
kind: Daily brief
summary: Mistral previews two open-weight models; Anthropic opens a catalog of unconfirmed biology conjectures, while MCP, PyTorch and OpenCode ship developer changes.
figures:
  - value: "95B (7B active)"
    label: Mistral's stated parameter count for Mistral 5 Nano
    url: https://mistral.ai/news/mistral-5/
  - value: "up to $100 million"
    label: Anthropic's stated grant funding for research on Claude Conjectures
    url: https://www.anthropic.com/conjectures
  - value: "2.44×"
    label: PyTorch's measured native-Metal attention speed versus MPSGraph on M5 Pro across its bf16 test shapes
    url: https://pytorch.org/blog/pytorch-2-16-release/
sources:
  - title: Mistral 5. Nano and Flash
    url: https://mistral.ai/news/mistral-5/
    outlet: Mistral
  - title: Introducing Claude Conjectures
    url: https://www.anthropic.com/conjectures
    outlet: Anthropic
  - title: Release 2.6.0
    url: https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.6.0
    outlet: Model Context Protocol / GitHub
  - title: PyTorch 2.16 Release Blog
    url: https://pytorch.org/blog/pytorch-2-16-release/
    outlet: PyTorch Foundation
  - title: "Goodbye Electron: Native Desktop and Web on Rune"
    url: https://opencode.ai/changelog/v2.6.0
    outlet: OpenCode
  - title: OpenCode v2.6.0 release
    url: https://github.com/anomalyco/opencode/releases/tag/v2.6.0
    outlet: OpenCode / GitHub
---

## TOP 3

1. [Mistral previewed Nano and Flash](https://mistral.ai/news/mistral-5/) as the first models in its Mistral 5 family.
2. [Anthropic opened Claude Conjectures](https://www.anthropic.com/conjectures/), a catalog of biology leads generated with Claude agents for scientists to test.
3. [PyTorch released 2.16](https://pytorch.org/blog/pytorch-2-16-release/) with new distributed, serving and Apple Silicon capabilities.

## Models

- **Two preview models, with license and evidence limits:** In its [December 17 announcement](https://mistral.ai/news/mistral-5/), Mistral introduced Mistral 5 Nano (**95B parameters, 7B active**) and Flash (**422B, 24B active**), developed with NVIDIA. It says preview weights and hosted access are available, with API rates of **$0.105 input / $0.30 output** per million tokens for Nano and **$0.21 input / $0.60 output** for Flash. The weights use Mistral's Ecosystem Open-Weight 5 license, which the company describes as modified MIT with restrictions for high-revenue users and model hosters; they are not presented as unrestricted MIT releases. Mistral reports a **40.4** Artificial Analysis Intelligence Index score for Flash and preliminary malicious-cyber refusal rates of **97.7% to 100%** across benchmarks, but those comparisons and safety results are the company's account; external red teaming is ongoing. Preview status and the announcement do not establish production reliability or independent results across other workloads.

## Agentic AI & Agent Skills

- **Biology leads, not validated discoveries:** Anthropic's [December 17 introduction](https://www.anthropic.com/conjectures) says Claude agent teams helped assemble an open catalog of several hundred candidate biology conjectures from public data, with **up to $100 million** in grants for outside scientists to investigate them. Anthropic explicitly says these claims have not been confirmed experimentally; it reports preliminary laboratory evidence for four separate cases, not confirmation of the catalog as a whole.

## MCP & Plug-in

- **Experimental events and skills in the SDK:** The Model Context Protocol [TypeScript SDK 2.6.0 release](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.6.0), published December 17, adds experimental server-event subscriptions by polling, push or webhook, pollable tool tasks, and skills served through `extensions: [skills]`; its `attach()` API is deprecated.

## Tools & Open Source

- **Distributed and serving changes:** The PyTorch Foundation's [December 17 PyTorch 2.16 release](https://pytorch.org/blog/pytorch-2-16-release/) adds a Mooncake transport backend, opt-in TLS for parts of distributed coordination, and ahead-of-time compilation for serving; native Metal attention is **2.44×** faster than MPSGraph across its measured bf16 shapes on M5 Pro, according to PyTorch. The release notes warn that the TLS additions are not a complete security guarantee.
- **A desktop runtime migration:** OpenCode's [December 17 v2.6.0 changelog](https://opencode.ai/changelog/v2.6.0), corroborated by its [dated release](https://github.com/anomalyco/opencode/releases/tag/v2.6.0), says its desktop and embedded web UI now use the Rust-based Rune runtime instead of Electron; existing GUI plugins need migration to its Psychoscript path, and some embedded-web browsers require newer versions.
