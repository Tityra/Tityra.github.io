---
title: Aegis introduces a local manuscript checker for invented citations
date: 2026-11-30 06:04:00 +0900
kind: Daily brief
summary: A local academic-integrity checker leads a builder-focused day; llama.cpp adds MiniCPM5 MoE support, WebBrain surfaces its browser agent, and developers debate agent quota reporting.
figures:
  - value: "14"
    label: Detection modules claimed by the Aegis developer for its local pipeline
    url: https://github.com/sunilgentyala/aegis-integrity
sources:
  - title: "GitHub - sunilgentyala/aegis-integrity: AEGIS Academic Integrity Checker"
    url: https://github.com/sunilgentyala/aegis-integrity
    outlet: Sunil Gentyala / GitHub
  - title: "Show HN: Aegis, a local-first checker for invented citations in manuscripts"
    url: https://news.ycombinator.com/item?id=50689765
    outlet: Sunil Gentyala / Hacker News
  - title: "Release b12847"
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b12847
    outlet: llama.cpp / GitHub
  - title: "Show HN: WebBrain – Open-source browser agent for local LLMs"
    url: https://news.ycombinator.com/item?id=50684551
    outlet: WebBrain / Hacker News
  - title: "GitHub - webbrain-one/webbrain: Open-source AI browser agent"
    url: https://github.com/webbrain-one/webbrain
    outlet: WebBrain / GitHub
  - title: "Google Antigravity ACP using custom-agent consumes 4x quota per token"
    url: https://news.ycombinator.com/item?id=50686688
    outlet: Hacker News
  - title: "Bug report: custom-agent quota use in Antigravity CLI"
    url: https://github.com/google-antigravity/antigravity-cli/issues/1890
    outlet: Antigravity CLI / GitHub
---

## TOP 3

1. [Aegis's developer presented a local manuscript-integrity checker](https://news.ycombinator.com/item?id=50689765) on November 29.
2. [llama.cpp added MiniCPM5 MoE support](https://github.com/ggml-org/llama.cpp/releases/tag/b12847) in a November 29 prerelease.
3. [WebBrain's builders showed their browser agent](https://news.ycombinator.com/item?id=50684551) working with local model servers.

## Agentic AI & Agent Skills

- **Browser agent with a model choice:** In its [November 29 Show HN introduction](https://news.ycombinator.com/item?id=50684551), WebBrain points to an [open-source Chrome and Firefox extension](https://github.com/webbrain-one/webbrain) that puts an agent beside the current page for reading, clicking and multi-step workflows. Its README lists Ollama and llama.cpp servers alongside cloud APIs and a managed default; the presentation is new to Show HN, not a claim that the repository was created that day.

## Tools & Open Source

- **Citation checking on the user's machine:** In a [November 29 Show HN post](https://news.ycombinator.com/item?id=50689765), Aegis's developer introduced a [local-first academic-integrity toolkit](https://github.com/sunilgentyala/aegis-integrity) with a CLI, browser app and MCP server. Its pipeline claims **14 detection modules**, including invented-citation checks and AI-writing signals; the README describes a sample with invented DOIs and offers an offline mode. Online checks can transmit reference metadata to Crossref, DataCite or OpenAlex, whereas the author's offline mode makes no such calls.
  - **What it does not establish:** Its plagiarism comparison uses a corpus supplied by the user, not a live crawl, and reports when none is loaded. The developer calls results supporting signals for human review, not misconduct findings; the repository's example and test claims are not an independent assessment of detection accuracy.
- **Another local inference architecture:** The [November 29 llama.cpp b12847 prerelease](https://github.com/ggml-org/llama.cpp/releases/tag/b12847) adds MiniCPM5 MoE conversion and model support and clarifies startup options for that model on DSpark. The notes describe compatibility work, not a measured speed improvement.

## Community

- **Discussion — opaque agent quotas:** A [November 29 Hacker News thread](https://news.ycombinator.com/item?id=50686688) revisited an [earlier Antigravity CLI bug report](https://github.com/google-antigravity/antigravity-cli/issues/1890) alleging higher quota use for a custom ACP agent. Commenters disagreed about the service's terms and whether related blocking behavior was clearly signalled; the thread is evidence of developer concern, not independent confirmation of the reporter's measurements or of commenters' other claims.
