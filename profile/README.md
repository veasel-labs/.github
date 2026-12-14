<div align="center">

<img src="../assets/veasel-labs-avatar-v3.png" alt="Veasel Labs pixel-art weasel avatar emblem" width="144">

# Veasel Labs — The development environment for the agentic era.

Native V + Vulpi desktop shell, Obsidian / Daylight workbench, and local-first engineering — with fail-closed OS sandboxing and multi-harness freedom.

[veasel.dev](https://www.veasel.dev/) · [Veasel Code](https://github.com/veasel-labs/veasel) · [Releases](https://github.com/veasel-labs/veasel/releases) · [Marketplace](https://github.com/veasel-labs/agent-toolkit) · [Discussions](https://github.com/veasel-labs/veasel/discussions)

[![Veasel Code CI](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml)
[![Website CI](https://github.com/veasel-labs/website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/website/actions/workflows/ci.yml)
[![Latest preview](https://img.shields.io/github/v/release/veasel-labs/veasel?include_prereleases&label=Veasel%20Code%20preview)](https://github.com/veasel-labs/veasel/releases)
[![Website](https://img.shields.io/badge/website-veasel.dev-18181b)](https://www.veasel.dev/)

</div>

Veasel Labs builds open-source developer tools in [V](https://vlang.io/) as a local-first, precision-engineered environment for human-led and agentic software engineering — designed around a single native core, fail-closed OS sandboxing, and multi-harness freedom.

## Measured Performance & Architecture

| Dimension | Verified Result | Architecture Benchmark |
| :--- | :--- | :--- |
| **Native V CLI startup** | **`2.94 ms`** | Cold native binary launch with zero VM warmup |
| **Vulpi desktop binary** | **`4.4 MB`** | Industry architecture benchmark: **42× smaller** than a typical `187 MB` Electron desktop app |
| **Local IPC latency (p50)** | **`95.9 µs`** | Local transport between clients and the V core runtime |
| **Mandatory Electron runtimes** | **`0`** | Single V-native runtime serving CLI, Obsidian TUI, and Vulpi Desktop |
| **Execution isolation** | **Fail-closed OS sandboxing** | Explicit provider, filesystem, process, and plugin trust boundaries |

## Ecosystem

| Repository | Focus |
| :--- | :--- |
| **[`veasel-labs/veasel`](https://github.com/veasel-labs/veasel)** | Core Runtime, **Vulpi Desktop** (Obsidian / Daylight workbench), **Obsidian TUI**, CLI, versioned HTTP/SSE API, and multi-harness / MCP engine |
| **[`veasel-labs/website`](https://github.com/veasel-labs/website)** | [**veasel.dev**](https://www.veasel.dev/) — product home, field guide ([TUI](https://www.veasel.dev/docs/tui/), [Desktop](https://www.veasel.dev/docs/desktop/), [MCP](https://www.veasel.dev/docs/mcp/)), [evals status](https://www.veasel.dev/evals/), and downloads |
| **[`veasel-labs/agent-toolkit`](https://github.com/veasel-labs/agent-toolkit)** | Curated Plugin & MCP Marketplace — reviewed registry and generated client manifests |
| **[`veasel-labs/aur-package`](https://github.com/veasel-labs/aur-package)** | Arch Linux AUR packaging (`veasel-code-bin` and `veasel-desktop-bin`) tracking verified Linux previews |
| **[`veasel-labs/homebrew-tap`](https://github.com/veasel-labs/homebrew-tap)** | macOS Homebrew tap (`brew tap veasel-labs/tap`) with `veasel-code` and `veasel-desktop` casks |
| **[`veasel-labs/.github`](https://github.com/veasel-labs/.github)** | Governance, cross-repository release acceptance, security policy, and shared community health defaults |

## Core Documents

- **[`ADR-0002`](https://github.com/veasel-labs/veasel/blob/main/docs/adr/ADR-0002-vulpi-native-hybrid-architecture.md)** — Vulpi native hybrid desktop architecture and IPC model
- **[`PRODUCT_VISION.md`](https://github.com/veasel-labs/veasel/blob/main/docs/PRODUCT_VISION.md)** — Product direction for the agentic development environment
- **[`DESIGN_SYSTEM.md`](https://github.com/veasel-labs/veasel/blob/main/docs/DESIGN_SYSTEM.md)** — Canonical **Veasel Obsidian / Daylight** precision-instrument design system
- **[`SECURITY_THREAT_MODEL.md`](https://github.com/veasel-labs/veasel/blob/main/docs/SECURITY_THREAT_MODEL.md)** — Trust boundaries, fail-closed OS sandboxing, and threat model
- **[`veasel.dev`](https://www.veasel.dev/)** — Documentation, benchmarks, and verified preview downloads

## Current Release & Active Engineering

We distinguish clearly between shipped capabilities and active engineering milestones:

- **Shipped in `v0.129.2-next.0`**: Single V-native runtime serving CLI, Obsidian TUI, and Vulpi Desktop over a versioned local HTTP/SSE API; local-first session storage; multi-provider and multi-harness orchestration; MCP client integration; reviewed marketplace consumption; fail-closed OS sandboxing; and automated macOS/Linux preview packaging.
- **In active development**: Native V copy-on-write rope editor engine and multibuffer Code Workbench, persistent LSP diagnostics sidecar, VS Code-compatible Extension Host protocol and manifest scanner, and lazy MCP tool-schema hydration.

## Engineering Principles & Getting Involved

- Keep the native V core small, fast, and inspectable by reusing V's standard library.
- Enforce explicit, fail-closed trust boundaries for providers, processes, filesystems, and plugins.
- Preserve local-first ownership and multi-harness freedom without lock-in.
- Publish reproducible benchmarks with exact hardware and methodology.
- Welcome constructive, respectful contributions across code, docs, packaging, and security.

Start with the [contribution guide](https://github.com/veasel-labs/veasel/blob/main/CONTRIBUTING.md), review our [security policy](https://github.com/veasel-labs/veasel/blob/main/SECURITY.md), or join [GitHub Discussions](https://github.com/veasel-labs/veasel/discussions).
