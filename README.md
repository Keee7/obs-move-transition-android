# move-transition for OBS for Android

**English** · [简体中文](README_CN.md) · [Plugin Directory](https://keee7.github.io/OBS-for-Android-Plugins/?lang=en)

Android arm64-v8a port of [exeldro/obs-move-transition](https://github.com/exeldro/obs-move-transition) for [OBS for Android](https://github.com/Keee7/OBS-for-Android).

- Version: `3.2.2`
- Upstream commit: `dcb4333`
- Tier: Pure-C / Tier 1, ABI v1, NDK r30
- Differences: Windows-only DirectShow filter excluded; all transitions and Move filters match desktop
- License: GPL-2.0-or-later

## Installation

Download the `.obsplugin` archive from [Releases](https://github.com/Keee7/obs-move-transition-android/releases):

1. Open the `.obsplugin` file directly with OBS for Android.
2. Or import it inside OBS for Android via **Tools → Plugin Manager → Import Plugin**.

Restart OBS for Android to apply.

## Building from Source

1. Clone upstream into `src/` at commit `dcb4333`:
   ```bash
   git clone https://github.com/exeldro/obs-move-transition.git src
   git -C src checkout dcb4333
   ```
2. Build `CMakeLists.txt` with Android NDK r30 and OBS for Android Plugin SDK.
3. Package `move-transition.so` and `src/data/` using `scripts/pack-obsplugin.py` from OBS for Android.
