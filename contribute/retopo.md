<a id="forma-retopo-curvature-aligned-quad-retopology-feasibility-note"></a>
# `forma-retopo`：曲率对齐的四边形重拓扑可行性说明

- **状态：** 可行性说明 / 暂缓
- **目标：** 可选工作区 crate（`crates/forma-retopo`，从 `default-members` 中排除）
- **核心影响：** 对核心 `forma` / `forma.wasm` 为 `0 bytes`，对核心 `forma-mcp` 为 `0 tokens`
- **设计评审：** 实现前需设计评审（参见 [`CONTRIBUTING.md`](../CONTRIBUTING.md)）

---

<a id="1-what-exists-in-core-today"></a>
## 1. 核心现有能力

- **体素四边形重网格化（`remesh(voxel_size=...)`，`remesh.rs`）：** 纯 Rust 的 Surface Nets 体素重网格化器，输出水密、流形的**全四边形**网格（`WT=ok NM=0`），耗时约 2–15 ms，并带有 Taubin 平滑和基于表面法线的体积校准。相当于 Blender 的 Voxel Remesh——适用于修复脏导入模型、融合重叠实体，或建立均匀的四边形密度。
- **Catmull-Clark 四边形细分（`subsurf`）**，支持折痕权重，以及保持水密的 **Link-Condition QEM 抽稀（`decimate`）**。
- **尚不支持：** 曲率对齐/边流重拓扑（Blender 的 QuadriFlow、Instant Meshes、Exoside Quad Remesher），用于有机形变的循环边。

---

<a id="2-feasibility-of-a-pure-rust-field-aligned-quad-remesher"></a>
## 2. 纯 Rust 场对齐四边形重网格化器的可行性

- **首选算法：** **Instant Meshes**（Jakob 等，2015 年——对外在 4-RoSy 方向场和四向位置场进行局部 Gauss-Seidel 松弛），它比 QuadriFlow 的全局最小代价网络流整数优化更契合 Forma 零重依赖的纯 Rust 架构。
- **预估规模：** 可用版本约 1,500–2,500 LOC（为满足严格的 `WT=ok NM=0` 需加固到约 2.5k–3.5k LOC），编译后约 40–90 KB。
- **主要工程风险：** 70% 以上的复杂度集中在四边形提取上（奇点、T 型接缝、非流形捏点以及尖锐折痕保持）。
- **建议：** 不纳入 `forma-core`；若扫描/雕刻模型的边流清理需求增长，则将其构建并测试为可选工作区 crate（`crates/forma-retopo`），以免影响核心水密性或二进制体积。
