# Changelog

本文件记录 MapMotion Desktop 的重要用户可见变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Planned

- Apple Developer 签名、公证与自动更新。
- 更多 Canvas 产物类型和组合交互。

## [0.1.9] - 2026-07-26

### Added

- 地图 Canvas 新增时间段引用，可抓取代表帧并将时间、帧号、相机与图片上下文回填到输入框。
- 新增选题、稿件、封面、素材、地图、音频、视频和发布八模块创作项目协议。
- 新增“选择素材”快捷流程。

### Changed

- 执行轨迹改为人类可读的公开摘要，只展示任务动作与结果。
- 仅生成产物的回合会明确提示在 Canvas 查看并继续修改。

### Fixed

- 修复 Agent 正常收口后偶发没有最终回复的问题。

### Security

- 公开执行摘要不再展示内部技能、工具、命令、路径、参数、输出或隐含推理。

## [0.1.8] - 2026-07-19

### Added

- 新增主进程托管的地图项目列表、读取与导入工具，项目 JWT 和服务地址不进入 Agent 子进程。
- 新增命令执行、文件修改和临时权限审批处理器，支持单次与会话级授权。
- 新增运行任务无进展 watchdog、运行时退出收口及应用重启后的 SQLite 状态恢复。
- 地图导演流程新增 2K zoom 候选校准、导演锁定与结构化参数回写。

### Changed

- 首次地图工程导入改为原生确认，后续由宿主安全通道完成请求与本地回执归档。
- 用户消息和助手回复采用左右交错布局，复杂执行轨迹继续保持左侧宽栏。

### Fixed

- 修复项目导入在受限网络沙箱中失败后进入无人处理审批并永久 loading 的问题。
- 修复 `.mapmotion/tools.mjs api import --help` 把帮助参数当作项目文件的问题。
- 修复网页预览切回 Markdown 后 Canvas 网页 Tab 丢失的问题。
- 修复旧运行时退出事件可能影响新运行时任务的竞态。

### Security

- 项目 API 统一执行工作区 realpath 边界、JSON 类型、12 MB 大小与 30 秒超时门禁。
- 审批事件只记录脱敏后的原因、命令摘要和最终决定。

## [0.1.7] - 2026-07-19

### Added

- Canvas 新增多标签页，可在同一会话中保留并切换多个 Markdown、地图及其他可视化产物。
- 新增地图工程行内引用协议，支持在右侧 Canvas 打开真实工程详情。
- 新增地图详情页与桌面宿主的安全 `postMessage` 状态桥，可复制或插入时间轴、帧率、相机和选择态参数。

### Changed

- Markdown 与地图引用统一为紧凑的行内图标标签，支持悬浮详情、完整标题提示和整体删除。
- 输入框移除自动工作区标签和传统富文本工具栏，保留 Markdown、快捷键、附件与 MCP 入口。
- 侧边栏收起入口与输入区布局进一步简化，减少常驻控件对创作空间的占用。

### Fixed

- 裸 Markdown URL 现在会自动识别、高亮并按链接处理。
- 修复引用标签过长、发送按钮或标题在桌面窗口中异常换行的问题。

## [0.1.6] - 2026-07-19

### Added

- 新增本地智能创作工作台，以对话和右侧 Canvas 组织地图与视频生产流程。
- 新增 Markdown、网页、图片、音频、视频、地图以及通用文件附件的统一产物协议。
- 新增执行轨迹下钻，可查看工具、文件操作和产物详情。
- 新增本地 SQLite 会话持久化、工作目录、日志与 MCP 连接配置。
- 新增多模型服务选择、模型切换和推理强度配置。
- 新增加密技能分发与运行期校验，客户端不携带明文技能文件。

### Changed

- Canvas 改为按需展开；首屏只自动打开最新且可预览的产物。
- 优化富文本输入框、快捷键、上下文标签和自定义引用协议。
- 优化应用图标安全区，使 Dock 中的视觉尺寸与 macOS 标准应用一致。

### Fixed

- 修复执行结束后个别步骤仍停留在加载状态的问题。
- 修复无有效回复、Markdown 链接白屏和相对产物路径解析错误。
- 修复自定义标签存在时 placeholder 仍显示并挤压光标的问题。

### Security

- 系统提示词、技能内容和运行期敏感信息增加防提取与审计脱敏。
- 敏感或违法内容触发会话回收事件，不保留被回收的消息。

[Unreleased]: https://github.com/princewck/map-motion/compare/v0.1.9...HEAD
[0.1.9]: https://github.com/princewck/map-motion/tree/v0.1.9/releases/v0.1.9
[0.1.8]: https://github.com/princewck/map-motion/tree/v0.1.8/releases/v0.1.8
[0.1.7]: https://github.com/princewck/map-motion/tree/v0.1.7/releases/v0.1.7
[0.1.6]: https://github.com/princewck/map-motion/tree/v0.1.6/releases/v0.1.6
