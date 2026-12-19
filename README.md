# Veasel Labs community health

[![Community file checks](https://github.com/veasel-labs/.github/actions/workflows/validate-community.yml/badge.svg?branch=main)](https://github.com/veasel-labs/.github/actions/workflows/validate-community.yml)
[![Veasel Code CI](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/veasel/actions/workflows/ci.yml)
[![Website CI](https://github.com/veasel-labs/website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/veasel-labs/website/actions/workflows/ci.yml)
[![Website](https://img.shields.io/badge/website-veasel.dev-3b6b54)](https://www.veasel.dev/)

This repository supplies shared community health files for public Veasel Labs
repositories. GitHub uses supported files here as defaults when a repository
does not provide its own version. Product-specific contribution steps and
security reporting instructions in each repository take precedence.
The organization avatar uses original Veasel Labs pixel-art character artwork; its russet-and-cream fur and teal scarf match the current website companion.

## Shared guidance

- [Code of conduct](CODE_OF_CONDUCT.md)
- [Contributing](CONTRIBUTING.md)
- [Release and automation ownership](RELEASE_GOVERNANCE.md)
- [Cross-repository release acceptance](RELEASE_GOVERNANCE.md#cross-repository-release-acceptance)
- [Security policy](SECURITY.md)
- [Support channels](SUPPORT.md)
- [Bug report form](ISSUE_TEMPLATE/bug.yml)
- [Enterprise adoption form](ISSUE_TEMPLATE/enterprise-adoption.yml)
- [Feature request form](ISSUE_TEMPLATE/feature.yml)
- [Pull request template](PULL_REQUEST_TEMPLATE.md)
- [Issue form settings](ISSUE_TEMPLATE/config.yml)
- [Organization profile](profile/README.md)
- [Brand asset provenance](assets/README.md)
- [Community validation workflow](.github/workflows/validate-community.yml)
- [GitHub Actions update schedule](.github/dependabot.yml)

## Repositories

- [Veasel Code](https://github.com/veasel-labs/veasel) — the V-native coding
  agent runtime and backend, with TUI and Desktop clients that share its
  versioned HTTP API, plus provider integrations.
- [Website and field guide](https://github.com/veasel-labs/website) — product
  documentation (including [MCP servers](https://www.veasel.dev/docs/mcp/)),
  downloads, and project roadmap.
- [Homebrew tap](https://github.com/veasel-labs/homebrew-tap) — official macOS
  casks (`veasel-code` and `veasel-desktop`) for verified preview releases.
- [AUR package](https://github.com/veasel-labs/aur-package) — Arch Linux
  `veasel-code-bin` and `veasel-desktop-bin` packaging for the same verified
  Linux previews.
- [Official plugin marketplace](https://github.com/veasel-labs/agent-toolkit)
  — reviewed registry and generated client manifests.

## Issue labels

The public repositories share a common triage vocabulary: `bug`,
`enhancement`, `documentation`, `question`, `help wanted`, `good first issue`,
`security`, `performance`, `testing`, `CI`, `release`, and `community`, along
with GitHub's standard duplicate, invalid, and wontfix labels. Add labels to
all active repositories when introducing a shared category so contributors
can filter issues consistently.

## Maintaining these files

Keep shared guidance actionable and concise. Put build, test, release, and
project-specific security instructions in the relevant product repository.
Check all links and status badges when changing repository names or workflows.
