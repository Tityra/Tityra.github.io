---
title: OpenAI and Anthropic disclose cryptographic weaknesses found with unreleased models
date: 2026-12-06 06:03:29 +0900
kind: Daily brief
summary: The two labs report weaknesses in existing cryptography without disclosing methods; llama.cpp ships a Vulkan vision-encoder change, while developers debate the limits of the disclosure.
figures:
  - value: "H1 2027"
    label: OpenAI and Anthropic's stated target for migrating their own systems to post-quantum cryptography
    url: https://openai.com/index/joint-statement-recent-advances-cryptography/
sources:
  - title: Joint statement from OpenAI and Anthropic on recent advances in cryptography
    url: https://openai.com/index/joint-statement-recent-advances-cryptography/
    outlet: OpenAI
  - title: Joint statement from Anthropic and OpenAI on recent advances in cryptography
    url: https://www.anthropic.com/news/joint-statement-cryptography
    outlet: Anthropic
  - title: Release b13017
    url: https://github.com/ggml-org/llama.cpp/releases/tag/b13017
    outlet: llama.cpp / GitHub
  - title: Joint statement from Anthropic and OpenAI on recent advances in cryptography — discussion
    url: https://news.ycombinator.com/item?id=50775641
    outlet: Hacker News
---

## TOP 3

1. [OpenAI and Anthropic disclosed cryptographic weaknesses](https://openai.com/index/joint-statement-recent-advances-cryptography/) found during tests of unreleased models.
2. [llama.cpp released a Vulkan vision-encoder change](https://github.com/ggml-org/llama.cpp/releases/tag/b13017/) for AMD GPUs.
3. [Developers debated the limited disclosure](https://news.ycombinator.com/item?id=50775641) and what security decisions it leaves unresolved.

## Models

- **Cryptography findings from unreleased model tests:** In their [December 5 joint statement](https://openai.com/index/joint-statement-recent-advances-cryptography/), [OpenAI and Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) say researchers at each lab separately found weaknesses in the underlying mathematics of some existing internet cryptography while testing unreleased models. They say they reported the findings to the US government, that the weaknesses do **not** affect NIST's post-quantum standards, and that they are **not an immediate threat to the public**. Both labs say they are moving up migration of their own systems to the first half of **2027**, with critical systems earlier, and adding safeguards to restrict assistance with attacks.
  - **What the statement does not establish:** The labs do not publish methods, name affected algorithms, give exact discovery timelines, or show a practical attack. The statement is evidence of the labs' findings and response, not independent verification of the findings or a claim that existing encryption has already been broken in practice.

## Tools & Open Source

- **Vulkan vision-path change:** The [December 5 llama.cpp b13017 release](https://github.com/ggml-org/llama.cpp/releases/tag/b13017) says it extends a Vulkan flash-attention shader and optimizes FP16 matrix multiplication for vision shapes on AMD RDNA3/4; the release provides no measured speedup.

## Community

- **Discussion, not a confirmed attack description:** In the [December 5 Hacker News thread](https://news.ycombinator.com/item?id=50775641), commenters dispute whether the labs should disclose which algorithms are affected and how defenders can assess the migration advice. Proposed attack mechanisms in the thread remain speculation, not findings established by the joint statement.
