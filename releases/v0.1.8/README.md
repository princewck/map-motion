# MapMotion Desktop v0.1.8

本版本重点修复地图工程导入卡住问题，补齐桌面运行时审批闭环与异常任务恢复，并发布此前尚未上线的 Canvas 标签保留和左右消息布局优化。

## 下载

- [MapMotion-Desktop.dmg](https://github.com/princewck/map-motion/raw/refs/tags/v0.1.8/releases/v0.1.8/MapMotion-Desktop.dmg)
- 架构：macOS Apple Silicon（arm64）
- 文件大小：209,561,929 bytes（约 200 MiB）

## 本版重点

- 地图项目列表、读取与导入改由 Electron 主进程安全通道完成，登录 JWT 和服务地址不进入 Agent 或 Shell。
- 首次项目导入增加原生确认；命令、文件修改和临时权限支持“拒绝 / 仅本次允许 / 本次会话允许”。
- 修复受限网络请求进入审批状态后永久 loading；增加 5 分钟无进展终止、运行时退出收口和重启恢复。
- Canvas 临时网页 Tab 在切回 Markdown 后继续保留；相同产物去重并维持多标签切换。
- 用户消息与助手回复采用左右交错布局，长 Query 保持紧凑且可读。
- 地图导演工作流加入 2K zoom 候选校准、导演锁定与结构化参数回写能力。

## 验证结果

- Web 渲染与协议测试：63/63 通过。
- 桌面端 Agent、审批、项目网关、存储与渲染链路测试：62/62 通过。
- 地图导演与生产编排测试：51/51 通过。
- DMG 容器完整性：通过 `hdiutil verify`。
- 内置 Agent Runtime：`codex-cli 0.141.0`。
- 加密 Skill Vault：12 个技能、58 个资源，版本 `9d7804d620642a067d9a248a`。
- 安装包内明文 `SKILL.md`：0。

## 完整性

```text
SHA256 (MapMotion-Desktop.dmg) = 7aa60200a4c97cbf254848ffe4757249556249fc15799f004869a99040aa546b
```

## 已知限制

- 当前只提供 Apple Silicon 版本。
- 当前安装包未使用 Apple Developer 证书签名或公证，首次启动可能出现 Gatekeeper 提示。
- Windows 安装包、自动更新和更多 Canvas 组合交互将在后续版本补充。
