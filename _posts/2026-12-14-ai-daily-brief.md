---
title: PirateFace publishes a deterministic torrent packing standard for open-weight models
date: 2026-12-14 06:03:10 +0900
kind: Daily brief
summary: PirateFace specifies reproducible torrent infohashes for model files; two small open-source projects for CPU-only inference and AI video production surface on Show HN.
figures:
  - value: "56.6 tokens/s"
    label: Carillon's reported coding-task output on its rented 16-machine ring, with thinking enabled
    url: https://github.com/lucapersichini/carillon
sources:
  - title: Canonical Packing Standard (v1)
    url: https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md
    outlet: PirateFace / GitHub
  - title: Deterministic BitTorrent Infohashes for Open-Weight Models
    url: https://news.ycombinator.com/item?id=50876782
    outlet: Hacker News
  - title: Carillon repository
    url: https://github.com/lucapersichini/carillon
    outlet: Carillon / GitHub
  - title: "Show HN: Carillon, a 35B model split across CPU-only machines"
    url: https://news.ycombinator.com/item?id=50876783
    outlet: Hacker News
  - title: Mythra repository
    url: https://github.com/Subsidy2032/Mythra
    outlet: Mythra / GitHub
  - title: "Show HN: Mythra – AI Production Studio"
    url: https://news.ycombinator.com/item?id=50879890
    outlet: Hacker News
---

## TOP 3

1. [PirateFace published a canonical packing specification](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md) for reproducible BitTorrent infohashes of open-weight model files.
2. [Carillon surfaced on Show HN](https://news.ycombinator.com/item?id=50876783) as a prototype that distributes model inference across CPU-only machines.
3. [Mythra surfaced on Show HN](https://news.ycombinator.com/item?id=50879890) as a self-hosted workflow for making and editing AI-generated video.

## Tools & Open Source

- **The same model files, the same torrent identity:** PirateFace's [Canonical Packing Standard (v1)](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md), posted to [Hacker News on December 13](https://news.ycombinator.com/item?id=50876782), fixes choices that BitTorrent leaves to the packer: the root name, UTF-8 path sort order, piece size, padding-file names, hybrid v1/v2 layout and the encoded `info` dictionary. Its stated aim is for independent tools packing the same files to produce byte-identical `info` dictionaries and hence matching infohashes, so their seeders do not split into separate swarms merely because packers chose different layouts. The document includes an offline golden vector and two live torrent vectors; its conformance target is the project's reference hybrid builder. This is a specification for repeatable packing, **not** evidence that a downloaded model matches a publisher's original weights, nor a claim that unrelated BitTorrent clients already implement these rules. The project does not report measured distribution gains from adoption.
- **CPU-only inference, with prototype limits:** [Carillon's repository](https://github.com/lucapersichini/carillon), [posted on Show HN December 13](https://news.ycombinator.com/item?id=50876783), describes a Rust ring for running Qwen3.6-35B-A3B across ordinary x86-64 machines with a chat interface and coding agent. Its own rented 16-machine test reports **56.6 tokens/s** on coding tasks with thinking; the README says physical office PCs have not been tried and that one Linux Rust test fails.
- **Editable AI video pipeline:** [Mythra's repository](https://github.com/Subsidy2032/Mythra), [posted on Show HN December 14](https://news.ycombinator.com/item?id=50879890), describes a self-hosted workflow from premise and script through reference images, audio, video shots and editing, retaining alternative takes and allowing human review. It offers a mock mode without provider keys; real provider use needs credentials or local NVIDIA hardware, and the README cautions that model licenses vary.
