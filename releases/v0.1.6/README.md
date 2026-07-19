# MapMotion Desktop v0.1.6

首个完整的桌面智能创作工作台发行版，覆盖本地 Agent、对话与 Canvas、生产技能、会话存储、执行轨迹和多模型配置。

## 下载

- [MapMotion-Desktop.dmg](https://github.com/princewck/map-motion/raw/refs/tags/v0.1.6/releases/v0.1.6/MapMotion-Desktop.dmg)
- 架构：macOS Apple Silicon（arm64）
- 文件大小：209,481,993 bytes（约 200 MiB）

## 本版重点

- 用自然语言编排选题、写作、封面、地图工程和视频工作流。
- 对话中的 Markdown、网页、图片、音频、视频和地图产物可在右侧 Canvas 预览。
- 执行步骤支持下钻查看工具调用、文件访问、改动与产物。
- 会话、MCP 配置、任务元数据和日志保存在本地 SQLite 与应用数据目录。
- 内置运行期技能召回与加密技能分发，应用包内不包含明文技能文件。
- 支持多模型服务选择、模型切换与推理强度配置。

## 验证结果

- 桌面端自动化测试：56/56 通过。
- DMG 容器完整性：通过 `hdiutil verify`。
- 内置 Agent Runtime：已验证可执行。
- 明文 `SKILL.md`：0。

## 完整性

```text
SHA256 (MapMotion-Desktop.dmg) = 91dcc91f6f57a21c6a313549872446fbd8d03217a2c17f0f6c457aa658129c2b
```

## 已知限制

- 当前只提供 Apple Silicon 版本。
- 当前安装包未使用 Apple Developer 证书签名或公证，首次启动可能出现 Gatekeeper 提示。
- Windows 安装包、自动更新和更多 Canvas 组合交互将在后续版本补充。
