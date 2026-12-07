> **项目来源声明**
>
> 本项目原始版本来源：[wrong-nebula/forma](https://github.com/wrong-nebula/forma)，原作者为 wrong-nebula（见 `package.json` 的 `author` 字段）。本仓库 [wendellhua/forma-zh](https://github.com/wendellhua/forma-zh) 为其中文化版本。许可证：GNU General Public License v3.0 or later（`GPL-3.0-or-later`），许可证全文见 [LICENSE](LICENSE)。
>
> **中文化目的**：本中文化版本仅为方便中文学习、中文语境下阅读与使用而制作，属于非官方中文化版本，与原项目作者/维护者无隶属或背书关系。译文由 AI 辅助生成，尚未经母语者逐句审校；如与英文原文有出入，以英文原版 [README.md](README.md) 为准。
>
> 原版权声明与许可全文完整保留，未作任何修改。商标等不在开源许可范围内的内容，按其原条款处理。
>
> **本次中文化范围**：README 与部分 docs/ 使用文档已译为中文；`AGENTS.md`、`SKILL.md`、`llms.txt`、`LICENSE`，以及被示例、测试或基准脚本读取、引用的文档保留英文原文。

<a id="forma"></a>
# Forma

**面向 AI 智能体的纯 Rust 无界面（headless）3D 多面体建模引擎，原生版约 1.7 MB、WASM 版约 0.8 MB，提供 CLI、WASM 与 MCP 服务器。**

<p align="center">
  <img src="assets/readme_hero.png" alt="Forma — 面向 AI 智能体的纯 Rust 版无界面 Blender 重写" width="100%" />
</p>

Forma 以单个纯 Rust 二进制文件，替代 AI 智能体场景下无界面 Blender 的 3D 网格建模、布尔运算与演示预览工作流。它用紧凑的声明式管道语言（`Forma-Pipe`）、语义化的边/面选择器、默认严格的流形（manifold）CSG（构造实体几何）布尔运算、事务性快照，以及内置的免 GPU 演示渲染器，取代了 953 MB 的桌面端软件栈和脆弱的 `bpy` 脚本。

| 指标 | 原版无界面 Blender 5.3（`bpy`） | **Forma** | 提升 |
|---|---:|---:|---:|
| **冷启动求值 + GLB 导出** | 1,306.8 ms | **15.3 ms**（8 模型套件；批量法兰件 `3.9 ms`） | **快约 77×–89 倍** |
| **补全 Token 数（12 模型平均）** | 合计 294,661 | **合计 84,551** | **少 3.49 倍**（最高 **15.5 倍**） |
| **通过率（12 个模型 / 9 个实验室）** | 79.1%（`bpy`） | **95.5% – 100%** | **+16.4 个百分点** |
| **二进制 / 安装体积** | 953 MB | **约 1.7–1.8 MB** 原生版（**约 0.8–0.99 MB** WASM 版） | **小约 530 倍** |
| **峰值内存 RSS** | 223 MB | **约 6–14 MB**（macOS `6.1 MB` / Linux `13.5 MB`） | **内存少约 16–36 倍** |
| **MCP 工具 Schema 预算** | — | **900 个 `o200k` token**（4 个工具，原生版与 WASM 版一致） | 合并为单轮的 `eval+out[]` |

---

<a id="features"></a>
## 功能特性

- **声明式 `Forma-Pipe` 语言：** 用清晰的链式写法组合基元与操作（`box | bevel | shell | cut`），并使用语义化选择器（`vertical`、`top_rim`、`bottom_rim`、`outer_rim`、`top`、`sides`），无需依赖脆弱的整数顶点索引。
- **快速、水密的纯 Rust 内核：** 双精度多面体网格内核（水密流形多边形/三角形），基于 BVH 定位的布尔运算（对多孔图案自动分批切块并回退），Link-Condition（链接条件）共面网格简化，保留环结构的倒角，抽壳/加厚（shell/solidify），感知折痕的 Catmull-Clark 细分曲面，以及 `pipe`、`loft`（`segs` 取值 8..128）、螺旋 `thread`、`sweep`、`text3d` 和 `pattern_linear`/`pattern_radial`。
- **空间约束、特征查询与确定性工艺检查（lint）：** 关系式放置（`| on(base)`、`| align(axis, min|center|max, val)`），基于 BVH 加速的三维 `clearance(a, b)`，二维 `section(part, z)` 环路/面积查询，确定性的 `features(part)` 几何事实提取（平面、孔/凸台、对称性、`min`/`p01`/`med` 壁厚，按零件惰性缓存，可通过 `forma inspect <mesh>` 或 MCP `inspect(part=...)` 获取），欧拉亏格（genus，`g`）诊断，以及 `forma lint` / `--critique` / MCP `inspect({ lint: true })`（零机器学习权重的工艺检查，加上成对的装配接触图：`INTERSECTING`、`CONTACT`、`NEAR_GAP`、`DISJOINT`；干净构建时额外输出 0 个 token）。
- **零 GPU 渲染与图纸：** 内置 4 视图（`quad`）或单视图（`front|back|right|left|top|iso`）工作室 PNG 渲染器，采用无分支的 SSAO-lite、深度轮廓线，以及 L1 流式的纯 Rust Deflate 压缩（约 20–75 KB 的 PNG，耗时约 2.8 ms），另有带尺寸标注的 1200×900 矢量 SVG 技术图纸（`forma draw`）。
- **通用导入、减面与导出：** 纯 Rust 的 `.glb`（glTF 2.0，Y 轴向上）、`.obj` 和 `.stl` 导入器（`load("item.glb")`），保持拓扑的 QEM 网格减面（`| decimate(0.5)`），原生 `.glb`（PBR + LSCM/triplanar UV），解析式 B-Rep（边界表示）ISO 10303-21 `.step` AP214（可提升 `PLANE`、`CYLINDRICAL_SURFACE`、`CONICAL_SURFACE`、`SPHERICAL_SURFACE`、`TOROIDAL_SURFACE`，边为精确的 `LINE`/`CIRCLE`/`ELLIPSE` 以及 C¹ 的 `B_SPLINE_CURVE`，已与 OpenCASCADE 8.0 比对验证，并对变形或导入的网格自动进行水密平面面片缝合），以及 `.3mf`、`.stl`、`.obj`、`.svg`、`.png` 和 `.blend`（通过可选的 Blender 桥接）。使用 `units("mm")`（或 `forma eval --unit mm`；默认单位为米）声明模型单位，`.3mf` 和 `.step` 会携带该单位，`.glb` 则会换算为米。
- **可选的无界面服务器（`forma-server`）：** 独立、可选启用的 HTTP/1.1 工作进程 crate（`cargo build --release -p forma-server`，紧凑的静态二进制，基于 `Dockerfile` 的 `scratch` 镜像小于 5 MB），对核心 `forma` CLI、`forma-mcp` 或 `forma-3d` npm/WASM 包没有任何影响。

---

<a id="quickstart"></a>
## 快速开始

<a id="option-1--zero-install-via-npm-cross-platform-wasm"></a>
### 方案一 — 通过 npm 免安装运行（跨平台 WASM）

```bash
npx -y forma-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

<a id="option-2--build-native-rust-binary-1718-mb"></a>
### 方案二 — 构建原生 Rust 二进制文件（约 1.7–1.8 MB）

```bash
git clone https://github.com/wrong-nebula/forma.git
cd forma
cargo build --release
./target/release/forma eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

<p align="center">
  <img src="assets/readme_quad_views.png" alt="内置纯 Rust 四视图工作室渲染" width="100%" />
</p>

---

<a id="for-ai-agents"></a>
## 面向 AI 智能体

Forma 设计为可通过 **MCP**、**CLI**、**Agent Skills（智能体技能）** 或 **GBNF 约束解码**，直接即插即用地供智能体使用：

- **让你的编程智能体自行完成 Forma 的安装配置：** 粘贴到 Claude Code、Codex、Cursor 或 Antigravity 中：
  ```text
  Run `curl -fsSL https://raw.githubusercontent.com/wrong-nebula/forma/main/docs/agent-setup.md`, read all of it, and set up Forma for me.
  ```
- **智能体安装配置操作手册：** [`docs/agent-setup.md`](docs/agent-setup.md)
- **LLM 智能体技能：** [`SKILL.md`](SKILL.md)
- **机器可读索引：** [`llms.txt`](llms.txt)
- **完整的智能体集成指南：** [`AGENTS.md`](AGENTS.md)
- **导出装配体：** [使用 CLI 或 MCP 将两个命名零件保存在同一个 GLB 中](AGENTS.md#export-two-named-parts-in-one-glb)
- **约束解码语法：** [`grammar/forma_pipe.gbnf`](grammar/forma_pipe.gbnf)（`forma spec --gbnf`）

<a id="cross-engine-goal-planner"></a>
### 跨引擎目标规划器

导出 CAD 时只需使用单个 Forma 生产者；或将其网格直接传给渲染器。需要时可使用条件化处理与动画功能。目标规划器从所请求的输出反向推导，选择生产者，并复用共享的前置步骤。刚性装配是可用方案之一。[目标规划器指南](https://github.com/wrong-nebula/forma/blob/main/examples/goal-planner/README.md)

可用的引擎包括：Forma（几何与 CAD 导出）、[Hullyeah](https://github.com/wrong-nebula/hullyeah)（网格预处理与碰撞凸包）、[BoneDry](https://github.com/wrong-nebula/bonedry)（骨骼绑定与动画）、[Jolteon](https://github.com/wrong-nebula/jolteon)（光照与渲染），以及可选的世界生成功能 [RootCause](https://github.com/wrong-nebula/forma/blob/main/examples/goal-planner/README.md#rootcause-environments)。

<a id="mcp-server-setup-forma-mcp--npx--p-forma-3d-forma-3d-mcp"></a>
### MCP 服务器配置（`forma-mcp` / `npx -p forma-3d forma-3d-mcp`）

将 Forma 的 MCP 服务器添加到任意 MCP 客户端（4 个工具：`eval`、`inspect`、`tx`、`export`，总计 **900 个 `o200k` token**，支持融合的 `eval(out=[])`、批量的 `export(paths=[])`、命名 `view`、`inspect(part/lint)`、增量优先的 `observe()`、过期检测的 `sync:`，以及在原生与 WASM 版本中均可选的 `--log` JSONL 会话日志）：

```json
{
  "mcpServers": {
    "forma": {
      "command": "npx",
      "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"]
    }
  }
}
```

或直接在任意支持 shell 的智能体中调用：
```bash
forma spec                                                # ~485-token language reference
forma eval --strict --critique --out out.glb script.forma # transactional eval + 0-tok clean critique
forma inspect part.stl                                    # invariants + compiled CAD facts (planes, bores, wall thickness)
forma lint --json script.forma                            # Layer A geometric lint + contact graph
forma render --out preview.png script.forma               # 4-view studio PNG (~2.8 ms, zero GPU)
forma draw --out blueprint.svg script.forma               # dimensioned vector engineering blueprint
```

---

<a id="npm-package-forma-3d"></a>
## npm 包（`forma-3d`）

[![npm 版本](https://img.shields.io/npm/v/forma-3d?color=7ae08c&label=npm%20forma-3d)](https://www.npmjs.com/package/forma-3d)

通过 npm（[**npmjs.com/package/forma-3d**](https://www.npmjs.com/package/forma-3d)）安装或直接运行 Forma 的零依赖 WebAssembly 引擎，支持 macOS、Linux、Windows，也可在 JavaScript/TypeScript 中使用：

```bash
npm install forma-3d          # JS/TS ESM + WASM library + CLI + MCP server
npx -y forma-3d eval --strict --out part.glb script.forma
npx -y -p forma-3d forma-3d-mcp  # stdio MCP server
```

```js
import { evalPipe, exportMesh, renderPng } from "forma-3d";

