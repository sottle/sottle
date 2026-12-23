# Sottle

Local-first knowledge archive & MCP memory layer for macOS 15+.

> Website: https://sottle.app  
> Releases & Downloads: https://github.com/sottle/sottle/releases  
> Bug Reports & Feature Requests: https://github.com/sottle/sottle/issues

## Install (macOS 15+, Apple Silicon)

### Homebrew

```bash
brew install --cask sottle/tap/sottle
```

### Direct Download

Download the latest `.dmg` from [GitHub Releases](https://github.com/sottle/sottle/releases) or [sottle.app/download](https://sottle.app/download).

## What lives in this repository?

This is the public hub for **Sottle**:
- **Releases** — Signed macOS `.dmg` installers, release notes, and update metadata (`appcast.xml`).
- **Documentation** — Public integration guides, including the [Local Push API (`v1`)](docs/local-push-api.md).
- **Issue Tracker** — Bug reports, feedback, and feature requests (including pre-filled diagnostics submitted directly from Sottle).

## Open-Source Ecosystem

| Repository | Description |
| :--- | :--- |
| [sottle/capture](https://github.com/sottle/capture) | Browser extension (**Sottle Capture**) for syncing X Likes/Bookmarks & saving arXiv / Hugging Face papers |
| [sottle/plugin-sdk](https://github.com/sottle/plugin-sdk) | `@sottle/plugin-sdk` — TypeScript types & developer guide for hot-pluggable source adapters |
| [sottle/plugins](https://github.com/sottle/plugins) | Community plugin registry & official reference plugins (`sottle.notion`, `sottle.feishu`) |
| [sottle/oar-wake](https://github.com/sottle/oar-wake) | Read-only local session history & transcript reader companion for `@botiverse/oar` |
| [sottle/homebrew-tap](https://github.com/sottle/homebrew-tap) | Official Homebrew Cask tap (`brew install --cask sottle/tap/sottle`) |
