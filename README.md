# MapMotion Desktop

MapMotion Desktop 是面向地图可视化与视频生产的本地智能创作工作台。它把自然语言对话、执行轨迹和可视化产物集中在同一个桌面空间中，并将会话、工程元数据和操作记录保存在本机应用数据目录。

## 下载

[下载最新 macOS Apple Silicon 版本](https://github.com/princewck/map-motion/raw/refs/heads/main/releases/latest/MapMotion-Desktop.dmg)

当前稳定版本：`v0.1.7`。本安装包适用于 Apple Silicon（M1、M2、M3、M4）Mac。

也可以查看 [v0.1.7 版本目录](releases/v0.1.7/)中的版本说明、文件大小与 SHA-256 校验值。安装包由 Git LFS 管理。

## 安装

1. 下载 `MapMotion-Desktop.dmg`。
2. 打开 DMG，将“地图动画编辑器”拖入“应用程序”。
3. 从“应用程序”启动 MapMotion Desktop。

当前版本尚未完成 Apple Developer 签名和公证。如果 macOS 阻止首次打开，请在 Finder 中右键应用并选择“打开”，或前往“系统设置 → 隐私与安全性”确认打开。

## 校验安装包

下载完成后，可以在终端执行：

```bash
shasum -a 256 ~/Downloads/MapMotion-Desktop.dmg
```

将结果与当前版本的 [`checksums.txt`](releases/v0.1.7/checksums.txt) 对比。

## 核心能力

- 通过自然语言编排选题、写作、封面、地图工程和视频生产流程。
- 左侧对话、右侧 Canvas 的沉浸式工作区，可预览 Markdown、网页、图片、音频、视频和地图产物。
- 可下钻查看执行步骤、工具调用、文件访问与产物信息。
- 支持本地会话、SQLite 元数据、工作目录和操作日志。
- 支持模型服务切换、推理强度配置和 MCP 连接器。
- 内置加密分发的生产技能，安装包中不携带明文技能文件。

## 数据与隐私

会话、任务元信息、临时文件和创作产物默认保存在 macOS 为应用分配的用户数据目录中，不写入应用安装包。替换或升级应用不会主动覆盖用户数据；需要交付的产物可从应用内导出。

## 发布资料

- [完整 Changelog](CHANGELOG.md)
- [发布目录约定](releases/README.md)
- [最新机器可读版本索引](releases/latest.json)
- [v0.1.7 发布说明](releases/v0.1.7/README.md)

本仓库用于 MapMotion Desktop 的公开发行、版本说明和安装包下载。大文件使用 Git LFS 保存，产品源码在独立的开发仓库维护。
