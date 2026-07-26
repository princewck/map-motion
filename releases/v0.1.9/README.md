# MapMotion Desktop v0.1.9

本版本重点完善 Agent 执行闭环、公开执行摘要与地图 Canvas 的多轮反馈能力，并将创作项目扩展为选题、稿件、封面、素材、地图、音频、视频和发布的一体化工作台。

## 下载

- [MapMotion-Desktop.dmg](https://github.com/princewck/map-motion/raw/refs/tags/v0.1.9/releases/v0.1.9/MapMotion-Desktop.dmg)
- 架构：macOS Apple Silicon（arm64）
- 文件大小：209,604,201 bytes（约 200 MiB）

## 本版重点

- Agent 正常完成、仅生成产物、失败或拒绝时都会给出明确的最终回复，不再以“无可显示内容”结束。
- 执行轨迹改为面向用户的研究、内容、地图、视觉、媒体和质量检查摘要，不暴露内部技能、工具、命令、路径或隐含推理。
- 地图 Canvas 支持选择时间段、抓取代表帧，并把时间、帧号、相机参数和抽帧图片作为行内上下文回填到输入框。
- 新增创作项目模块协议，统一管理选题、稿件、封面、素材、地图、音频、视频和发布的状态、版本与失效关系。
- 新增“选择素材”快捷流程，方便从对话直接进入素材研究与筛选。

## 验证结果

- Web 渲染与协议测试：64/64 通过。
- 桌面端 Agent、安全、存储与资源网关测试：63/63 通过。
- c-web 与 c-electron 类型检查、定向 ESLint 和生产构建通过。
- DMG 容器完整性：通过 `hdiutil verify`。
- 内置 Agent Runtime：`codex-cli 0.141.0`。
- 加密 Skill Vault：13 个技能、65 个资源，版本 `aa27ee5c4ed741f9e99c2f0d`。
- 安装包内明文 `SKILL.md`：0。

## 完整性

```text
SHA256 (MapMotion-Desktop.dmg) = 6351fe3b94d6abb7452b90da0883da0867e16feffd5610a18dba40dfb52294a5
```

## 已知限制

- 当前只提供 Apple Silicon 版本。
- 当前安装包未使用 Apple Developer 证书签名或公证，首次启动可能出现 Gatekeeper 提示。
- Windows 安装包、自动更新和更多 Canvas 组合交互将在后续版本补充。
