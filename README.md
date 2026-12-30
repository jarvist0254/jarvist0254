## Thomas Jarvis

I maintain **[Herizon Linux](https://github.com/jarvist0254/herizon-linux)** and build Windows software for people who want to run AI on their own computers. I founded [JE Horizon](https://jehorizon.com/about/) in North Carolina, served in the U.S. Army National Guard and hold CompTIA Security+, Network+ and A+.

### [Herizon Linux](https://jehorizon.com/herizon-linux/) · Debian 13 with offline AI

On a laptop with no internet connection, you can search your files, ask a question about the manual or review a suggested terminal command before running it. The assistant works on a CPU. You can turn it off, too.

I maintain the desktop integration, packaging and build tools. We’re training a model for the built-in assistant and testing it on the hardware people already own. One recent [build fix](https://github.com/jarvist0254/herizon-linux/commit/63fe8ae05c30956f409d5496834dce45d1779d0e) preserves Debian file permissions when the source tree lives on a Windows drive.

**[Try RC3](https://jehorizon.com/herizon-linux/download/)** · [Read the release notes](https://jehorizon.com/herizon-linux/release-notes/) · [Browse the source](https://github.com/jarvist0254/herizon-linux) · [Use the manual](https://jehorizon.com/herizon-linux/manual/)

[SourceForge](https://sourceforge.net/projects/herizon-linux/files/stats/timeline?dates=2026-12-13+to+2026-12-28) recorded **1,239 project file downloads** from December 13–28, 2026. This counts files and can include repeat downloads.

**Community:** [Join the JE Horizon Discord][je-horizon-discord] for questions, benchmarks, and early access.

**Research devlog account:** [github.com/thron-j](https://github.com/thron-j) · **Portfolio:** [jarvist0254.github.io](https://jarvist0254.github.io) · **Company:** [jehorizon.com](https://jehorizon.com) · **Models:** [huggingface.co/tjarvis91](https://huggingface.co/tjarvis91) · **Social platform:** [bsideme.com](https://bsideme.com)

### [Pool Forge](https://jehorizon.com/poolforge/) · Windows 11

Pool Forge runs one local model across multiple NVIDIA graphics cards, even when the cards have different amounts of memory. In our demo, an RTX 5070 Ti and an RTX 5050 run Qwen3-32B together. Each card still has its own memory limit. Patent pending for GPU workload allocation.

**[Get Pool Forge on the Microsoft Store](https://apps.microsoft.com/detail/9PD4M5KH2TQC)** · [Hardware requirements](https://jehorizon.com/poolforge/#requirements) · [Illustrated guide](https://jehorizon.com/help/poolforge/how-to-use/)

### More [Windows apps](https://jehorizon.com/apps/)

| App | What it does | Built with |
|---|---|---|
| [Qovaryx](https://apps.microsoft.com/detail/9PM4GV91FGFC) | ETF portfolio rebalancing and Market Heat for Windows | Python, aiohttp, Electron, SQLite |
| [OmniHorizon AI CRM](https://apps.microsoft.com/detail/9NJSG0QJ7WCF) | Offline-first CRM with quotes, invoicing, inventory and barcode scanning | Python, SQLite, Ed25519 licensing |
| [ContractorDesk (Line)](https://apps.microsoft.com/detail/9NZQV4GSJTJH) | Back office for trade contractors, with a hosted [web desk](https://line.jehorizon.com/) | Next.js, Postgres, Fly.io, MSIX |
| [CutoverCheck](https://apps.microsoft.com/detail/9MWGM28H0KZC) | Read-only PC-migration check that proves copied files match by SHA-256 | C#, .NET, WinUI |
| [RevLatch](https://apps.microsoft.com/detail/9MTLXPDK0LLR) | Diffs revised PDF drawing sets and records a decision for each change | Python, PySide6 |
| [ScopeStamp](https://apps.microsoft.com/detail/9NGKPNG4KC03) | Turns extra work and approvals into a numbered change-order packet | Python, PySide6 |
| [FilePerch](https://apps.microsoft.com/detail/9NQXV7HD0MMX) | File search and storage review with hash-verified cleanup | Python, PySide6 |
| [PyRe GPU](https://apps.microsoft.com/detail/9MZPG0LSZS31) | Python script workbench with CPU, RAM and VRAM budgets and GPU routing | Python, PySide6, CUDA |
| [Wittlet](https://apps.microsoft.com/detail/9PD8F625136L) | Offline desktop AI companion running a local model sized to the PC | Python, GGUF runtime |

**Live on the web:** [jehorizon.com](https://jehorizon.com) (Cloudflare Pages and Workers) and [BsideMe](https://bsideme.com), a profile, business-page and community platform built with FastAPI, React, Postgres and Fly.io.

### Local AI research

I test models on local hardware and publish the results and limitations.

- **Crystallization.** This is my training-data technique. It condenses repeated patterns into a few weighted "crystal" rows that the model learns first, before the noisy replay data, and keeps them only if a held-out evaluation gate passes. The first shard compressed its source 24.3× into 4,602 rows. [First published 19 May 2026](https://github.com/thron-j/qovaryx-ai-research/blob/3fdbe7137db30287fb09c1ba99d9c9247f70adcf/research/legacy_brain_crystallization.md); the [current paper](https://jehorizon.com/research/legacy-brain-crystallization/) has the method and measurements.
- **[Compact models](https://huggingface.co/tjarvis91).** Base models from 50M to 3B parameters on a custom decoder and tokenizer, plus ten 50M task specialists.
- **Replay harness.** Paired historical replay with preregistered, hash-sealed hypotheses. It reports negative results plainly: nothing tested cleared the bar for real money.
- **Engineering factory.** Separate AI lanes handle spec, implementation, independent review and escalation. No lane reviews its own work.
- **Research devlog:** [qovaryx-ai-research](https://github.com/thron-j/qovaryx-ai-research)

### Open source

[herizon-linux](https://github.com/jarvist0254/herizon-linux) (Debian 13 distribution with offline AI, MIT) · [research](https://github.com/jarvist0254/research) (papers, citations and checkable scores) · [the-harness](https://github.com/jarvist0254/the-harness) (4-bay GPU chassis CAD and compute-fabric notes, Apache-2.0)

### Stack

Python · TypeScript · C# · PowerShell · SQL · PySide6/Qt · WinUI/.NET · FastAPI · Next.js/React · Postgres · SQLite · Cloudflare Workers/Pages · Fly.io · Docker · Stripe · PyTorch · Ollama/GGUF · MSIX packaging and signing

### Contact

Reach me through [jehorizon.com](https://jehorizon.com/support/).

## Attribution

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Original profile prose is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party badges, logos and linked materials retain their respective terms.

```bibtex
@misc{jarvis2026jarvist0254,
  author = {Jarvis, Thomas D.},
  title = {{Thomas Jarvis GitHub Profile}},
  organization = {JE Horizon LLC},
  year = {2026},
  url = {https://github.com/jarvist0254/jarvist0254}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju
