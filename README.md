<div align="center">

# shillas-garden-releases

[![GitHub Release](https://img.shields.io/github/v/release/Nyx-abu/shillas-garden-releases?style=for-the-badge)](https://github.com/Nyx-abu/shillas-garden-releases/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**OTA update distribution channel for [Shilla's Garden](https://github.com/Nyx-abu/shillas-garden).**

</div>

---

## About

This repository serves as the dedicated Over-The-Air (OTA) release host for **Shilla's Garden**. It contains no source code — only versioned release binaries consumed by the app's built-in update mechanism.

## How It Works

1. A new build is tagged and published under [GitHub Releases](https://github.com/Nyx-abu/shillas-garden-releases/releases).
2. The app periodically queries this repo's release API for the latest version metadata.
3. When a newer version is detected, the update binary is downloaded and applied on-device.

All release assets follow [Semantic Versioning](https://semver.org).

## Release Structure

| Asset | Description |
|---|---|
| `*.apk` / `*.ipa` | Platform-specific update binaries |
| `CHANGELOG.md` | Per-release change notes (when attached) |
| `version.json` | Machine-readable version metadata for the update client |

## Related

| Repository | Purpose |
|---|---|
| [shillas-garden](https://github.com/Nyx-abu/shillas-garden) | Main application source code |

## License

Released under the [MIT License](LICENSE).
