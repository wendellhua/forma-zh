> [!NOTE]
> **归档的工程快照（初始 v0.1 架构研究）。** 二进制大小、内存数据与架构细节均基于最初的、构建前的 Blender 审计。当前 `v0.4.5` 的架构与规格，请参阅 [docs/explanation/architecture.md](explanation/architecture.md) 与 [README.md](../README.md)。

<a id="phase-11--blender-530-architecture-audit--build-vs-slice-decision-record"></a>
# 第一阶段 1.1 — Blender 5.3.0 架构审计与自建/裁剪决策记录

<a id="1-raw-measurements-on-installed-blender-530-macos-arm64"></a>
## 1. 在已安装的 Blender 5.3.0 上的原始测量数据（macOS arm64）

检查目标：`/Applications/Blender.app/Contents/MacOS/Blender`（`Blender 5.3.0`，发布哈希 `02f0899d78e3`，CMake Release 构建）。

<a id="11-binary--dependency-footprint"></a>
### 1.1 二进制与依赖体积
| 产物 | 实测大小 | 说明 |
|---|---:|---|
| `/Applications/Blender.app` | **953 MB** | 完整应用包 |
| `Contents/MacOS/Blender` | **200 MB** | 单体可执行文件，链接了 48 个以上框架/动态库 |
| `Contents/Resources/5.3` | **388 MB** | 脚本、内置 Python、数据文件、插件 |
| `Contents/Resources/lib` | **359 MB** | 共享库 |

在 `--background --factory-startup` 模式下仍被动态链接进 `Blender` 的非建模库（通过 `otool -L` 验证）：
- **渲染 / 着色 / 降噪 / USD：** `libopenvdb.dylib`（63 MB）、`libOpenImageDenoise_core.dylib`（45 MB）、`libOpenImageIO.dylib`（16 MB）、`libembree4.dylib`（14 MB）、`libusd_ms.dylib`、`libOpenColorIO.dylib`（6.6 MB）、`libMaterialX*.dylib`（约 6 MB）、`liboslexec`/`liboslcomp`
- **GUI / 音频 / 视频 / XR / 跟踪：** `AppKit`、`Cocoa`、`Carbon`、`Metal`、`OpenGL`、`AudioUnit`、`CoreAudio`、`OpenAL`、`VideoToolbox`、`libSDL3.dylib`（2.6 MB）、`libopenxr_loader.dylib`、`libceres.dylib`（8.3 MB）、`libopentimelineio.dylib`、`libJolt.dylib`（2.6 MB）

<a id="12-latency--memory-benchmarks-5-runs---background---factory-startup"></a>
### 1.2 延迟与内存基准（5 次运行，`--background --factory-startup`）
| 工作负载 | 中位墙钟时间 | 最小 / 最大 | 峰值 RSS |
|---|---:|---:|---:|
| 冷启动（`pass`） | **672.6 ms** | 664.0 / 1522.3 ms | **223 MB** |
| 5 次 `bpy.ops` 布尔运算 + 倒角 + `.glb` 导出 | **947.5 ms** | 891.0 / 987.9 ms | — |
| 纯进程内 `bmesh`（3 次细分 + 倒角 → 3,434 V / 3,432 F） | **4.14 ms**（内部） | 总计 692.5 ms | — |

5 次 `bpy.ops` 布尔 + 倒角 + `.glb` 流程的内部耗时分解：
- `OPS_BOOL_MS`：**167.92 ms**（上下文切换、修改器栈、依赖图刷新、对象解除链接）
- `BEVEL_MS`：**5.14 ms**
- `GLB_MS`：**66.66 ms**（Python glTF 导出器序列化）
- **内部总耗时：** `239.71 ms`，而冷启动开销为 **672.6 ms**。

<a id="13-boolean-solver-robustness--speed-benchmark-blender-530"></a>
### 1.3 布尔求解器鲁棒性与速度基准（Blender 5.3.0）
工作负载 A：通过 `2×2×2` 立方体的 5 个圆柱形差集孔。
工作负载 B：两个 `2×2×2` 立方体在 `x = 1.0` 处偏移后的共面并集（精确的期望体积 = `12.0`）。

| 求解器 | 5 次差集耗时 | 结果拓扑 | 共面并集体积（期望 12.0） | 共面非流形边数 |
|---|---:|---|---:|---:|
| `FLOAT` | 14.46 ms | 186 V / 96 F | **8.0000（错误）** | **22（损坏）** |
| `EXACT` | 141.35 ms | 186 V / 96 F | 12.0000 | 0 |
| `MANIFOLD` | **16.82 ms** | 186 V / 96 F | **12.0000** | **0** |

