<a id="why-forma-exists"></a>
# Forma 存在的原因

Forma 之所以存在，是因为桌面端 3D 套件与 AI 编码智能体所优化的约束条件恰好相反。传统 CAD（计算机辅助设计）和 DCC（数字内容创作）工具（如 Blender，即 `bpy`）默认有人在实时 GPU 视口前工作，用鼠标点选面，并且能容忍数百兆字节的安装包。而自主智能体以无头（headless，即无图形界面）方式运行，上下文窗口中的每个 token 都要计费，除非引擎返回结构化的几何真值，否则它没有任何视觉反馈。

<a id="why-headless-desktop-3d-engines-struggle-under-ai-agents"></a>
## 无头桌面 3D 引擎为何难以适配 AI 智能体

当智能体通过 `bpy` 这类命令式 Python API 驱动桌面引擎时，会反复出现四类结构性失效模式（已在仓库的[第一阶段架构审计](../PHASE1_ARCHITECTURE_AUDIT.md)和[第一阶段基线报告](../PHASE1_BASELINE_REPORT.md)中通过实证记录）：

1. **脆弱的整数拓扑索引**：命令式网格脚本通过数字索引选取顶点、边和面（如 `faces[14]`）。上游的布尔运算或细分会为每个索引重新编号，使微小的修改悄无声息地破坏几何体。
2. **冗长的命令式样板代码**：仅用原生 Python 建模一个带法兰的支架，就需要数十次对象模式切换、修改器栈调用、bmesh 更新和变换清理。代码 token 越多，延迟和成本越高，语法错误与状态错误的机会也越多。
3. **无声的非流形失效**：布尔运算可能留下开放的边界边、反向绕序、零面积面或非流形接缝，且不抛出任何异常。下游切片软件或游戏引擎只有在脚本执行结束后才会发现损坏。
4. **部署体积过于庞大**：在 CI 执行器、边缘工作节点、离线沙箱或容器微服务中部署完整的桌面运行时（安装后 `>1 GB`），使快速、确定性的 3D 验证难以落地。

<a id="four-core-design-decisions-in-forma"></a>
## Forma 的四项核心设计决策

Forma 在内核层面解决这些失效模式，而不是用一层薄适配器包裹桌面程序。

<a id="semantic-selectors-instead-of-integer-indices"></a>
### 使用语义选择器替代整数索引

`forma-core` 中的每个基元和操作都会保留拓扑谱系，并为面打上语义标签（`top`、`bottom`、`front`、`back`、`left`、`right`、`hole`、`bevel`、`side`）。`vertical`、`top_rim`、`outer_rim`、`sharp` 等边选择器会根据当前几何动态解析，而不是依赖硬编码的顶点编号。即使经过五次布尔切割，智能体也无需知道这些布尔运算产生了多少个顶点，就能对每条竖直棱角做倒角。

<a id="watertightness-as-a-default-invariant-not-an-afterthought"></a>
### 水密性作为默认不变量，而非事后补救

Forma 以双精度（`f64`）多面体网格表示实体，并在求值后运行一次基于排序的单遍拓扑检查（`MeshInvariants`）。严格模式默认强制执行以下条件：闭合水密（`boundary_edges == 0`）、非流形边数为零、半边绕序一致、顶点坐标有限，以及体积紧致度非退化。当编辑破坏流形性时，内核会立即拒绝该编辑，而不是导出损坏的几何体。

<a id="copy-on-write-transactions-for-safe-exploration"></a>
### 通过写时复制事务实现安全探索

探索式建模中自然会出现布尔运算失败或倒角过激的情况。由于 `Scene` 将每个命名部件存储在 `Arc<PolyMesh>` 之后，因此在求值前或显式检查点处拍摄快照时，只需以 `O(1)` 时间克隆智能指针。若脚本出错或未通过严格验证，`Scene` 会自动恢复先前的网格指针和长度单位，使之前有效的工作不受影响。

<a id="compact-textual-observations-over-blind-execution"></a>
### 以紧凑的文本观测代替盲目执行

Forma 不会只返回无声的成功，也不会强迫智能体在每个中间步骤都渲染并解析图像。它会输出一个紧凑的观测通道（约 `100` 个 token），汇总顶点/面数量、水密性、非流形边数、亏格、体积、包围盒、语义标签分布，以及相对上一状态的变化量。调用方需要空间验证时，仍可获得 PNG 和 SVG 渲染图；而常规几何检查则保持低成本且具备确定性。

<a id="why-forma-enforces-strict-contributor-budgets"></a>
## 为什么 Forma 对贡献者实施严格的预算约束

Forma 的 [`CONTRIBUTING.md`](../../CONTRIBUTING.md) 将以下四项约束视为不可协商的架构不变量，而非可有可无的表面指标：

- **二进制体积小（原生 `~1.3–1.8 MB`，WASM `~0.8 MB`）**：不包含沉重的 C++ 几何内核，没有 GPU 驱动栈，npm 包也没有运行时依赖，因此在笔记本电脑、边缘工作节点、AWS Lambda、CI 容器和离线虚拟机上，冷启动都能保持在毫秒级。
- **MCP 接口体量低于 800 token（`723` 个 `o200k` token）**：附加到 MCP 会话的每个工具 schema 都会在对话的每一轮消耗上下文。将核心 MCP 接口保持为四个工具（`eval`、`inspect`、`tx`、`export`），并把冷门算子推迟到按需调用的 `inspect(topic)` 查询之后，能为用户的实际任务保留更多上下文余量。
- **默认严格流形性**：若要放弃水密性，必须显式选择，而不能静默发生。
- **专用接口采用按需启用的 crate（Rust 包单元）**：HTTP 微服务（`forma-server`）、WebAssembly 绑定（`forma-wasm`）以及计划中的领域扩展等能力，均不纳入 Cargo 的 `default-members`，因此只需核心 CLI 或 MCP 服务器的用户不会承担其编译时间或依赖成本。

<a id="further-reading"></a>
## 延伸阅读

- 参阅 [架构说明](architecture.md)，了解六个 Rust crate、事务型内核与四类运行时接口如何协同工作。
- 参阅 [扩展基准测试报告](../EXTENDED_BENCHMARK_REPORT.md)和[独立自动化验证报告](../VERIFICATION_REPORT.md)，了解 Forma 与无头 `bpy` 的实测对比数据。
