<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/nostreka-dark-small.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/nostreka-light-small.svg">
    <img src="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/nostreka-light-small.svg" height="28" alt="Nostreka">
  </picture>
</p>
<p align="center">An open-source browser and self-hosted workspace for working with AI agents.</p>
<p align="center">
  <a href="https://nostreka.com/">nostreka.com</a> ·
  <a href="https://github.com/nostreka/nostreka">Desktop browser</a> ·
  <a href="https://github.com/nostreka/nostreka/releases">Releases</a> ·
  <a href="https://github.com/nostreka/nostreka/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://nostreka.com/">
    <img src="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/cover.jpg" width="100%" alt="Nostreka with a Codex conversation next to the web page it is testing.">
  </a>
</p>

[Nostreka](https://nostreka.com/) puts web pages, coding-agent threads, diffs and interactive previews in the same vertical tab bar. Agents run on computers you control using your own provider subscriptions (Codex CLI, Claude Code and more), with optional end-to-end encrypted remote access and no product telemetry.

## Repositories

| Repository | Description | License |
| --- | --- | --- |
| [nostreka/nostreka](https://github.com/nostreka/nostreka) | Desktop browser (built on Zen Browser / Firefox), conversation UI, Tet personal assistant and the `nostreka-ai` host bundle. | MPL-2.0 |
| [nostreka/seszat](https://github.com/nostreka/seszat) | Self-hosted headless engine and TypeScript SDK for coding agents (unofficial fork of T3 Code). | MIT |
| [nostreka/connect](https://github.com/nostreka/connect) | Rust device-pairing, WebRTC signaling, encrypted sidebar sync and E2EE relay server. | MPL-2.0 |
| [nostreka/mobile](https://github.com/nostreka/mobile) | Mobile client (Expo / React Native) for Nostreka AI and Seszat hosts (unofficial fork of T3 Code). | MIT |
| [nostreka/tasks](https://github.com/nostreka/tasks) | Local-first task ledger (`ntsk` CLI, TUI and MCP server) bundled with Nostreka AI (fork of Kata). | MIT |
| [nostreka/homebrew-tap](https://github.com/nostreka/homebrew-tap) | Homebrew Cask for signed, notarized macOS Apple silicon builds. | MPL-2.0 |

## Try it

**Alpha · macOS (Apple silicon) and Linux (x86-64)**

```sh
# macOS (Apple silicon)
brew install --cask nostreka/tap/nostreka

# Headless or additional host (macOS / Linux)
curl -fsSL https://nostreka.com/install-ai.sh | sh
```

See [nostreka/nostreka](https://github.com/nostreka/nostreka) for Linux packages, Arch Linux pacman setup and the quick start guide.
