<a id="core-craftsmanship--agent-piloting-blueprint"></a>
# 核心工艺与智能体驾驭蓝图

- **状态：** 里程碑 #1 已实现（里程碑 #2–#5 欢迎协助）
- **目标：** 核心（`forma-core` 与 `forma-lang`）
- **核心影响：** 严格零机器学习权重，`< 5 ms` 的确定性检查，干净的 `--critique` 构建输出 `0` 个额外 token
- **设计评审：** 每个功能 PR 均需设计评审（参见 [`CONTRIBUTING.md`](../CONTRIBUTING.md)）

---

<a id="architectural-principle"></a>
## 架构原则

**不要**在核心 `forma` 中捆绑本地神经网络评审模型——这会破坏约 1.7–1.8 MB（原生）/ 约 0.8 MB（WASM）、零 GPU 的体积目标，而且其 3D 空间判断能力仍弱于宿主的前沿模型。

取而代之，将质量反馈拆分为：
- **A 层（确定性，位于 `forma-core` 内，0 KB 权重，`< 5 ms`）：** 快速几何检查、空间断言，以及剖切/线框诊断视图。
- **B 层（宿主 VLM 视觉循环）：** 调用方智能体检查四视图渲染结果和确定性检查提示，以优化几何体。

---

<a id="prioritized-craftsmanship-features"></a>
## 优先级工艺功能

1. **确定性几何工艺评审器（`forma lint` / `--critique`，`invariants.rs` 与 `spatial.rs`）— ✅ 已实现：**
   - 干净的 `--critique` 构建输出 **0 个额外 token**（在 28 个参考模型和失败模型上验证，`0.0%` FPR / `100.0%` 召回率；含评估在内的端到端中位数为 `8.8 ms`）。
   - 可标记 `INVALID_SOLID`、`FLOATING_SHELL`、`DEGENERATE_FACES`（`> 0.5%`）、`THIN_WALL`（`wall_proxy < 0.005`）、`EXTREME_ASPECT`（`> 20:1`）、`GRAZING_GAP`（相对尺度 `5e-4 × pair_diag`）、`PART_INTERSECTION`，以及可选的 `RAW_BOX`（`--raw-box`）。
   - **后续改进：** 将 `THIN_WALL` 升级为基于 `features.rs` 中 `WallThicknessReport` 的向内射线 `min`/`p01`（以区分局部倒角/唇口刀刃与真正的薄壁），复用 `boolean::check_self_intersections`，并增加质心稳定性/倾覆悬垂检查。
   - **基于 BVH 加速的装配接触图（`spatial.rs`）：** 使用 `SpatialBvh`、严格内部穿刺见证以及向内面质心绕数消歧（区分齐平配合/精确销钉入孔的 `CONTACT` 与体积性的 `INTERSECTING`），计算零件间精确的两两接触关系（`INTERSECTING`、`CONTACT`、`NEAR_GAP`、`DISJOINT`）。通过 `forma lint [--json] [--raw-box]`、`forma eval --critique`、MCP `inspect({ lint: true })` 以及 WASM/JS `session.lint()` 暴露。“缺失硬件”这类语义判断有意保留在 **B 层**（宿主前沿 LLM）中完成。

2. **声明式空间断言与无状态运动扫描（`Forma-Pipe` 中的 `assert`）：**
   - 一行式工程约束，失败时自动回滚并给出精确差值：
     ```text
     assert clearance(shaft, bore) >= 0.005
     assert connected(assembly)
     assert grounded(base, z=0)
     assert section_loops(flange, z=0) == 6
     assert swing_clear(lid, housing, origin=(0,-0.05,0.04), axis=(1,0,0), deg=110, tol=2) >= 0.0003
     assert slide_clear(drawer, chassis, dir=(0,-1,0), dist=0.08, tol=0.002) >= 0.0003
     ```
   - **无状态运动间隙（`swing_clear` / `slide_clear`）：** 受 *Functionalization / GraFu*（[Zhao et al., SIGGRAPH Asia 2026](https://mingrui-zhao.github.io/Functionalization/)，`arXiv:2605.18010`）中几何摆动碰撞测试与运动校正阶段的启发，沿旋转弧或棱柱行程对刚体变换姿态进行采样，使用 AABB 剪枝和 `spatial::clearance()`，在 `< 5 ms` 内报告精确的碰撞角度/距离及命中质心，且不会在核心 `Scene` 中引入持久的绑定或动画状态。始终评估**精确的行程端点**（`0` 和 `max`），以及可选的 **`tol` 超程/公差极限余量**，使仅覆盖名义行程的扫描无法掩盖最坏行程下的碰撞。

3. **纯参数化宏（`def`）与惰性工业设计标准库（`inspect(topic="stdlib")`）：**
   - 可复用的子装配体（`def standoff(r_out, r_in, h) = ...`）。
   - 按需调用的高工艺细节配方（沉孔凸台、加强筋、卡扣唇边、法兰套环、卷节铰链、滑轨、哥特式拱形），通过 `inspect(topic=...)` 惰性加载，**基础 schema 的 token 开销为 0**。

4. **视觉评审渲染模式（`render.rs`）：**
   - `mode="section|wire|scale"` — 中平面剖切（显示内部壁面与间隙）、粘土加线框叠加，以及正交标尺刻度，用于紧凑的两轮视觉优化循环。

5. **可操作的掠过式布尔诊断（`boolean.rs`）：**
   - 当 `--strict` 回滚掠过式共面布尔运算时，精确定位有问题的边质心 `(x, y, z)`，并给出具体的重叠/延伸修复建议。

6. **智能体工作流护栏与插件易用性（`forma-mcp` / `forma-cli`）：**
   - **先定用途，先接口后外观：** 在细化之前，先决定 `render-only` 还是 `print`/`both`（预先锁定 `units("mm")`、打印孔位的更高 `segs`，以及实际壁厚），先对配合面和孔位建模再做美观倒角，并在可选清理操作（`remesh`/`decimate`）之前执行 `tx(checkpoint)`。
   - **零 token 的 MCP 提示词/资源与 `forma doctor`：** 在 `forma-mcp` 的 4 个工具之外提供入门工作流提示词/资源（额外工具 schema 开销为 `0` token），并为插件/CLI 安装提供轻量的离线 `forma doctor` 检查。
