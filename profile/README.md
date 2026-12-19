<div align="center">

<img src="../assets/veasel-labs-avatar-v3.png" alt="Veasel Labs pixel-art weasel avatar emblem" width="144">

# Veasel Labs: Precision engineering for the agentic era

Single compiled V runtime, Vulpi native desktop shell, SolidJS + OpenTUI, and self-hosted runner architecture with fail-closed OS sandboxing and multi-harness freedom.

[veasel.dev](https://www.veasel.dev/) · [Veasel Code](https://github.com/veasel-labs/veasel) · [Releases](https://github.com/veasel-labs/veasel/releases) · [Plugin & Preset Catalog](https://github.com/veasel-labs/agent-toolkit) · [Self-Hosted](https://github.com/veasel-labs/veasel-self-hosted) · [Enterprise Adoption](https://github.com/veasel-labs/veasel/issues/new?template=enterprise-adoption.yml) · [Discord](https://discord.gg/bR5VyATgka) · [Discussions](https://github.com/veasel-labs/veasel/discussions) · [Sponsor](https://github.com/sponsors/ulises-jeremias)

[![Veasel Code CI](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml)
[![Self-Hosted CI](https://github.com/veasel-labs/veasel-self-hosted/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/veasel-self-hosted/actions/workflows/ci.yml)
[![Website CI](https://github.com/veasel-labs/website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/website/actions/workflows/ci.yml)
[![Latest preview](https://img.shields.io/github/v/release/veasel-labs/veasel?include_prereleases&label=Veasel%20Code%20preview)](https://github.com/veasel-labs/veasel/releases)
[![Website](https://img.shields.io/badge/website-veasel.dev-090A0D)](https://www.veasel.dev/)

</div>

Veasel Labs builds open-source developer and operations software in [V](https://vlang.io/) for individuals, home labs, and teams: one compiled core runtime serving Desktop, Terminal, HTTP/SSE, and Self-Hosted deployments with explicit trust boundaries and zero vendor lock-in.

## Architecture & Guarantees

| Dimension | Shipped Baseline (`v0.150.0-next.0`+) | Engineering Basis |
| :--- | :--- | :--- |
| **Core Runtime** | Single compiled **V 0.5.3** binary (`veasel`) | SQLite WAL storage + resumable SSE `EventBus` serving CLI, TUI, Desktop, and `--self-hosted` |
| **Desktop & TUI** | **Vulpi** native WebView + **SolidJS + OpenTUI** | Shared `/v1/*` API, 5 curated themes (`meadow`/Daylight, `dusk`/Obsidian, `grove`, `ember`, `iris`) |
| **Execution Containment** | Fail-closed 3-OS sandboxing | `VEASEL_SHELL_SANDBOX=require` and `VEASEL_MCP_STDIO_SANDBOX=require` via Bubblewrap, Seatbelt, and AppContainer+Job |
| **Multi-Harness Freedom** | BYO local CLIs + 200+ model presets | Claude Code, OpenAI Codex, OpenCode, Cursor, Antigravity, Copilot, Muse, Pi, Goose, Aider, Qwen, plus local Ollama/vLLM/llama.cpp |
| **Benchmarks & Evals** | Reproducible telemetry & **ATIF-v1.8 Evals** | `veasel eval` (`pass@k`, `pass^k`) and transparent hardware-pinned reports on [veasel.dev/benchmarks](https://www.veasel.dev/benchmarks/) |

## Ecosystem

| Repository | Focus |
| :--- | :--- |
| **[`veasel-labs/veasel`](https://github.com/veasel-labs/veasel)** | Core V runtime, **Focus Studio 3.0**, **Mission Control 2.0**, **CoW Rope Code IDE**, **SolidJS + OpenTUI**, **HD-2D World & Creative/Social Studios**, **ATIF-v1.8 Evals**, and versioned HTTP/SSE API |
| **[`veasel-labs/website`](https://github.com/veasel-labs/website)** | [**veasel.dev**](https://www.veasel.dev/): product home, field guide ([TUI](https://www.veasel.dev/docs/tui/), [Desktop](https://www.veasel.dev/docs/desktop/), [Self-Hosted](https://www.veasel.dev/docs/self-hosted/), [MCP](https://www.veasel.dev/docs/mcp/)), [benchmarks](https://www.veasel.dev/benchmarks/), [evals](https://www.veasel.dev/evals/), and [downloads](https://www.veasel.dev/downloads/) |
| **[`veasel-labs/veasel-self-hosted`](https://github.com/veasel-labs/veasel-self-hosted)** | Self-hosted deployment kit: multi-arch OCI Docker images, Caddy TLS + SSE proxy, Helm chart, systemd units, SQLite WAL backup/restore, and homelab/cloud manifests |
| **[`veasel-labs/agent-toolkit`](https://github.com/veasel-labs/agent-toolkit)** | **Veasel Plugin & Preset Catalog**: provenance-verified registry (`registry.yaml`), SHA-pinned skills and MCP server presets, and generated client manifests |
| **[`veasel-labs/aur-package`](https://github.com/veasel-labs/aur-package)** | Arch Linux AUR packaging (`veasel-code-bin` and `veasel-desktop-bin`) tracking immutable Linux releases |
| **[`veasel-labs/homebrew-tap`](https://github.com/veasel-labs/homebrew-tap)** | macOS Homebrew tap (`brew tap veasel-labs/tap`) with `veasel-code` and `veasel-desktop` casks |
| **[`veasel-labs/.github`](https://github.com/veasel-labs/.github)** | Governance, cross-repository release acceptance, funding metadata, security policy, and shared community health defaults |

## Core Documents

- **[`ADR-0002`](https://github.com/veasel-labs/veasel/blob/main/docs/adr/ADR-0002-vulpi-native-hybrid-architecture.md)**: Vulpi native hybrid desktop architecture and IPC model
- **[`PRODUCT_VISION.md`](https://github.com/veasel-labs/veasel/blob/main/docs/PRODUCT_VISION.md)**: Unified product direction across Individuals, Home Labs, and Teams
- **[`DESIGN_SYSTEM.md`](https://github.com/veasel-labs/veasel/blob/main/docs/DESIGN_SYSTEM.md)**: Canonical **Veasel Obsidian / Daylight** precision-instrument design system
- **[`SECURITY_THREAT_MODEL.md`](https://github.com/veasel-labs/veasel/blob/main/docs/SECURITY_THREAT_MODEL.md)**: Trust boundaries, fail-closed OS sandboxing, and threat model
- **[`benchmarking.md`](https://github.com/veasel-labs/veasel/blob/main/docs/benchmarking.md)**: Benchmark methodology, footprint separation, and ATIF-v1.8 evaluation rules
- **[`veasel.dev`](https://www.veasel.dev/)**: Documentation, benchmarks, and verified preview downloads

## Current Baseline & Active Roadmap

We separate shipped capabilities clearly from active roadmap work:

- **Shipped (`v0.150.0-next.0`+ baseline)**:
  - **Focus Studio 3.0**: Auto working context, mid-thread provider/model switch, ArrowUp recall, `>=32 KiB` paste attachments, Shift-click multi-model worktree fan-out, and Split/Unified word diffs.
  - **Mission Control 2.0**: 4-layout Ops Kanban (`Board`, `List`, `Table`, `Timeline`), Saved Views, QA rejection loop-backs, `@mention` trigger preview, 4-mode active-run steering, unified `/v1/autopilots` (cron/CI/HMAC webhooks, replay, auto-pause), governance circuit breakers, and live CLI quota telemetry.
  - **CoW Rope Code IDE**: Native V copy-on-write rope editor engine with full-repo search, Explorer CRUD, `ImagePreview`, multi-lane SVG commit DAG, Git push, and `gh` PR creation.
  - **SolidJS + OpenTUI**: Native terminal client and Vulpi Desktop UI sharing one versioned `/v1/*` contract.
  - **HD-2D World & Creative/Social Studios**: Global Assistant (`Ctrl+Shift+A`), `/projects` 8-tab workbench, 11-stage Creative Studio, draft-first Social Studio, Durable People, and Cozy Open-World MMO HD-2D World (4 districts + Creative Atelier).
  - **ATIF-v1.8 Evals**: `veasel eval` harness with deterministic trajectories and `pass@k` / `pass^k` reporting.
  - **Self-Hosted & Runner Nodes**: `veasel serve --self-hosted`, 5-tier RBAC, passwordless 6-digit email magic-code, PKCE `--remote` CLI pairing, OIDC + trusted proxy, AES-256-GCM sealed secrets, Shared Fleets, and `veasel node register|run|autostart`.
- **In active development**: Bidirectional Slack Socket Mode / Discord Gateway chat ops bridges, distributed P2P runtime pool capability routing (`veasel runtime join` / `runtime_selector`), local-first `.veasel/team/` sync, and signed macOS/Windows desktop installers.

## Engineering Principles & Community

- Keep the native V core small, fast, and inspectable by reusing V's standard library.
- Enforce explicit, fail-closed trust boundaries for providers, processes, filesystems, and plugins.
- Preserve local-first ownership and multi-harness freedom without proprietary lock-in.
- Publish reproducible benchmarks with exact hardware, workload definitions, and methodology.
- Welcome constructive, respectful contributions across code, docs, packaging, and security.

Start with the [contribution guide](https://github.com/veasel-labs/veasel/blob/main/CONTRIBUTING.md) and review our [security policy](https://github.com/veasel-labs/veasel/blob/main/SECURITY.md).

## Enterprise Adoption & Community Support

- **Self-Hosted & Organization Evaluations**: Use the [Enterprise Adoption & Deployment Support](https://github.com/veasel-labs/veasel/issues/new?template=enterprise-adoption.yml) form to share non-sensitive deployment requirements and questions (never post credentials, tokens, or confidential host/network details).
- **Community & Q&A**: Join [GitHub Discussions](https://github.com/veasel-labs/veasel/discussions) for architecture and usage discussions, or [Discord](https://discord.gg/bR5VyATgka) for community chat.
- **Sponsorship**: Support ongoing open-source work via [GitHub Sponsors](https://github.com/sponsors/ulises-jeremias).
