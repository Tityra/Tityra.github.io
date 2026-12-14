---
title: OpenAI rolls out Skydive for live desktop control in ChatGPT
date: 2026-12-15 06:02:41 +0900
kind: Daily brief
summary: OpenAI begins a limited macOS rollout of its live computer-use interface; DeepSeek updates Flash for agent tasks, while LangChain and open-source developers ship agent and training tools.
figures:
  - value: "2 minutes"
    label: OpenAI's reported average Skydive time per OSWorld 2.1 task, versus 11 minutes for its prior computer use
    url: https://openai.com/index/meet-skydive/
  - value: "61.1"
    label: DeepSeek's own Terminal-Bench 4.1 score for V4.1-Flash-1214 in the Claude Code harness
    url: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
sources:
  - title: Meet Skydive
    url: https://openai.com/index/meet-skydive/
    outlet: OpenAI
  - title: DeepSeek API Change Log
    url: https://api-docs.deepseek.com/updates
    outlet: DeepSeek
  - title: DeepSeek-V4.1-Flash-1214 model card
    url: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
    outlet: DeepSeek / Hugging Face
  - title: How we rebuilt LangSmith Chat into a persistent agent
    url: https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent
    outlet: LangChain
  - title: Grad repository
    url: https://github.com/gradiated/grad
    outlet: Gradiated / GitHub
  - title: "Show HN: Grad – open-source post-training stack for developers"
    url: https://news.ycombinator.com/item?id=50893397
    outlet: Hacker News
  - title: Skill Validator repository
    url: https://github.com/skillland-io/skill-validator
    outlet: Skillland / GitHub
  - title: "Show HN: An open-source linter for SKILL.md where every rule quotes the docs"
    url: https://news.ycombinator.com/item?id=50889337
    outlet: Hacker News
  - title: Skydive discussion
    url: https://news.ycombinator.com/item?id=50895017
    outlet: Hacker News
---

## TOP 3

1. [OpenAI began rolling out Skydive](https://openai.com/index/meet-skydive/), a voice-and-text interface that can act in desktop apps while the user watches.
2. [DeepSeek updated V4.1 Flash](https://api-docs.deepseek.com/updates) for parallel tool calls and computer-use tasks.
3. [LangChain combined LangSmith Chat with Engine](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent) for persistent trace analysis and follow-up work.

## Models

- **Flash update, not a new API name:** In its [December 14 change log](https://api-docs.deepseek.com/updates), DeepSeek says V4.1-Flash-1214 is live on web, app and API through the existing `deepseek-flash` name at unchanged API pricing. It attributes shorter task times to parallel tool calls at comparable output length. Its [model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) reports **61.1** on Terminal-Bench 4.1 using the Claude Code harness; these are DeepSeek's results, not an independent guarantee for another agent.

## Agentic AI & Agent Skills

- **Live screen, voice and cursor control:** In its [December 14 introduction](https://openai.com/index/meet-skydive/), OpenAI says Skydive is rolling out in the ChatGPT desktop app for macOS to Pro users outside the EEA, UK and Switzerland and to Business Premium users globally. Unlike a screenshot-at-a-time loop, it streams desktop video to the model; users can speak or type, interrupt it, adjust cursor speed, and review certain actions before they happen. OpenAI reports about **2 minutes** per OSWorld 2.1 task versus **11 minutes** for its earlier computer-use feature, with similar accuracy in that evaluation. It says screen images, video and microphone audio are not retained, but flagged sessions may retain a text transcript, screen summary and action record. The announcement does not establish that every app responds at the measured speed, and this is not a Windows or universal Pro rollout.
- **Chat becomes an ongoing agent workspace:** In its [December 14 engineering account](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent), LangChain says it unified LangSmith Chat with Engine so users can ask it to inspect production traces, build evaluators and datasets, and set ongoing alerts and follow-ups, including through Slack.

## Tools & Open Source

- **Post-training stack for task-specific models:** [Grad's repository](https://github.com/gradiated/grad), [posted to Show HN December 15 KST](https://news.ycombinator.com/item?id=50893397), offers a CLI, training recipes and self-hosting paths for building and deploying specialized models from production traces. The README's cost and performance comparisons are the project's claims, not independently verified results.
- **Source-annotated skill linting:** The [Skill Validator repository](https://github.com/skillland-io/skill-validator), [posted to Show HN December 14](https://news.ycombinator.com/item?id=50889337), describes a CLI for linting agent `SKILL.md` files across Claude Code, Codex and Cursor; it pairs rules with cited specification or vendor guidance.

## Community

- **Discussion about desktop control:** In a [December 15 KST Hacker News thread](https://news.ycombinator.com/item?id=50895017), commenters debated whether voice direction suits exploratory work and whether giving a cloud agent access to a personal desktop is acceptable. Those are concerns raised by participants, not measured product limitations.
