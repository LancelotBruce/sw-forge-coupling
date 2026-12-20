# sw-forge · SolidWorks 自动化技能套件

> **已归档**：本仓功能已并入 [`LancelotBruce/sw-forge`](https://github.com/LancelotBruce/sw-forge)。一键安装、Release 资产与自动发布流水线请看主仓，本仓仅保留历史记录。

![version](https://img.shields.io/badge/version-0.2.3-blue) ![platform](https://img.shields.io/badge/SolidWorks-2024%20%2F%202025-orange) ![python](https://img.shields.io/badge/Python-3.9%2B-green) ![license](https://img.shields.io/badge/license-MIT-green)

**SolidWorks 自动化技能套件**：五个工具包、**88 个工具 / 91 个底层操作（op）**，通过一条本地 Python COM 桥驱动 SolidWorks 2024/2025。给 AI 助手接上它，就能用一句话完成建模、改特征、调参数、装配检查、出工程图和导出图纸；也可以直接作为命令行、HTTP 或 MCP 接口调用。

本仓是 **对外发行与安装入口**：发布完整安装包、五个 npm 包和校验和；源码、开发记录与完整工具清单见 [`LancelotBruce/sw-forge`](https://github.com/LancelotBruce/sw-forge)。

## 能做什么

| 包 | 工具 | 能力 |
| --- | --- | --- |
| `sw-forge`（core，必装） | 52 | 文档生命周期、草图与建模（拉伸/切除/旋转/放样/扫掠、薄壁、转换实体引用、等距、镜像）、尺寸与参数化、质量属性与拓扑自检、装配与配合/干涉/BOM、钣金与 DFM 自检、工程图与国标文本核查、抓拍看板、录制回放、参数扫描 |
| `sw-forge-feature` | 22 | 选面选边、圆角、倒角、抽壳、拔模、阵列、标准孔/异型孔向导、实体与装饰螺纹、扫掠切除、圆顶、投影曲线、分割线、镜像、Flex、受限改特征 |
| `sw-forge-surface` | 6 | 旋转面、扫掠面、放样面、补面、缝合、加厚 |
| `sw-forge-mesh` | 3（+1 封存） | STL 导入、三角面统计、包围盒对比 |
| `sw-forge-param` | 5 | 尺寸读写、配置管理、方程式 |

常见任务：

- **从零建模**：画草图 → 拉伸/切除/旋转/放样/扫掠，支持基准面与面上草图。
- **修改已有零件**：标驱动尺寸 → 改值 → 方程式联动；补圆角/倒角/抽壳/拔模/阵列/孔/螺纹。
- **装配检查**：插零件、固定/浮动、常用配合、干涉检查、导出 BOM。
- **出图交付**：四视图/剖视/标题栏/孔径标注/国标文本核查，导出 STL / STEP / PDF / DXF / DWG。
- **对照参考图**：轮廓点提取、渲染叠图 IoU、四视角抓拍比对。

只装 core 就能运行；功能包按需安装，未安装的工具不会注册。

## 有哪些特点

- **真机验收、数据自证**：每一步回读体积、面积、包围盒和重心，体积不对即报错。
- **失败可回滚**：多步建模原子回滚；改参数回包带改动前后包围盒；关键特征带体积自校验。
- **单实例安全**：SolidWorks 是单实例程序，只有 core 持有唯一 Python 通道并串行处理，功能包只发送 op 名，不抢选择集。
- **按域拆包**：core / feature / surface / mesh / param 五个包各管一域，接口簇不同，按需安装。
- **镜像式文档生命周期**：关闭前保存、自动回收内存，只关闭本桥动过的文档。
- **可观测**：操作流水账、录制回放、桥健康检查与看门狗（只告警，不杀进程）。
- **三种接法**：本地 HTTP 桥（默认 `127.0.0.1:47901`，占用时自动让端口）、MCP（stdio 或 `--http`）、命令行 `sw <op> '<json>'`。
- **路径可迁移**：代码不写死盘符，所有目录由配置或环境变量推导，换机运行一次安装器即可。
- **纯 Python + Node**：桥零第三方依赖；COM 侧只需要 `pywin32`；纯图像 op 只需要 Pillow。

## 环境要求

1. **Windows**，**SolidWorks 2024 或 2025** 已安装，并能手动打开零件。桥不负责启动 SolidWorks。
2. **Python 3.9+**，并安装 `pywin32`：

   ```powershell
   python -m pip install pywin32
   python -c "import win32com.client; print('ok')"
   ```

3. **Node.js 20+**（仅安装/使用 JS 工具包时需要；纯命令行、HTTP 或 MCP 调用不需要）。
4. **PowerShell 5.1+**。

## 安装

在 PowerShell 中运行一键安装器：

```powershell
irm https://raw.githubusercontent.com/LancelotBruce/sw-forge-coupling/main/install.ps1 | iex
```

安装器会下载最新发行包到本地、解压到 `%LOCALAPPDATA%\sw-forge\app`，然后：

- 写入配置 `%APPDATA%\sw-forge\config.json`
- 生成启动器 `%LOCALAPPDATA%\sw-forge\bin\sw.cmd` 与 `sw-forge-mcp.cmd`
- 同步技能文档到 `%USERPROFILE%\Doubao\skills\sw-forge`
- 启动本地桥并做 `/health` 自检

也可以手动安装：

1. 从 [Releases](https://github.com/LancelotBruce/sw-forge-coupling/releases) 下载 `sw-forge-bundle.zip` 并解压。
2. 运行解压目录中的 `sw-forge\scripts\install.ps1`：

   ```powershell
   pwsh -NoProfile -File sw-forge\scripts\install.ps1
   ```

安装脚本支持 `-DryRun` 预览、`-NoStart` 跳过启动、`-NoSkill` 跳过技能同步；也可以用 `-WorkDir`、`-Python`、`-SwExe`、`-Port` 指定配置。

所有运行期目录由两个根变量推导：

| 变量 | 含义 | 默认值 |
| --- | --- | --- |
| `SW_FORGE_HOME` | 代码根 | 安装器解压后的 `sw-forge` 目录 |
| `SW_FORGE_WORK` | 数据根（`out` / `shots` / `logs` / `tests`） | `%LOCALAPPDATA%\sw-forge` |

配置优先级：单项环境变量 > `config.json` > 默认值。常见变量包括 `SW_FORGE_OUT_DIR`、`SW_FORGE_SHOTS_DIR`、`SW_FORGE_LOG_DIR`、`SW_FORGE_PYTHON`、`SW_EXE`、`SW_BRIDGE_PORT`。

## 使用方式

- **AI 助手 / Skill**：安装器默认同步技能文档；新会话中直接让助手调用工具即可。
- **命令行**：运行 `sw <op> '<json>'`，或使用生成的 `%LOCALAPPDATA%\sw-forge\bin\sw.cmd`。
- **HTTP 桥**：默认监听 `http://127.0.0.1:47901`，可用 `GET /health`、`GET /ops`、`POST /op` 调用。
- **MCP**：运行 `sw-forge-mcp.cmd`（stdio），或 `python packages/core/py/forge_mcp.py --http`。

宿主中使用 JS 工具包时，可把 Release 中对应的 `.tgz` 或本地 `packages/<域>` 目录作为本地依赖安装；npm 包名依次为 `sw-forge`、`sw-forge-feature`、`sw-forge-surface`、`sw-forge-mesh`、`sw-forge-param`。

## 发行包内容

每次 Release 由自动化流水线从上游 `LancelotBruce/sw-forge` 对应 tag 构建，包含：

- `sw-forge-vX.Y.Z.zip`：完整安装包（解压后顶层目录为 `sw-forge/`）
- `sw-forge-bundle.zip`：最新稳定安装包别名，供一键安装器使用
- `sw-forge-*.tgz`：五个 npm 包
- `SHA256SUMS.txt`：全部文件的 SHA-256 校验和

## 仓库说明

- 本仓：对外发行、安装入口、发布流水线与版本记录
- 源码与开发记录：[`LancelotBruce/sw-forge`](https://github.com/LancelotBruce/sw-forge)
- 本仓只负责分发，不维护第二份源码；功能修改请在上游仓库完成并打 tag，再在 Actions 中运行 Release 流水线。

## 许可

MIT License，见 [LICENSE](LICENSE)。