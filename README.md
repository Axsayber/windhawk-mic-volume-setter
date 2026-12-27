<div align="center">

# 🎤 Mic Volume Setter (multi-device)

**Set volume for several microphones at once — a [Windhawk](https://windhawk.net) mod**

[![Windhawk](https://img.shields.io/badge/Windhawk-2.0%2B-blue?logo=windows)](https://windhawk.net)
[![Version](https://img.shields.io/badge/version-1.1-green)](./mic-volume-setter.wh.cpp)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](./LICENSE)
[![Upstream PR](https://img.shields.io/badge/upstream-PR%20%238897-orange)](https://github.com/ramensoftware/windhawk-mods/pull/8897)

</div>

![Mic Volume Setter — how it works](https://raw.githubusercontent.com/Axsayber/windhawk-mods/main/mods/images/mic-volume-setter-how-it-works.png)

This mod manages **recording devices** (microphones) only — it never touches playback device volumes.

## ✨ Features

- 🎙️ **Microphones list** — add as many entries as you need; each one names a recording device (its ID works too) and sets that device's volume. On Windhawk 2.0+ all detected microphones are offered as a dropdown; on older versions type any part of the name — matching ignores case
- 🌐 **Global volume (%)** — applies to every microphone not listed above; leave at `-1` to keep unlisted devices untouched (the default)
- ⚡ **Always in sync** — volumes are applied when Windhawk starts, whenever settings change, and on device connect/disconnect events
- 💾 **Crash-safe restore** — each microphone's pre-mod level is remembered in Windhawk's mod storage (survives restarts and crashes); when the mod is disabled cleanly, original levels are put back automatically, with retries if a device was unavailable

> [!NOTE]
> Because any device event re-applies the configured levels, a microphone volume you changed by hand can be reset by an unrelated device connecting or disconnecting — this mod is meant to keep the configured levels in effect.

## 📦 Installation

1. Install [Windhawk](https://windhawk.net) (2.0+ recommended).
2. Download [`mic-volume-setter.wh.cpp`](./mic-volume-setter.wh.cpp) and open it with Windhawk, or use **Install from URL** with the raw file link.
3. Add your microphones to the list and set volumes in the mod UI.

## 🔗 Links

- **Upstream review:** [ramensoftware/windhawk-mods#8897](https://github.com/ramensoftware/windhawk-mods/pull/8897) — this repository is a standalone mirror for convenient installation and sharing.
- **Author:** [Axsayber](https://github.com/Axsayber)

## 📄 License

[MIT](./LICENSE) © Axsayber