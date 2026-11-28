<div align="center">

<img src="../assets/veasel-labs-avatar-v3.png" alt="Veasel Labs pixel-art weasel avatar emblem" width="160">

# Veasel Labs

### A curious pixel weasel. A serious commitment to open software.

[veasel.dev](https://www.veasel.dev) · [Veasel Code](https://github.com/veasel-labs/veasel) · [Community](https://github.com/veasel-labs/veasel/discussions)

</div>

[![Veasel Code CI](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml)
[![Website CI](https://github.com/veasel-labs/website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/website/actions/workflows/ci.yml)
[![Latest preview](https://img.shields.io/github/v/release/veasel-labs/veasel?include_prereleases&label=Veasel%20Code%20preview)](https://github.com/veasel-labs/veasel/releases)
[![Website](https://img.shields.io/badge/website-veasel.dev-3b6b54)](https://www.veasel.dev/)

Veasel Labs builds developer tools in [V](https://vlang.io/), with a focus on
native performance, understandable behavior, and practical AI workflows.

## Projects

- **[Veasel Code](https://github.com/veasel-labs/veasel)** — an open-source
  coding assistant with a single V-native runtime serving both TUI and Desktop
  clients, plus an optional World. Follow its implementation status and
  compatibility notes before relying on features still in progress.
- **[veasel.dev](https://www.veasel.dev/)** — the project home, field guide
  (including [MCP servers](https://www.veasel.dev/docs/mcp/),
  [TUI](https://www.veasel.dev/docs/tui/),
  [Desktop](https://www.veasel.dev/docs/desktop/), and honest
  [evals status](https://www.veasel.dev/evals/)), API reference, and current
  roadmap.
- **[homebrew-tap](https://github.com/veasel-labs/homebrew-tap)** — official
  Homebrew tap (`brew tap veasel-labs/tap`) with the `veasel-code` and
  `veasel-desktop` macOS casks for verified previews.
- **[aur-package](https://github.com/veasel-labs/aur-package)** — AUR
  packaging for `veasel-code-bin` and `veasel-desktop-bin`, tracking the same
  verified Linux prereleases.
- **[veasel-labs/agent-toolkit](https://github.com/veasel-labs/agent-toolkit)** —
  official plugin marketplace and reviewed registry consumed by Veasel's TUI
  and Desktop Library.

## How we work

- Reuse V's standard library and keep the native core small.
- Make provider, filesystem, process, and plugin trust boundaries explicit.
- Measure performance and document the hardware and method behind results.
- Keep docs aligned with shipped behavior; label planned capabilities clearly.
- Welcome respectful, constructive contributions from people of all backgrounds.

## Get involved

Start with the project [contribution guide](https://github.com/veasel-labs/veasel/blob/main/CONTRIBUTING.md),
read the [security policy](https://github.com/veasel-labs/veasel/blob/main/SECURITY.md),
or open a discussion with the community.
