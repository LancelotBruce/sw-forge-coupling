# Changelog

## v0.2.3 · 2026-12-21

- 仓库重启为 `sw-forge` 对外发行与安装项目，源码仍由上游 `LancelotBruce/sw-forge` 维护。
- 发布完整安装包 `sw-forge-v0.2.3.zip`、稳定别名 `sw-forge-bundle.zip`、五个 npm 包（`sw-forge` / `sw-forge-feature` / `sw-forge-surface` / `sw-forge-mesh` / `sw-forge-param`）与 `SHA256SUMS.txt`。
- 新增根目录一键安装器 `install.ps1`：下载最新发行包到 `%LOCALAPPDATA%\sw-forge\app`，再调用上游安装器完成配置、启动器、技能同步与桥自检。
- 新增 GitHub Actions 手动发布流水线：按上游 tag 检出源码，执行语法/编译/工具计数校验后构建并发布 Release。
- 对外文档重写为使用向说明，不再包含旧版 0.1.4 安装方式与本地路径。

### 上游 v0.2.3 变更摘要

- 路径通用化：新增 `paths.py`，统一 `SW_FORGE_HOME` / `SW_FORGE_WORK` 与 `config.json`，去掉代码和文档中的本机路径。
- 新增通用安装器 `scripts/install.ps1`。
- 草图补缺 op 归属修正：`sketch_convert`、`sketch_offset`、`sketch_mirror` 归回 core；feature 只保留 `feat_mirror`。
- 规模：88 个注册工具 / 91 个 op（core 52、feature 22、surface 6、mesh 3、param 5）。

## v0.1.4

- 历史版本：五包统一 0.1.4、39 个工具；已由 v0.2.3 发行版取代。