const obs = await evalPipe(`flange = box(4, 2, 0.4) | cut(cyl(0.5, 1))`, { strict: true });
const glb = await exportMesh(`flange = box(4, 2, 0.4) | cut(cyl(0.5, 1))`, "glb");
const png = await renderPng(`flange = box(4, 2, 0.4) | cut(cyl(0.5, 1))`, 512);
```

---

<a id="where-forma-runs-edge-cloud-agent-vms--air-gapped-sandboxes"></a>
## Forma 的运行环境（边缘、云端、智能体虚拟机与离线沙箱）

由于 `wasm/forma.wasm` 是一个约 **0.8 MB、零导入的 WebAssembly 模块**（零 WASI，零顶层 `node:*` 导入），且静态 Linux 构建是约 **1.3 MB 的 LTO `musl` 二进制文件**（无 GPU，约 6–14 MB 内存），Forma 几乎可以在任何地方运行：

| 环境 | 提供商 / 运行时 | 运行方式 |
|---|---|---|
| **边缘与浏览器** | Cloudflare Workers、Vercel Edge、Netlify Edge、Deno Deploy、Supabase Edge Functions、Fastly Compute、Chrome/Safari/Firefox | 在 Cloudflare Workers 上零样板代码即可运行（`workerd` 会自动导入 `forma.wasm`）；其他平台使用 `forma-3d/edge` + `forma-3d/forma.wasm`（或 `fetch()`） |
| **无服务器与容器** | AWS Lambda（`x86_64` 与 Graviton `aarch64`）、ECS/Fargate、App Runner、Cloudflare Containers、Google Cloud Run、Fly.io、Azure、Railway、Render | 在 Node 运行时中执行 `npm install forma-3d`，或使用静态 `musl` 二进制文件，或使用 `< 5 MB` 的 `FROM scratch` [`Dockerfile`](Dockerfile)（`forma-server`） |
| **智能体虚拟机与笔记本** | `boat.dev`、Modal、E2B、Daytona、Google Colab、Kaggle、Codespaces、Gitpod | `npx -y forma-3d`、`cargo build --release`，或静态 Linux 二进制文件 |
| **无网络沙箱** | ChatGPT VM（Code Interpreter / 自定义 GPT）、离线 AWS Lambda 与容器 | 从 GitHub Releases 上传 `forma-sandbox-linux-x86_64.zip`（包含静态 `forma`、零依赖的 [`sandbox/forma.py`](sandbox/forma.py) 以及 `SKILL.md`） |

<a id="cloudflare-workers--edge--browsers"></a>
### Cloudflare Workers / 边缘 / 浏览器

`forma-3d` 没有顶层 `node:*` 导入。在 Cloudflare Workers 上，`workerd` 导出条件会自动选择 [`lib/workerd.mjs`](lib/workerd.mjs)（它静态导入 `../wasm/forma.wasm`，以使用 Wrangler 内置的 `CompiledWasm` 规则，并且在隔离实例陷入错误时自动恢复已缓存的 WASM 实例）：

```js
// Cloudflare Worker (zero boilerplate, no nodejs_compat required)
import { exportMesh } from "forma-3d";