**关键发现：** 标准浮点布尔运算会在没有抛出异常的情况下悄然破坏共面几何（22 条非流形边，体积误差 33%）。对于自主运行的 LLM 智能体而言，这是一种致命的静默失败模式。流形保证的布尔运算比精确算术快 **8.4 倍**，同时保持 100% 的流形性与精确体积。

---

<a id="2-source-dependency-boundary-audit-bmesh-geometry-modifiers"></a>
## 2. 源码依赖边界审计（`bmesh`、`geometry`、`modifiers`）

在 Blender 的源码树中：
- `source/blender/bmesh/`（`bf_bmesh`）直接依赖 `bf_blenlib`（`BLI_mempool`、数学库、容器）以及 `bf_dna`（用于 `Mesh`、`CustomData` 的 `makesdna` 结构体）。
- `source/blender/geometry/` 与 `source/blender/modifiers/` 位于 `bf_bmesh` 与 `bf_blenkernel`（`BKE`）之上，引入了 `depsgraph`、`makesrna`、`ID` 数据块、`Main` 场景数据库，以及场景/对象上下文求值。
- 即使以 `WITH_HEADLESS=ON` 与 `WITH_PYTHON_MODULE=ON` 编译 Blender：
  1. 仍会嵌入 `blenkernel`、`depsgraph`、`makesdna`/`makesrna` 以及 CPython 运行时（产物超过 150 MB，启动耗时数百毫秒）。
  2. 保留了 Blender 的**鼠标与视口心智模型**：模态的 `OBJECT`/`EDIT` 状态、隐式的活动对象与选择、短暂的整数元素索引（拓扑变化时 `face[42]` 即失效）、没有持久的拓扑命名与血缘关系、无法实现 O(1) 的写时复制事务分支，也缺少紧凑的、面向 LLM 的空间/拓扑反馈通道。

---

<a id="3-architecture-decision-clean-room-rust-modeling-kernel-forma"></a>
## 3. 架构决策：从零实现的 Rust 建模内核（`forma`）

**决策：** 从零构建一个无 GUI 的 **Rust 建模内核**（`forma`），而不是裁剪 Blender 的 CMake 源码树；同时保留**标准版 Blender 5.3.0** 作为外部基线，以及下游往返验证的基准（oracle）。

**量化依据：**
1. **占用空间与延迟：** 单个原生二进制文件（约 3–5 MB，对比 953 MB），冷启动 <5 ms（对比 673 ms），常驻内存 <15 MB（对比 223 MB），原生的 `.glb`/`.obj`/`.stl` 写入器耗时 <1 ms（对比 Python glTF 导出的 67 ms）。
2. **从第一天起即为智能体原生的数据模型：**
   - 显式的**半边 / 多面体 B-Rep**，带有**持久的拓扑血缘与语义标签**（用于解决 LLM 编辑中的拓扑命名问题，即 Topological Naming Problem）。
   - **谓词 / 语义选择器**（`top`、`bottom`、`normal(+z)`、`dihedral > 45`、`created_by(op)`、`tag(...)`），完全不依赖脆弱的整数索引。
   - **保证流形的 CSG / 布尔引擎**（基于 BSP、精确平面、保持流形的实体布尔运算，并附带水密性校验）+ **Catmull-Clark 细分** + **倒角 / 内缩 / 拉伸 / 循环切割 / 旋转 / 放样 / 扫掠 / 镜像 / 阵列 / 抽壳 / 偏移**。
   - **不可变 / 写时复制的事务快照与回滚**（`checkpoint`、`rollback`、`branch`），并在每次操作后自动进行拓扑不变量检查（2-流形性、欧拉–庞加莱公式、外向绕序、零退化/NaN 面、体积、包围盒）。
   - **双向紧凑观测通道（约 100–200 token）：** 每个操作都会返回结构化的几何/拓扑增量、具名零件包围盒以及不变量告警。
3. **零锁定与 Blender 互操作性：** 导出符合规范的 `.glb`、`.obj`、`.stl`，以及一个 `.blend` 转换脚本，该脚本已验证可在 `/Applications/Blender.app/Contents/MacOS/Blender --background` 下无警告运行。
