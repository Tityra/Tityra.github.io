---
title: OpenAI posts model-produced Birch–Swinnerton-Dyer manuscripts with a stated gap
date: 2026-12-21 06:15:26 +0900
kind: Daily brief
summary: OpenAI publishes a new batch of model-produced mathematics manuscripts with an explicit limit on its rank result; two local-inference projects ship developer-facing updates.
figures:
  - value: "4"
    label: Manuscripts in OpenAI's December 19 Birch–Swinnerton-Dyer-related batch
    url: https://github.com/openai/math/blob/main/history.md#december-19-2026
sources:
  - title: OpenAI mathematics manuscript release history
    url: https://github.com/openai/math/blob/main/history.md#december-19-2026
    outlet: OpenAI
  - title: OpenAI mathematics repository readme
    url: https://github.com/openai/math/blob/main/README.md
    outlet: OpenAI
  - title: Add December 19 mathematics manuscripts and Lean formalizations
    url: https://github.com/openai/math/commit/da599f2cecbc41da346df8a6f7af76ef37f27771
    outlet: OpenAI on GitHub
  - title: Hypura v0.3.6 — Configurable Prefill Batch (ubatch) in macOS Settings
    url: https://github.com/lschaffer/hypura/releases/tag/v0.3.6
    outlet: lschaffer on GitHub
  - title: chonk.cpp v1.2.1
    url: https://github.com/V3sr/chonk.cpp/releases/tag/v1.2.1
    outlet: V3sr on GitHub
---

## TOP 3

1. [OpenAI added Birch–Swinnerton-Dyer-related manuscripts](https://github.com/openai/math/blob/main/history.md#december-19-2026) to its model-produced mathematics collection, while stating a limit on the result.
2. [Hypura updated its macOS local-inference settings](https://github.com/lschaffer/hypura/releases/tag/v0.3.6) for configurable prefill batches.
3. [chonk.cpp shipped a Windows launch fix](https://github.com/V3sr/chonk.cpp/releases/tag/v1.2.1) and flagged a Linux binary compatibility issue.

## Models

- **Research outputs, not a verified theorem or a model launch:** OpenAI's [December 19 mathematics batch](https://github.com/openai/math/blob/main/history.md#december-19-2026), [committed on December 20 UTC](https://github.com/openai/math/commit/da599f2cecbc41da346df8a6f7af76ef37f27771), contains four manuscripts claiming results on the Birch–Swinnerton-Dyer rank conjecture, related elliptic-curve questions and Tate–Shafarevich groups. OpenAI explicitly says its claimed rank result over the rationals **does not determine the leading coefficient in general**; it describes a full formula only for narrower cases or over global function fields. The [repository's own readme](https://github.com/openai/math/blob/main/README.md) says the manuscripts are outputs of an unnamed, unreleased internal model, are at different stages of verification and may contain errors where unformalized. These are published claims for mathematical scrutiny, not independent confirmation of the conjecture or an available model for developers.

## Tools & Open Source

- **Prefill control on Apple Silicon:** The [December 20 Hypura v0.3.6 release](https://github.com/lschaffer/hypura/releases/tag/v0.3.6) adds a prefill-batch selector to its macOS app for full-GPU, hybrid Metal/NVMe and partial-offload inference; its release notes describe smaller settings for memory-constrained machines and larger settings for cold prefills.
- **Windows fix, Linux caveat:** The [December 19 UTC chonk.cpp v1.2.1 release](https://github.com/V3sr/chonk.cpp/releases/tag/v1.2.1) removes an OpenSSL DLL dependency that caused a Windows launch failure and adds a DLL check to release CI. Its maintainers warn that the Linux prebuilt binaries may use instructions absent on some CPUs; a source fix is on `main` but not in this release's Linux archives.