export default {
  async fetch(req) {
    const glb = await exportMesh(await req.text(), "glb", { strict: true });
    return new Response(glb, { headers: { "content-type": "model/gltf-binary" } });
  },
};
```

```js
// Vercel Edge / Netlify Edge / Fastly (import ends in .wasm to match bundler rules)
import formaWasm from "forma-3d/forma.wasm";
import { exportMesh } from "forma-3d";
const glb = await exportMesh("a = box(1, 1, 1)", "glb", { wasm: formaWasm });

// Browser / Web Worker
import { loadForma } from "forma-3d/edge";
const engine = await loadForma(fetch("/forma.wasm"));
```

<a id="no-network-sandboxes-chatgpt-vm--aws-lambda-python"></a>
### 无网络沙箱（ChatGPT VM 与 AWS Lambda Python）

GitHub Releases 提供静态的 `x86_64-unknown-linux-musl` 与 `aarch64-unknown-linux-musl` 二进制文件（`forma` CLI 与 `forma-server`），以及单文件离线套件（`forma-sandbox-linux-x86_64.zip`，包含 `forma`、[`sandbox/forma.py`](sandbox/forma.py) 和 `SKILL.md`）。当挂载在 `noexec` 卷上时（例如 ChatGPT VM 中的 `/mnt/data`），`sandbox/forma.py` 会自动将二进制文件复制到 `/tmp/forma` 并执行 `chmod +x`：

```python
import sys, zipfile
zipfile.ZipFile("/mnt/data/forma-sandbox-linux-x86_64.zip").extractall("/tmp/forma_kit")
sys.path.insert(0, "/tmp/forma_kit")
import forma

