---
title: OpenAI adds mathematical manuscripts claiming proofs of major conjectures
date: 2026-12-13 06:03:40 +0900
kind: Daily brief
summary: OpenAI publishes new AI-produced mathematical manuscripts with verification caveats; LangChain reports an internal agent-routing result and a draft agent-behavior specification surfaces on Show HN.
figures:
  - value: "12"
    label: New manuscripts in OpenAI's December 12 mathematics repository update
    url: https://github.com/openai/math/blob/main/history.md
  - value: "42%"
    label: LangChain's reported reduction in average cost per Robin thread in its internal test
    url: https://www.langchain.com/blog/second-frontier-of-intelligence
sources:
  - title: OpenAI mathematics release history
    url: https://github.com/openai/math/blob/main/history.md
    outlet: OpenAI / GitHub
  - title: OpenAI mathematics repository README
    url: https://github.com/openai/math
    outlet: OpenAI / GitHub
  - title: The abc conjecture
    url: https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md
    outlet: OpenAI / GitHub
  - title: What It Actually Takes to Build on the Second Frontier of Intelligence
    url: https://www.langchain.com/blog/second-frontier-of-intelligence
    outlet: LangChain
  - title: Agent Instincts repository
    url: https://github.com/Nom-nom-hub/agent-instincts
    outlet: Nom-nom-hub / GitHub
  - title: "Show HN: Agent Instincts – judgment reflexes for AI coding agents"
    url: https://news.ycombinator.com/item?id=50866117
    outlet: Hacker News
  - title: The abc conjecture discussion
    url: https://news.ycombinator.com/item?id=50867875
    outlet: Hacker News
---

## TOP 3

1. [OpenAI added mathematical manuscripts](https://github.com/openai/math/blob/main/history.md) that claim results on the abc conjecture and other open problems; the claims still require scrutiny.
2. [LangChain reported a routing experiment](https://www.langchain.com/blog/second-frontier-of-intelligence) on its internal Robin agent.
3. [A draft Agent Instincts specification surfaced on Show HN](https://news.ycombinator.com/item?id=50866117).

## Agentic AI & Agent Skills

- **New claims, not settled theorems:** In its [December 12 release history](https://github.com/openai/math/blob/main/history.md), OpenAI says it added **12 manuscripts** spanning transcendence, Diophantine problems and the extended Riemann hypothesis for Dedekind zeta functions; the [abc manuscript's own description](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md) says it supplies a proof. OpenAI describes the collection as outputs from an unreleased internal model and [warns in the repository README](https://github.com/openai/math) that not all results have Lean formalizations and that unformalized work could contain errors. The announcement concerns a different research output from yesterday's GPT-6.3 Astra launch, and its claimed scope makes it the lead despite OpenAI also leading the previous brief. Neither the release history nor its manuscript description supplies independent mathematical validation; this brief does not assert that the conjectures have been proved.
- **Routing an internal agent:** In its [December 12 account](https://www.langchain.com/blog/second-frontier-of-intelligence), LangChain says it used production traces and evaluations to route requests from its Robin agent among models, reducing **average cost per thread by 42%** without a measurable quality drop in its own evaluation. That is a reported internal result, not an independently established saving for other agents.

## Tools & Open Source

- **A specification, not enforcement software:** The [Agent Instincts repository](https://github.com/Nom-nom-hub/agent-instincts), [posted to Show HN on December 12](https://news.ycombinator.com/item?id=50866117), defines YAML files and schemas for agent intervention rules, with examples for checking, stopping and escalating. Its README explicitly says the project is a draft specification and has no executable runtime or validation tool.

## Community

- **Discussion about verification:** In a [December 12 Hacker News thread](https://news.ycombinator.com/item?id=50867875) on OpenAI's mathematical manuscripts, commenters argued about how far Lean checking and review of formal statements establish confidence in the claimed results. The exchange is evidence of debate, not independent verification of any proof.
