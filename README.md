# Homebrew Tap for Agent Usage Monitor

Homebrew Cask for [Agent Usage Monitor](https://github.com/valenticus/agent-usage-monitor) (AUM), a macOS menu bar app that shows Codex and Claude Code usage limits.

## Install

```sh
brew install --cask valenticus/tap/agent-usage-monitor
```

Or tap first:

```sh
brew tap valenticus/tap
brew install --cask agent-usage-monitor
```

Homebrew picks the Apple Silicon or Intel build for your Mac automatically. Both are the official [GitHub Release](https://github.com/valenticus/agent-usage-monitor/releases) DMGs, pinned to their published SHA-256 checksums. Requires macOS 14 (Sonoma) or newer.

## First launch (not notarized)

AUM is not notarized by Apple yet, so Gatekeeper may refuse the first launch. Open **System Settings → Privacy & Security** and choose **Open Anyway** for Agent Usage Monitor. Do not disable Gatekeeper or remove the quarantine attribute.

## Upgrade and uninstall

```sh
brew upgrade --cask agent-usage-monitor
brew uninstall --cask agent-usage-monitor
```

A normal uninstall removes only the app and keeps your settings. To also delete AUM's settings and caches:

```sh
brew uninstall --zap --cask agent-usage-monitor
```

## Notes

- The Cask is maintained here; it is not part of the official `homebrew-cask` repository.
- Updating the Cask for a new AUM release means changing `version` and the two `sha256` values to match that release's `SHA256SUMS.txt`.
- The Cask has been syntax-checked and its URLs and checksums verified against the published release, but it has not been run through `brew audit` or `brew install` yet (see the AUM repository's release notes for the app's own test coverage).

## License

MIT, see [LICENSE](LICENSE).
