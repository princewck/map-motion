# Release 目录约定

本目录保存可审计、可比较、可被程序读取的发布元数据和桌面安装包。DMG 通过 Git LFS 管理，普通 Git 对象中只保存 LFS pointer，实际二进制由 GitHub LFS 存储。

## 目录结构

```text
releases/
├── README.md
├── latest.json
├── latest/
│   └── MapMotion-Desktop.dmg
└── v<major>.<minor>.<patch>/
    ├── README.md
    ├── manifest.json
    ├── checksums.txt
    └── MapMotion-Desktop.dmg
```

- `latest.json`：稳定通道指针，供下载页或未来的更新检查器读取。
- `latest/MapMotion-Desktop.dmg`：稳定下载路径，与当前稳定版本使用同一个 LFS 对象。
- `vX.Y.Z/README.md`：面向用户的版本说明、升级提示和已知限制。
- `vX.Y.Z/manifest.json`：机器可读的版本、平台、资产、完整性与签名状态。
- `vX.Y.Z/checksums.txt`：标准 SHA-256 校验清单。
- `vX.Y.Z/MapMotion-Desktop.dmg`：对应版本的不可变安装包，由 Git LFS 管理。
- `CHANGELOG.md`：跨版本累计变更，遵循 Keep a Changelog。

## 资产命名

稳定下载地址保持不变：

```text
https://github.com/princewck/map-motion/raw/refs/heads/main/releases/latest/MapMotion-Desktop.dmg
```

版本使用 `vX.Y.Z` Git 标签；DMG 的资产名固定为 `MapMotion-Desktop.dmg`。`latest/` 使网页无需随版本修改 URL，具体版本和哈希由 manifest 提供。

## 标准发布流程

1. 更新桌面应用版本并完成生产构建与回归测试。
2. 计算安装包字节数和 SHA-256。
3. 新建 `releases/vX.Y.Z/`，写入发布说明、manifest 和 checksums。
4. 更新 `releases/latest.json` 与根目录 `CHANGELOG.md`。
5. 将同一 DMG 写入版本目录和 `latest/`，确认两者由 Git LFS 跟踪且 OID 一致。
6. 提交并推送 Git LFS 对象与元数据，创建带注释的 `vX.Y.Z` 标签。
7. 验证 GitHub raw 下载地址、资产大小、哈希和安装行为。

## 发布门禁

- 桌面端编译、单元测试和 DMG 完整性校验必须通过。
- manifest、checksums、Git LFS OID、Git 标签与应用内部版本必须一致。
- 不得把 API Key、JWT、私钥、明文技能或用户数据放入 Release。
- 未签名或未公证的版本必须在 README、manifest 和 Release Notes 中明确标注。
- 正式发布后不覆盖同名标签；修复应递增版本号并创建新版本目录与标签。