print(forma.eval_pipe(
    "flange = box(4, 2, 0.4) | cut(cyl(0.5, 1))",
    out="/mnt/data/flange.glb",
    render="/mnt/data/flange.png",
))
```

---

<a id="documentation"></a>
## 文档

从 [**文档中心（`docs/README.md`）**](docs/README.md) 开始，或直接跳转到具体指南：

| 目标 | 指南 |
|---|---|
| 逐步构建第一个水密三维零件 | [教程：构建你的第一个水密三维零件](docs/tutorials/first-part.md) |
| 连接 Claude Code、Cursor、Codex、ChatGPT VM 或本地 LLM | [如何连接 AI 智能体（MCP、CLI、GBNF 与沙箱）](docs/how-to/connect-ai-agents.md) |
| 在 Node.js、Cloudflare Workers、边缘或浏览器中嵌入 `forma-3d` | [如何在 JS、边缘与浏览器中嵌入 forma-3d](docs/how-to/embed-wasm-js.md) |
| 部署 `forma-server`、Docker、AWS Lambda 或离线沙箱 | [如何部署 Forma（HTTP、Docker、云与沙箱）](docs/how-to/deploy-http-server.md) |
| 使用 `mm`/`in` 作为单位建模，或修复与减面已有网格 | [如何处理单位与已有网格](docs/how-to/units-and-mesh-processing.md) |
| CLI 参数、退出码，以及原生版与 WASM 版的一致性 | [参考：CLI（`forma` 与 `forma-3d`）](docs/reference/cli.md) |
| `Forma-Pipe`、`Forma-DSL`、单位与格式矩阵 | [参考：语言、单位与格式](docs/reference/language-and-formats.md) |
| MCP 模式、JS/TS/Edge API 与 HTTP 端点及限制 | [参考：MCP、JS/TS/Edge 与 HTTP 接口](docs/reference/apis.md) |
| 设计理由、6 个 crate 的工作区与事务性内核 | [为什么需要 Forma](docs/explanation/why-forma.md) · [架构](docs/explanation/architecture.md) |

---

<a id="benchmarks"></a>
## 基准测试

所有模型均在原生无界面 **Blender 5.3.0（`bpy`）** 与 **Forma（`Forma-Pipe`）** 上进行正面对比评测，覆盖 6 个跨类别的精确尺寸任务（`flange_plate`、`pipe_tee`、`beveled_enclosure`、`hex_nut`、`subdiv_mug`、`pedestal_bowl`），并使用 `trimesh` + `scipy` 独立验证（Chamfer 距离、Hausdorff-99、广义绕数（Generalized Winding Number）体积 IoU、水密/0 非流形检查，以及 16 层平面可切片性）。

<p align="center">
  <img src="assets/readme_benchmarks.png" alt="12 模型基准测试结果：Forma 与原版 Blender 5.3 对比" width="100%" />
</p>

<a id="1-cross-lab-results--12-models-across-9-labs-low-reasoning"></a>
### 1. 跨实验室结果 — 9 个实验室的 12 个模型（`low` 推理强度）

| 模型 | `bpy` 通过率（P@1 / P@3） | **Forma 通过率（P@1 / P@3）** | `bpy` Token（API / 补全） | **Forma Token（API / 补全）** | `bpy` 平均 IoU | **Forma 平均 IoU** | 补全 Token 减少倍数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `anthropic/claude-opus-5.5` | 4/6 · 6/6 | **6/6 · 6/6** | 15,139 / 9,333 | **6,140 / 731** | 0.973 | **0.980** | **12.77×** |
| `anthropic/claude-haiku-5.5` | 4/6 · 5/6 | **3/6 · 6/6**\* | 36,296 / 25,815 | **18,159 / 8,474** | 0.807 | **0.978** | **3.05×** |
| `google/gemini-4-neon` | 4/6 · 6/6 | **5/6 · 6/6** | 28,447 / 20,867 | **12,938 / 7,388** | 0.970 | **0.974** | **2.82×** |
| `google/gemini-4-hydrogen` | 3/6 · 5/6 | **5/6 · 6/6** | 27,794 / 18,297 | **10,157 / 5,020** | 0.818 | **0.989** | **3.64×** |
| `openai/gpt-6.2-astra` | 4/6 · 6/6 | **4/6 · 6/6** | 9,914 / 5,787 | **6,798 / 950** | 0.970 | **0.978** | **6.09×** |
| `openai/gpt-6.2-sol` | 4/6 · 6/6 | **4/6 · 6/6** | 10,333 / 6,239 | **7,126 / 1,243** | 0.968 | **0.972** | **5.02×** |
| `qwen/qwen4-max` | 2/6 · 4/6 | **4/6 · 6/6** | 43,265 / 36,827 | **19,161 / 12,133** | 0.651 | **0.965** | **3.04×** |
| `z-ai/glm-5.4` | 5/6 · 6/6 | **3/6 · 6/6** | 9,380 / 6,151 | **11,632 / 2,696** | 0.960 | **0.985** | **2.28×** |
| `x-ai/grok-4.7` | 5/6 · 6/6 | **4/6 · 6/6** | 88,001 / 76,397 | **30,024 / 14,558** | 0.966 | **0.972** | **5.25×** |
| `deepseek/deepseek-v4.1-flash` | 1/6 · 1/6 | **3/6 · 4/6** | 61,812 / 56,599 | **37,825 / 29,120** | 0.167 | **0.661** | **1.94×** |
| `tencent/hy4-flash` (`none`) | 1/6 · 1/6 | **3/6 · 5/6** | 52,799 / 22,079 | **10,497 / 1,574** | 0.159 | **0.924** | **14.03×** |
| `mistralai/mistral-large-4-0`† | 0/1 · 1/1 | **1/1 · 1/1** | 12,666 / 10,270 | **1,331 / 664** | 1.000 | **1.000** | **15.47×** |
| **汇总（67 组配对试验）** | **55.2% · 79.1%** | **67.2% · 95.5%** | **395,846 / 294,661** | **171,788 / 84,551** | **0.768** | **0.944** | **3.49×** |

*\*在后续 v0.2+ 版本的保环倒角修复之后，`claude-haiku-5.5` 的 Pass@1 提升至 **6/6（100%）**（API token 为 10,920），且 4 个重新测试的模型均达到 **24/24（100%）Pass@2**（平均 IoU 为 `0.980`）。*  
*†在上游服务商返回 HTTP 400 之前，已完成 1 组配对任务（`flange_plate`：Forma 单次 vs `bpy` 三轮）。*

<a id="2-reasoning-effort-scaling-claude-haiku-55-gpt-62-sol-gemini-4-hydrogen-qwen4-max"></a>
### 2. 推理强度扩展（`claude-haiku-5.5`、`gpt-6.2-sol`、`gemini-4-hydrogen`、`qwen4-max`）

| 推理级别 | 配对任务数 | `bpy` Pass@3 | **Forma Pass@3** | `bpy` API / 成本 | **Forma API / 成本** | `bpy` IoU | **Forma IoU** | 成本降低倍数 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`none`** | 12 | 83.3% | **91.7%** | 53,812 / \$0.100 | **22,453 / \$0.012** | 0.792 | **0.925** | **8.57×** |
| **`low`** | 24 | 83.3% | **100.0%** | 117,688 / \$0.402 | **54,603 / \$0.132** | 0.811 | **0.976** | **3.05×** |
| **`medium`** | 24 | 83.3% | **100.0%** | 178,275 / \$0.693 | **56,488 / \$0.202** | 0.834 | **0.975** | **3.44×** |
| **`high`** | 24 | 83.3% | **95.8%** | 269,423 / \$1.285 | **80,107 / \$0.326** | 0.864 | **0.941** | **3.95×** |

<a id="3-full-12-task-suite-summary-4-model-families-144-trials"></a>
### 3. 12 项任务完整套件汇总（4 个模型系列，144 次试验）

| 指标 | 原版 Blender 5.3（`bpy`） | **Forma（`Forma-Pipe`）** | 增益 |
|---|---:|---:|---:|
| **Pass@1 / Pass@3** | 68.8% / 85.4% | **81.2% / 97.9%** | **+12.5 个百分点** |
| **中位代码 Token 数（`o200k`）** | 644 | **115** | **短 5.60 倍** |
| **平均体积 IoU** | 0.8421 | **0.9814** | **+0.1393** |
| **全部 12 个标准网格（构建 + `.glb`）** | 约 15,600 ms | **总计 61.2 ms（`5.1 ms/网格`）** | **12/12 `WT=ok NM=0`** |
| **模糊测试与确定性** | — | **11,000 次操作，耗时 `2.46 s`（`0.22 ms/次`）** | **0 次 panic · 0 个 NaN · `.glb` 逐字节一致** |

<a id="4-agent-workflow--100-scene-diverse-stress-matrix-native--wasm--trimesh"></a>
### 4. 智能体工作流与 100 场景多样化压力矩阵（原生 + WASM + `trimesh`）

在涵盖 `um`/`mm`/`cm`/`in`/`m`/`ft` 尺度、1–30 个零件、7 种导出格式和 7 种渲染视图的 **100 个多样化三维模型与装配体** 上完成验证（[`bench/stress_matrix_100.py`](bench/stress_matrix_100.py)）：

| 指标 | 基线（`main`） | **优化后** | 增益 |
|---|---:|---:|---:|
| **通过情况与跨指令集一致性（原生 = WASM = `trimesh`）** | — | **100 / 100 通过** | `0` 失败，`WT=ok NM=0` |
| **MCP 工具调用轮次中位数（100 个场景）** | 6.0 | **1.0** | **减少 5.0 倍**（融合的 `eval(out=[])`） |
| **MCP 响应 Token 总数（100 个场景）** | 172,711 | **82,510** | **-52.2%** |
| **大型场景（`>=10` 个零件，Token 中位数）** | 5,531 | **1,922** | **-64.9%** |
| **增量编辑（增量优先的 `observe()`，中位数）** | 609 tok | **166 tok** | **-77.8%** |
| **单零件 `inspect(part=...)`（中位数）** | 637 tok | **110 tok** | **-82.4%** |
| **8 模型 CSG 内核套件（`perf_bench`，5 次运行中位数）** | 24.11 ms | **15.25 ms** | **快 1.58 倍**（`subdiv_mug` 为 **2.45 倍**） |
| **512×512 四视图工作室渲染（`render_512px`）** | 4.67 ms | **2.81 ms** | **快 1.66 倍**（`-39.8%`） |
| **Layer A `forma lint`（28 模型 Track D 套件）** | — | **0% 误报率（FPR）· 100% 召回率** | 干净的 `--critique` 额外 **0 token** |

完整日志与方法说明：[`docs/EXTENDED_BENCHMARK_REPORT.md`](docs/EXTENDED_BENCHMARK_REPORT.md) · [`docs/VERIFICATION_REPORT.md`](docs/VERIFICATION_REPORT.md) · [`bench/results/stress_matrix_100.json`](bench/results/stress_matrix_100.json)。

---

<a id="contributing--roadmap"></a>
## 贡献与路线图

欢迎贡献！请从以下内容开始：

- **贡献者指南：** [`CONTRIBUTING.md`](CONTRIBUTING.md) —— 构建/测试命令、crate 布局、不可妥协的二进制/Token/流形预算，以及设计评审流程。
- **公开路线图：** [`ROADMAP.md`](ROADMAP.md) —— 当前可用功能、计划中的核心改进、可选启用的零臃肿附加组件，以及配套应用的边界。
- **蓝图与 RFC：** [`contribute/`](contribute/README.md) —— 以下内容的详细规格：[`forma-print`](contribute/forma-print.md)（3D 打印 DFM 与多色 `.3mf`）、[`forma-ue`](contribute/forma-ue.md)（UE5 / OpenUSD）、[`craftsmanship`](contribute/craftsmanship.md) 与 [`retopo`](contribute/retopo.md)。

---

<a id="license"></a>
## 许可证

GNU 通用公共许可证第 3 版或更高版本（`GPL-3.0-or-later`）——参见 [`LICENSE`](LICENSE)。
