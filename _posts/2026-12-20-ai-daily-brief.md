---
title: MCP Python SDK adds client OAuth and provisional Agent Skills support
date: 2026-12-20 06:33:10 +0900
kind: Daily brief
summary: The MCP Python SDK expands authentication and extension support; LangChain describes persistent agents, while a small local agent monitor reaches Show HN.
sources:
  - title: Release v2.4.0 - New OAuth client, Skills, extensions API, and middleware
    url: https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0
    outlet: Model Context Protocol Python SDK
  - title: Patterns for building persistent agents
    url: https://blog.langchain.com/patterns-for-building-persistent-agents/
    outlet: LangChain
  - title: Patchbay
    url: https://github.com/ktataa/patchbay
    outlet: ktataa on GitHub
  - title: Show HN - A live map of what your agents are doing
    url: https://news.ycombinator.com/item?id=50964416
    outlet: Hacker News
  - title: MIT + NO CLAUDE License (MITNC-1.0) discussion
    url: https://news.ycombinator.com/item?id=50966598
    outlet: Hacker News
---

## TOP 3

1. The [MCP Python SDK released v2.4.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0), extending client authentication and experimental integrations.
2. [LangChain laid out patterns for persistent agents](https://blog.langchain.com/patterns-for-building-persistent-agents/) that wake, remember and delegate work.
3. A [Show HN submission introduced Patchbay](https://news.ycombinator.com/item?id=50964416), a local view of coding-agent sessions.

## Agentic AI & Agent Skills

- **Persistent-agent patterns:** In its [December 19 article](https://blog.langchain.com/patterns-for-building-persistent-agents/), LangChain describes composing Slack watch mode, scheduled heartbeats, goals, memory consolidation and asynchronous subagents with LangSmith Managed Agents; these are implementation patterns in its own product, not a new agent standard.

## MCP & Plug-in

- **A fuller Python client:** The [December 18 UTC release of MCP Python SDK v2.4.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0) adds built-in client OAuth flows for browser, web-app and service use, plus token storage and refresh. It also adds provisional Agent Skills serving and consumption, public extension points for custom methods, and client/server middleware; the former OAuth client provider is deprecated. Python 3.10 support is dropped and Python 3.11 or later is required. The release labels Skills, extensions and middleware provisional: it does not establish that these APIs are stable or that every MCP client supports them.

## Tools & Open Source

- **Local agent-session map:** [Patchbay, shown on Hacker News on December 19](https://news.ycombinator.com/item?id=50964416), [says its repository](https://github.com/ktataa/patchbay) reads existing Claude Code and Codex transcripts to display sessions, subagents and tool activity in a local browser, without controlling the agents.

## Community

- **Licensing discussion, not a legal ruling:** In a [December 19 Hacker News thread](https://news.ycombinator.com/item?id=50966598), developers debate whether a vendor-excluding software license qualifies as open source and whether its restrictions on AI training would be enforceable; the comments establish disagreement, not a court decision.
