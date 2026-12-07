<a id="cli-reference-forma-and-forma-3d"></a>
# CLI 参考（forma 与 forma-3d）

Forma 提供两个命令行（CLI）可执行文件，它们基于相同的 `forma-lang` 与 `forma-core` crate（Rust 包）构建（版本 `v0.4.5`）：

- `forma`：由 `crates/forma-cli/src/main.rs` 编译得到的原生 Rust 二进制文件。
- `forma-3d`（在 npm 包中别名为 `forma`）：基于 Node.js（`>=18.0.0`）的 WebAssembly 封装，位于 `bin/forma.mjs`。

<a id="subcommands"></a>
## 子命令

| 子命令 | 原生 `forma` | WASM `forma-3d` | 说明 |
| --- | --- | --- | --- |
| `eval` | 是 | 是 | 从文件路径或标准输入（`-` 或省略）求值脚本，输出观测结果，并可选择导出网格、PNG 或 SVG。 |
| `lint` | 是 | 是 | 对脚本求值，并运行确定性的 Layer A 工艺规范检查（lint）以及成对装配接触图。 |
| `render` | 是 | 是 | 对脚本求值并渲染软件 PNG 预览（必须指定 `--out preview.png`；传入 `--scene` 可渲染全部零件）。 |
| `draw` | 是 | 是 | 对脚本求值并生成三视图正交 SVG 蓝图（必须指定 `--out blueprint.svg`；传入 `--scene` 可包含全部零件）。 |
| `spec` | 是 | 是 | 输出已编译的 `Forma-Pipe` 或 `Forma-DSL` 规范、渐进式 `--topic` 规范，或 `--gbnf` 语法。 |
| `mcp` | 独立二进制文件（`forma-mcp`） | 是（`forma-3d mcp` / `forma-3d-mcp`） | 启动基于标准输入输出（stdio）的 JSON-RPC 2.0 MCP 服务器。 |
| `version` / `--version` / `-V` | 是 | 是 | 输出 CLI 版本字符串（`forma 0.4.5`）。 |
| `help` / `--help` / `-h` | 是 | 是 | 输出用法摘要。 |

<a id="eval-options"></a>
## `eval` 选项

| 参数 | 默认值 | 原生 `forma` | WASM `forma-3d` | 行为 |
| --- | --- | --- | --- | --- |
| `--dialect`, `-d <pipe\|compact>` | `pipe` | 是 | 是 | 选择 `Forma-Pipe`（`pipe`）或 `Forma-DSL`（`compact`）。 |
| `--unit`, `-u <m\|cm\|mm\|um\|in\|ft>` | `m` | 是 | 是 | 在求值脚本前设置场景的初始模型单位。 |
| `--strict` | 启用 | 是 | 是 | 强制检查水密性、零非流形边、有限顶点以及非退化体积。 |
| `--no-strict` | 禁用 | 是 | 是 | 禁用严格不变量拒绝，并且不返回退出码 `3`。 |
| `--critique` | 禁用 | 是 | 是 | 追加确定性的工艺规范检查与装配接触诊断信息。 |
| `--json` | 禁用 | 是 | 是 | 将完整的 `Observation` JSON 输出到标准输出，而非紧凑文本。 |
| `--scene` | 禁用 | 是 | 是 | 将所有具名零件一起导出/渲染/绘制（`.glb`/`.blend` 节点、多对象 `.obj`/`.3mf`、多实体 `.step`、合并 `.stl`，以及完整场景的 `.png`/`.svg`）。不带 `--scene` 时，仅导出最后修改的零件（当 `parts > 1` 时，标准错误输出（stderr）中会有 `NOTE:` 提示）。 |
| `--out`, `-o <path>` | 无 | 是 | 是 | 导出网格（`.glb`、`.obj`、`.stl`、`.3mf`、`.step`、`.blend`，其中 `.blend` 通过 Blender 桥接导出）。 |
| `--render <path.png>` | 无 | 是 | 是 | 在执行 `eval` 的同时渲染 PNG 预览。 |
| `--view <view>` | `quad` | 是 | 是 | `--render` / `render` 的相机视角：`quad`、`front`、`back`、`right`、`left`、`top`、`iso`。 |
| `--size <px>` | `512` | 是 | 是 | 输出 PNG 的像素尺寸（`quad` 以 `size` 渲染四视图预览）。 |
| `--draw <path.svg>` | 无 | 是 | 是 | 输出三视图正交 SVG 工程图。 |
| `[file\|-]` | 标准输入（stdin） | 是 | 是 | 脚本文件路径；省略或为 `-` 时从标准输入读取。 |

