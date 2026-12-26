# move-transition for OBS for Android

[English](README.md) · **简体中文** · [插件目录](https://keee7.github.io/OBS-for-Android-Plugins/?lang=zh)

[exeldro/obs-move-transition](https://github.com/exeldro/obs-move-transition) 的 Android arm64-v8a 移植版，适配 [OBS for Android](https://github.com/Keee7/OBS-for-Android)。

- 版本：`3.2.2`
- 上游提交：`dcb4333`
- 插件级别：Pure-C / Tier 1，ABI v1、NDK r30
- 差异说明：移除 Windows 专属 DirectShow 滤镜，其余转场与 Move 滤镜与桌面版一致
- 许可证：GPL-2.0-or-later

## 安装

从 [Releases](https://github.com/Keee7/obs-move-transition-android/releases) 下载 `.obsplugin` 安装包：

1. 直接点击 `.obsplugin` 文件，选择 OBS for Android 打开导入。
2. 在 OBS for Android「工具 → 插件管理器 → 导入插件」中选择该文件。

导入后重启 OBS for Android 生效。

## 从源码构建

1. 拉取上游源码到 `src/` 并检出 `dcb4333`：
   ```bash
   git clone https://github.com/exeldro/obs-move-transition.git src
   git -C src checkout dcb4333
   ```
2. 使用 Android NDK r30 与 OBS for Android Plugin SDK 编译 `CMakeLists.txt`。
3. 使用主仓 `scripts/pack-obsplugin.py` 打包 `move-transition.so` 与 `src/data/`。
