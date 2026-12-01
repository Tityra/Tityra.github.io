---
title: Amazon releases Ergo, an open-weights model built for coding agents
date: 2026-12-02 06:03:46 +0900
kind: Daily brief
summary: Amazon's Ergo model leads a day of open agent research, speech recognition work, and practical developer tooling.
figures:
  - value: "55B"
    label: Active parameters per token in Amazon's Ergo model
    url: https://www.aboutamazon.com/amazon-ergo
  - value: "400+"
    label: Output tokens per second for Ergo on Bedrock, according to Amazon
    url: https://www.aboutamazon.com/amazon-ergo
  - value: "4B"
    label: Parameters in Ai2's DR-Tulu2-4B deep-research agent
    url: https://huggingface.co/blog/allenai/dr-tulu2
sources:
  - title: "Introducing Amazon Ergo: A fast, cost-effective open-weights model"
    url: https://www.aboutamazon.com/amazon-ergo
    outlet: Amazon Frontier Model Research
  - title: Amazon-FMR/Ergo model card
    url: https://huggingface.co/Amazon-FMR/Ergo
    outlet: Amazon / Hugging Face
  - title: "Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments"
    url: https://huggingface.co/blog/allenai/dr-tulu2
    outlet: Ai2 / Hugging Face
  - title: "Voxtral Transcribe 3: Under the hood."
    url: https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/
    outlet: Mistral
  - title: "Harness Engineering Through Configuration: What VAKRA Taught CUGA"
    url: https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra
    outlet: IBM Research / Hugging Face
  - title: OpenAI and AWS expand partnership at re:Invent
    url: https://openai.com/index/openai-aws-reinvent-2026/
    outlet: OpenAI
  - title: "TLX.ops: Bridging Kernel Research and Real-World Performance"
    url: https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/
    outlet: PyTorch
  - title: "Show HN: GoModel – an open-source AI gateway – LiteLLM alternative"
    url: https://news.ycombinator.com/item?id=50715415
    outlet: GoModel developer / Hacker News
  - title: "GitHub - ENTERPILOT/GoModel: AI gateway in Go"
    url: https://github.com/ENTERPILOT/GoModel
    outlet: GoModel / GitHub
  - title: "Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses"
    url: https://news.ycombinator.com/item?id=50717029
    outlet: Hacker News
---

## TOP 3

1. [Amazon released Ergo](https://www.aboutamazon.com/amazon-ergo), a downloadable coding-focused model also served through Bedrock.
2. [Ai2 released DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2) and a framework for training research agents against local simulated search environments.
3. [Mistral detailed Voxtral Transcribe 3](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/) and its multilingual transcription evaluations.

## Models

- **Amazon's coding model is downloadable, but large:** In its [December 1 announcement](https://www.aboutamazon.com/amazon-ergo), Amazon introduced Ergo, a mixture-of-experts reasoning model for software engineering and agent workflows. It has **1.1 trillion total parameters**, **55 billion active per token** and a **1M-token context window**; [the model card](https://huggingface.co/Amazon-FMR/Ergo) offers downloadable weights in several precisions under Amazon's own open-weights license, with the smallest listed download at **626 GB**. Bedrock is another route: Amazon lists **$1 per million input tokens**, **$3 per million output tokens**, and **over 400 output tokens per second** on its Trainium3 serving setup.
  - **What the evidence does and does not establish:** Amazon reports **74.2% on DeepSWE** and **65.4% on its internal FMR-Bench AI SWE**; those are its reported evaluations, with some other comparison entries drawn from independently run public leaderboards, not an independently verified ranking for Ergo. The model card says this release is **text-only**, has fixed reasoning effort and trails the strongest closed models on first-attempt accuracy. The Bedrock speed claim is specific to Amazon's deployment, not a self-hosted throughput promise; the forthcoming safety report is not yet a published result.
- **Speech recognition across languages:** In its [December 1 technical article](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/), Mistral described Voxtral Transcribe 3's Mini and Small variants, diarization and context biasing. It says the family supports **53 languages**; its comparisons on FLEURS are Mistral's own evaluations, not a general claim of best performance in every language or setting.

## Agentic AI & Agent Skills

- **Research-agent training without live search on every rollout:** In its [December 1 release](https://huggingface.co/blog/allenai/dr-tulu2), Ai2 introduced DR-Tulu2-4B and DR-Anything, which builds simulated search environments, questions and graders from document collections. Ai2 released weights, training infrastructure and environments; its reported benchmark gains and absence of a simulation-to-live-web gap are results from its own experiments.
- **Harness changes with the model held fixed:** In a [December 1 article](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra), IBM Research described configurable function calling, tool shortlisting and answer formatting for its CUGA agent on VAKRA. With GPT-OSS-120B held constant, IBM reports multihop task success rising from **19% to 52.8%**; it cautions that these are results on one benchmark and one model.

## Tools & Open Source

- **Cyber models through AWS:** In its [December 1 announcement](https://openai.com/index/openai-aws-reinvent-2026/), OpenAI said eligible AWS customers can access GPT-6 Cyber through Daybreak Red and that Bedrock Managed Agents for OpenAI is in public preview. GPT-6.2 Cyber on Bedrock is described as coming soon, not available now.
- **Reusable GPU kernels:** A [December 1 PyTorch article](https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/) introduced TLX.ops, a catalog covering matrix multiplication, attention, MoE and other operators with workload-derived validation shapes. Its authors report up to **1.4×** speedup for demonstrated GEMM kernels against vendor libraries, not a universal improvement.
- **An AI gateway revisits Show HN:** In a [December 1 Show HN post](https://news.ycombinator.com/item?id=50715415), GoModel's developer described additions since an earlier introduction, including an MCP proxy and an Anthropic-compatible API. The [MIT-licensed repository](https://github.com/ENTERPILOT/GoModel) describes provider routing, caching, budgets and audit logs; the developer's performance comparisons are not independently verified here.

## Community

- **Discussion — prompt-cache defaults:** A [December 1 Hacker News discussion](https://news.ycombinator.com/item?id=50717029) debated whether short-lived default API caches impose avoidable costs during coding-agent pauses. Commenters pointed to a longer-duration option and disputed whether the default is appropriate; their cost and provider-behavior assertions are discussion, not measurements established by this thread.
