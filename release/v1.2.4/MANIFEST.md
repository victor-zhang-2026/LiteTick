# LiteTick 1.2.4 for macOS

| Release detail | Value |
| --- | --- |
| Date | 2026-12-01 |
| Version | 1.2.4 |
| Build | 42 |
| Channel | Stable |
| Bundle identifier | io.github.victor-zhang-2026.litetick |
| Platform | Apple silicon (arm64), macOS 14.0 or later |
| Archive | LiteTick-1.2.4-macOS-arm64.zip |
| SHA-256 | `6df11d09a0c1d8f481a760f460b05a4ca10362a2ad28f190bc2ccc9905831045` |
| Signing | Ad hoc, without Apple notarization |

## Local data and removal

LiteTick stores tasks for each macOS user in `~/Library/Application Support/LiteTick` and preferences in `~/Library/Preferences/io.github.victor-zhang-2026.litetick.plist`. These expand to `/Users/<macOS-user-name>/Library/Application Support/LiteTick` and `/Users/<macOS-user-name>/Library/Preferences/io.github.victor-zhang-2026.litetick.plist`. In Finder, choose Go → Go to Folder to open the hidden Library paths.

Replacing or removing the app preserves your local data. For complete removal, quit LiteTick and remove the application, the current user’s LiteTick data folder, and the preferences file listed above. [安装与数据指南 / Install and data guide](https://github.com/victor-zhang-2026/LiteTick/blob/v1.2.4/docs/install-and-data.md)
