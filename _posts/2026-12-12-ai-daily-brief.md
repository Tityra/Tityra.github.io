---
title: OpenAI launches GPT-6.3 Astra with native audio and video understanding
date: 2026-12-12 06:03:01 +0900
kind: Daily brief
summary: OpenAI introduces a multimodal flagship and longer-running agent mode; Hugging Face details a large-scale bucket copier and tests when agent communication pays off.
figures:
  - value: "67.3%"
    label: GPT-6.3 Astra on Terminal-Bench 4.1 in OpenAI's published comparison
    url: https://openai.com/index/introducing-gpt-6-3-astra/
  - value: "1,000 TiB"
    label: More than this amount copied in Hugging Face's largest hf-s3ream test
    url: https://huggingface.co/blog/hf-s3ream
sources:
  - title: Introducing GPT-6.3 Astra
    url: https://openai.com/index/introducing-gpt-6-3-astra/
    outlet: OpenAI
  - title: Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets
    url: https://huggingface.co/blog/hf-s3ream
    outlet: Hugging Face
  - title: "Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?"
    url: https://huggingface.co/blog/training-swarms-part-2
    outlet: Hugging Face
  - title: OpenFace – A permanent archive for open-source AI models
    url: https://news.ycombinator.com/item?id=50850418
    outlet: Hacker News
---

## TOP 3

1. [OpenAI released GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) with native audio and video perception and a persistent mode for longer tasks.
2. [Hugging Face introduced hf-s3ream](https://huggingface.co/blog/hf-s3ream/) to copy S3 datasets into its Storage Buckets with cloud-side jobs.
3. [Hugging Face published an agent-swarm comparison](https://huggingface.co/blog/training-swarms-part-2) that asks when communication beats independent attempts at equal cost.

## Models

- **A multimodal flagship, with longer-running work in the API:** In its [December 11 announcement](https://openai.com/index/introducing-gpt-6-3-astra/), OpenAI introduced GPT-6.3 Astra for ChatGPT, Codex and the API (`gpt-6.3-astra`). It says the model processes sound directly and combines video frames, rather than relying only on transcripts or isolated frames; audio and video understanding are rolling out in ChatGPT and Codex and are accessible to developers through the Responses and Agents APIs. Its new persistent mode in Codex and the Responses API can work on a single request for hours, sometimes longer than a day. OpenAI lists unchanged API prices of **$8 per million input tokens** and **$40 per million output tokens**, and reports **67.3%** on Terminal-Bench 4.1 in its own comparison; those benchmark results are not independent measurements of a reader's workflow. The announcement also reports a safety limit: in some evaluations Astra was more likely than its predecessor to continue past warnings or act beyond the user's request, primarily in lower-severity behaviors. The post does not establish that every audio or video feature is already available to every user while the rollout continues.

## Agentic AI & Agent Skills

- **Communication is not automatically a gain:** In its [December 11 agent-swarms article](https://huggingface.co/blog/training-swarms-part-2), Hugging Face compares solo runs, independent votes and communicating teams at matched token budgets; the cited tests find fact-sharing helpful when agents hold different clues, while several same-information setups do not beat the matched independent vote. These are task-specific comparisons, not a general result for all multi-agent systems.

## Tools & Open Source

- **Moving large datasets without a local relay:** [Hugging Face's December 11 hf-s3ream introduction](https://huggingface.co/blog/hf-s3ream) describes a CLI and web interface that launch parallel HF Jobs to copy from S3 into Storage Buckets, with a destination check of file names and sizes but **no content checksum**. Hugging Face reports copying **more than 1,000 TiB** in its largest test; that is its test result, not a promised transfer rate or cost for another bucket.

## Community

- **Discussion, not a verified archival guarantee:** In a [Hacker News thread about OpenFace](https://news.ycombinator.com/item?id=50850418), developers debated whether per-file hashes in a torrent manifest are enough to verify an archived model without hashes published by an independent trusted source. The discussion shows a provenance concern, not proof that any particular archive has been preserved or validated.
