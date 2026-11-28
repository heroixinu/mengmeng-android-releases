# 懵懵不懵懵 Android Releases

本仓库为 **懵懵不懵懵 Android 客户端** 的官方公开安装包分发与应用内自动更新通道（仅托管 GitHub Releases 安装包与更新清单 `update.json`，不包含任何源码）。

## 获取最新版本

请前往 [Releases](https://github.com/heroixinu/mengmeng-android-releases/releases/latest) 下载最新签名安装包 `mengmeng-android-v*.apk`，或直接在「懵懵不懵懵」Android 客户端内点击 **我的 -> 设置 -> 检查更新** 自动更新。

## 校验与安全

- 每个正式版本均提供 `update.json` 清单，包含 `versionCode`、`versionName`、`fileSizeBytes` 与 `sha256` 校验值。
- 客户端下载完成后会自动校验文件大小与 SHA-256 摘要，并使用同一发布签名证书升级覆盖安装。
