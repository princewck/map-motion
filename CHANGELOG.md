# Changelog

本文件记录 MapMotion Desktop 的重要用户可见变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Planned

- Apple Developer 签名、公证与自动更新。
- 更多 Canvas 产物类型和组合交互。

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

[Unreleased]: https://github.com/princewck/map-motion/compare/v0.1.7...HEAD
[0.1.7]: https://github.com/princewck/map-motion/tree/v0.1.7/releases/v0.1.7
[0.1.6]: https://github.com/princewck/map-motion/tree/v0.1.6/releases/v0.1.6
