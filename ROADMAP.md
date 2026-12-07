<a id="forma-roadmap"></a>
# Forma 路线图

快速了解当前可用的功能、接下来的计划以及可以切入的方向。开始之前请参阅 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

<a id="works-today-v045"></a>
## 当前可用（`v0.4.5`）

- **纯 Rust 水密网格内核：** 布尔运算（支持多孔批处理）、倒角、抽壳、支持折痕感知的 Catmull-Clark `subsurf`、体素 `remesh`、QEM `decimate`、`pipe`、`loft`、`sweep`、`thread`、`text3d`，以及线性和径向阵列。
- **`Forma-Pipe` 与严格安全性：** 语义选择器、相对放置（`on`、`align`）、`clearance()` / `section()` 查询、事务性回滚、默认严格的流形检查，以及 GBNF 语法。
- **零 GPU 可视化与 I/O：** 约 4 ms 的四视图 studio PNG 渲染器、矢量 SVG 蓝图、`.glb`/`.obj`/`.stl` 导入，以及 `.glb`/`.step`/`.3mf`/`.stl`/`.obj`/`.svg`/`.blend` 导出。
- **3D 打印插件（`forma-print` 第一层）：** 可选的工作区 crate（`crates/forma-print`，从 `default-members` 中排除，对核心的影响为 `0 bytes`），包含 18 种打印机配置、9 种材料、6 种热熔嵌件规格、9 项纯 Rust DFM 检查、四视图 DFM 热力图 PNG、自动定向、Deflate AMS/MMU `.3mf` 与毫米单位 `.step` 导出、可选的 `--mcp` 服务器、离线研究 RAG 知识库（`research/`），以及包含 222 项测试的 E2E 套件（`tests/e2e/`）。
- **分发：** 约 1.7–1.8 MB 的原生 CLI/MCP，约 0.8 MB 的 WASM npm 包（`forma-3d`），以及可选的 `forma-server`。

<a id="up-next"></a>
## 接下来的计划

| 方向 | 重点 | 说明 / 蓝图 | 里程碑 |
|---|---|---|---|
| **核心与工艺** | 弯曲刀具模糊测试、倒角钳制、`--critique` 检查、`assert` 空间约束、`def` 宏、剖切/线框预览 | [`contribute/craftsmanship.md`](contribute/craftsmanship.md) | [里程碑 #1](https://github.com/wrong-nebula/forma/milestone/1) |
| **3D 打印（`forma-print` 第二、三层）** | 第一层已发布（`crates/forma-print`）；下一步：SLA 吸盘/中空化、2D 平板排样、自动分割燕尾榫、PIP 铰链/关节、`@forma-3d/print` WASM、可选切片器 CLI 与局域网派发 | [`contribute/forma-print.md`](contribute/forma-print.md) | [里程碑 #2](https://github.com/wrong-nebula/forma/milestone/2) |
| **Unreal Engine（`forma-ue`）** | 可选 crate：`UCX_`/`UBX_` 碰撞外壳、光照贴图 UV2、自动 LOD、纯 Rust `.usda`（OpenUSD） | [`contribute/forma-ue.md`](contribute/forma-ue.md) | [里程碑 #3](https://github.com/wrong-nebula/forma/milestone/3) |

*后续 / 暂缓：* 曲率对齐的四边形重拓扑（`forma-retopo`）——可行性说明见 [`contribute/retopo.md`](contribute/retopo.md)。

<a id="separate-companion-apps-out-of-core-scope"></a>
## 独立配套应用（不在核心范围内）

为了保持 Forma 建模内核快速且精简，以下功能计划作为独立的配套应用或插件实现，消费 Forma 输出的 `.glb`，而不是放在核心中：

- **无头 PBR / EEVEE 风格渲染器**（一个受 Blender 渲染器和 EEVEE 启发的专用无界面渲染应用）。
- **角色绑定、蒙皮、形状键、动画重定向与贴图烘焙。**
