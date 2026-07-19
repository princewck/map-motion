# MapMotion Desktop v0.1.7

本版本聚焦桌面智能创作工作区的沉浸式输入、行内引用和多产物 Canvas，并补齐地图工程从对话到精确审片参数反馈的交互闭环。

## 下载

- [MapMotion-Desktop.dmg](https://github.com/princewck/map-motion/raw/refs/tags/v0.1.7/releases/v0.1.7/MapMotion-Desktop.dmg)
- 架构：macOS Apple Silicon（arm64）
- 文件大小：209,554,315 bytes（约 200 MiB）

## 本版重点

- Canvas 支持多标签页，可在同一会话中切换多个 Markdown、地图和可视化产物。
- Markdown 与地图引用统一为紧凑的行内图标标签，支持悬浮详情并可和自然语言混排。
- 地图工程可在右侧 Canvas 打开真实详情页，并复制或插入当前时间轴、相机与选择态参数。
- 输入框移除语义不清的自动标签和传统富文本工具栏，保留 Markdown、快捷键、附件和 MCP。
- 裸 Markdown URL 自动识别、高亮并可点击。

## 验证结果

- Web 渲染与协议测试：61/61 通过。
- 桌面端 Agent、存储、协议与渲染链路测试：56/56 通过。
- DMG 容器完整性：通过 `hdiutil verify`。
- 内置 Agent Runtime：`codex-cli 0.141.0`。
- 明文 `SKILL.md`：0。

## 完整性

```text
SHA256 (MapMotion-Desktop.dmg) = 41186609420a619221dd213585200fbdbe37c446eb07ae79e0eb624559300cc5
```

## 已知限制

- 当前只提供 Apple Silicon 版本。
- 当前安装包未使用 Apple Developer 证书签名或公证，首次启动可能出现 Gatekeeper 提示。
- Windows 安装包、自动更新和更多 Canvas 组合交互将在后续版本补充。
