<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/nostreka-dark-small.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/nostreka-light-small.svg">
    <img src="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/nostreka-light-small.svg" height="28" alt="Nostreka">
  </picture>
</p>
<p align="center">AI, domesticated. Your post-chatbot desk.</p>
<p align="center">
  <a href="https://nostreka.com/">nostreka.com</a> ·
  <a href="https://github.com/nostreka/nostreka">Desktop app</a> ·
  <a href="https://github.com/nostreka/nostreka/releases">Releases</a> ·
  <a href="https://github.com/nostreka/nostreka/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://nostreka.com/">
    <img src="https://raw.githubusercontent.com/nostreka/nostreka/main/docs/assets/cover.jpg" width="100%" alt="Nostreka — AI, domesticated. Your post-chatbot desk.">
  </a>
</p>

[Nostreka](https://nostreka.com/) brings together your own machines, the AI subscriptions you already pay for, a personal assistant, and your real browser. Built on Zen Browser and Firefox, it runs the agent harnesses you already use across Mac and Linux with shared rules and skills, isolated browser tabs, optional end-to-end encrypted remote access, and zero product telemetry.

## Repositories

| Repository | Description | License |
| --- | --- | --- |
| [nostreka/nostreka](https://github.com/nostreka/nostreka) | Desktop app (Zen/Firefox), conversation UI, Tet personal assistant and the `nostreka-ai` host runtime. | MPL-2.0 |
| [nostreka/seszat](https://github.com/nostreka/seszat) | Headless multi-agent engine and TypeScript SDK (unofficial fork of T3 Code). | MIT |
| [nostreka/connect](https://github.com/nostreka/connect) | Rust device-pairing, WebRTC signaling, encrypted sidebar sync and E2EE relay server. | MPL-2.0 |
| [nostreka/mobile](https://github.com/nostreka/mobile) | Mobile client (Expo / React Native) for Nostreka AI and Seszat hosts (unofficial fork of T3 Code). | MIT |
| [nostreka/tasks](https://github.com/nostreka/tasks) | Local-first task ledger (`ntsk` CLI, TUI and MCP server) bundled with Nostreka AI (fork of Kata). | MIT |
| [nostreka/wepwawet](https://github.com/nostreka/wepwawet) | Deployment control plane for a few Linux servers with Docker Compose, OpenBao and Caddy, made for people and coding agents. | MIT |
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