<a id="render-draw-and-spec-options"></a>
## `render`、`draw` 与 `spec` 选项

<a id="render"></a>
### `render`

- 原生：`forma render [--dialect pipe|compact] [--unit m|cm|mm|um|in|ft] [--scene] [--view quad|front|back|right|left|top|iso] [--size 512] --out preview.png [file|-]`
- WASM：`forma-3d render [--dialect pipe|compact] [--unit m|cm|mm|um|in|ft] [--scene] [--view quad|front|back|right|left|top|iso] [--size 512] --out preview.png [file|-]`

<a id="draw"></a>
### `draw`

- 原生：`forma draw [--dialect pipe|compact] [--unit m|cm|mm|um|in|ft] [--scene] --out blueprint.svg [file|-]`
- WASM：`forma-3d draw [--dialect pipe|compact] [--unit m|cm|mm|um|in|ft] [--scene] --out blueprint.svg [file|-]`

<a id="spec"></a>
### `spec`

- 两个 CLI 均支持：`spec [--dialect pipe|compact] [--topic <deform|curves|uv|normals|remesh|scene>] [--gbnf]`（也接受位置参数形式的 topic，例如 `forma spec deform`）。

<a id="exit-codes"></a>
## 退出码

| 退出码 | 含义 |
| --- | --- |
| `0` | 求值以及所有请求的导出/渲染均成功。 |
| `1` | 脚本语法/求值错误、导出错误或文件 I/O 错误。 |
| `2` | 无效的 CLI 参数、缺少必需的参数值，或未知子命令。 |
| `3` | 严格流形/不变量检查失败（`--strict` 自动回滚，或 `obs.ok == false`，例如 `WT!=ok`、`NM>0`、自相交）。 |

<a id="environment-variables"></a>
## 环境变量

| 变量 | 适用范围 | 默认值 | 作用 |
| --- | --- | --- | --- |
| `BLENDER_BIN` | 原生 `forma`/`forma-mcp` 以及 Node 的 `forma-3d`/`forma-3d-mcp` | `PATH` 中的 `blender`（或 macOS 上的 `/Applications/Blender.app/Contents/MacOS/Blender`） | 导出 `.blend` 时调用的本地 Blender 可执行文件路径。 |
| `FORMA_BIN` | `sandbox/forma.py` | 自动探测 | 在离线（air-gapped）Python 沙箱中，指定静态 `forma` 二进制文件的显式路径。 |

<a id="native-vs-wasm-parity-matrix"></a>
## 原生与 WASM 功能对照矩阵

| 能力 | 原生 `forma` | WASM `forma-3d` | 说明 |
| --- | --- | --- | --- |
| `Forma-Pipe` 与 `Forma-DSL` 求值 | 是 | 是 | 使用相同的 `forma-lang` 与 `forma-core` 代码。 |
| 脚本内的 `units("mm")` 声明 | 是 | 是 | 可在所有运行时环境中移植。 |
| CLI `--unit` / `-u` 参数 | 是 | 是 | 在求值脚本前设置初始单位。 |
| CLI `--view` 单视角 PNG 参数 | 是 | 是 | 两个 CLI 均支持 `quad`、`front`、`back`、`right`、`left`、`top`、`iso`。 |
| `.glb`、`.step`、`.3mf`、`.stl`、`.obj`、`.png`、`.svg` | 是 | 是 | 导出器与软件光栅化器完全相同。 |
| `.blend` 通过标准版 Blender 桥接导出 | 是 | 是（Node CLI/MCP） | 使用本地 Blender（`BLENDER_BIN` 或 `PATH` 中的 `blender`）。 |
| 内置 `mcp` 子命令 | 独立二进制文件（`forma-mcp`） | 是（`forma-3d mcp`） | 原生构建会分别生成 `forma` 与 `forma-mcp` 两个二进制文件。 |
