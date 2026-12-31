# Ameow Extractor

Extractor 是 Ameow 自研的免费可选组件，无需注册、付费或激活。它在本机解析 Ameow 提供的页面内容，帮助识别视频和画质。获取页面、检查访问权限和下载文件由 Ameow 负责。普通链接下载可独立运行。

## 安装与恢复

使用支持本渠道的 Ameow 0.6.0 或更高版本。在「设置 → 更新与维护 → 组件」找到 Extractor，选择「安装」或「更新」。卸载后，应用不会自动装回，想重新使用时请选择「恢复」。

命令行可用 `ameow-cli --json extractor status` 查看状态。`ready` 为 `true` 表示组件文件已通过校验。`ameow-cli extractor update` 可在线安装、更新或恢复。若更新失败，有可用旧版时可以回退。若系统阻止运行，请保留安全设置，暂停使用组件。

## 0.1.1 · 协议 1

新增 Pinterest 视频和轮播解析。当同一条 Pin 包含多段视频时，Extractor 会核对你在 Ameow 中选择的那一段。无法确认时，不会默认选择第一段。

使用这项功能需要 Ameow 0.6.1 或更高版本。Ameow 0.6.0 仍可使用抖音、小红书和微博解析。

| 平台 | 文件 | 系统签名 |
| --- | --- | --- |
| Windows x64 | `ameow-extractor-windows-x86_64.exe` | 无 Authenticode 签名 |
| Apple Silicon Mac | `ameow-extractor-macos-aarch64` | ad-hoc 签名，无 Developer ID，未经 Apple 公证 |

应用用内置公钥验证 `extractor-v1.json` 的分离签名 `extractor-v1.json.sig`，再核对所选文件的大小与 SHA-256。系统仍会单独检查程序能否运行。

本仓库分发编译成品与第三方告知，不提供组件项目源码。GitHub 自动生成的仓库归档无需安装。

## 第三方告知

- [Extractor 0.1.1](notices/v0.1.1/NOTICE.md)
- [Extractor 0.1.0](notices/v0.1.0/NOTICE.md)
