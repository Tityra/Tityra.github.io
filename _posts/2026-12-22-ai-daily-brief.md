---
title: Anthropic launches Claude Opus 5.6 and Sonnet 5.6 with guarded access
date: 2026-12-22 08:22:00 +0900
kind: Daily brief
summary: Anthropic releases two Claude models with new safeguards; OpenAI opens GPT-Ada to selected Voyager partners and introduces a restricted cyber model.
figures:
  - value: "57.6%"
    label: Claude Opus 5.6 on FrontierCode 2.0 Main at xhigh effort, in Anthropic's comparison
    url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
  - value: "$4 / $20"
    label: Anthropic's Opus 5.6 API input/output prices per million tokens
    url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
sources:
  - title: Introducing Claude Opus 5.6 and Claude Sonnet 5.6
    url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
    outlet: Anthropic
  - title: Introducing OpenAI Voyager
    url: https://openai.com/index/voyager/
    outlet: OpenAI
  - title: Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak
    url: https://openai.com/index/introducing-gpt-6-2-cyber/
    outlet: OpenAI
  - title: Pi Roam
    url: https://pi.dev/roam
    outlet: Pi
  - title: Pi Roam discussion
    url: https://news.ycombinator.com/item?id=50993391
    outlet: Hacker News
  - title: Release v2.4.1 - Bounded JSON decoding, elicitation lists, and Rich logging
    url: https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1
    outlet: Model Context Protocol Python SDK
---

## TOP 3

1. [Anthropic released Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) for coding, analysis and visual work.
2. [OpenAI introduced Voyager](https://openai.com/index/voyager/), giving selected partners access to GPT-Ada.
3. [OpenAI introduced GPT-6.2 Cyber](https://openai.com/index/introducing-gpt-6-2-cyber/) for approved security researchers.

## Models

- **Two Claude releases, with limits on some work:** Anthropic's [December 21 launch](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) makes Opus 5.6 and Sonnet 5.6 available through the Claude Platform and major cloud providers; Sonnet 5.6 becomes the default on the free Claude plan. Anthropic lists the same per-token prices as their predecessors: **$4 input / $20 output** per million tokens for Opus and **$2 / $10** for Sonnet. On Anthropic's published FrontierCode 2.0 Main comparison at xhigh effort, Opus scores **57.6%** and Sonnet **52.1%**; those are vendor-reported results, not a promise of performance on a particular codebase. Thinking is always on for both models, so requests to turn it off error; Anthropic recommends a low-effort migration path for users of Sonnet 5.5 without thinking. Anthropic also says safeguards may redirect requests in biology, cybersecurity, LLM pretraining and cryptography to an earlier model, including some legitimate requests flagged by mistake. It does not claim those controls are perfectly selective, nor that the benchmark comparisons cover every workload.
- **GPT-Ada for selected partners:** OpenAI's [December 21 Voyager announcement](https://openai.com/index/voyager/) names GPT-Ada as the program's first model, available to participating organizations via Codex, API and partner platforms. The company reports results in chip design and GPU-kernel optimization, but says access begins with a small group and can vary by use case; this is not a general public model launch.
- **Restricted cyber model:** OpenAI's [December 21 GPT-6.2 Cyber announcement](https://openai.com/index/introducing-gpt-6-2-cyber/) offers the model to selected Daybreak Red customers, including through Amazon Bedrock, for authorized vulnerability research and patching; Daybreak Blue is expanding testing of other cyber-critical models. OpenAI attributes its exploit and patching results to its own evaluations and describes additional access controls, not an unrestricted API release.

## Agentic AI & Agent Skills

- **Shared agent workspace in alpha:** [Pi Roam](https://pi.dev/roam), [discussed on Hacker News on December 21](https://news.ycombinator.com/item?id=50993391), brings the Pi coding-agent workflow into desktop and browser apps with shared state and per-person roles. Its project page calls it an alpha and says its optional Radius connection service is paid; users can bring their own infrastructure.

## MCP & Plug-in

- **Bounded MCP request handling:** The [December 21 MCP Python SDK v2.4.1 release](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1) changes Streamable HTTP JSON decoding to reject excessive nesting before model validation, bounds multi-select elicitation values at **1,000** items and truncates formatted Rich log messages. The release also revises onboarding documentation.
