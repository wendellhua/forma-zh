<a id="contributing-to-forma"></a>
# 为 Forma 贡献代码

欢迎贡献！请查看 [`ROADMAP.md`](ROADMAP.md) 或 [`contribute/`](contribute/README.md) 中的蓝图，了解规划中的功能。

*（如果你是 AI 智能体，请参阅 [`AGENTS.md`](AGENTS.md) 和 [`SKILL.md`](SKILL.md)。）*

<a id="build--test"></a>
## 构建与测试

```bash
cargo test                # core unit, integration & fuzz-invariant tests
cargo build --release     # native CLI + MCP binaries
npm run build:wasm && npm test   # WASM bundle + npm smoke tests
```

可选 crate（Rust 包，不在 `default-members` 中）：`cargo build --release -p forma-server`。

<a id="repo-layout"></a>
## 仓库结构

- `crates/forma-core` — 网格内核、布尔运算、操作、UV、空间查询、预览渲染器、导入/导出
- `crates/forma-lang` — `Forma-Pipe` DSL、解析器、求值器、GBNF 语法
- `crates/forma-cli` / `forma-mcp` / `forma-wasm` — CLI、stdio MCP 服务器，以及 `forma-3d` WASM 包
- `crates/forma-server` — 可选的无界面 HTTP worker
- `contribute/` — 即将推出的功能和插件的蓝图与笔记

<a id="four-rules-to-keep-in-mind"></a>
## 需要牢记的四条规则

1. **保持核心精简：** 核心 `forma` 保持约 1.7–1.8 MB（原生）/ 约 0.8 MB（WASM）（纯 Rust，依赖最少）。
2. **保持 MCP 紧凑：** 核心 `forma-mcp` 须保持在 **800 个 `o200k` token 以内**（当前为 723）。
3. **默认严格水密：** `--strict` 必须拒绝非流形、开放边界、绕序反转、`NaN` 或零体积结果，并干净地回滚。
4. **领域流水线放在可选 crate 中：** 大型领域工作流（3D 打印、UE5 等）应放在各自的工作区 crate 中，并从 `default-members` 中排除（对核心增加 `0` 字节 / `0` token）。绑定、动画、贴图烘焙，以及完整的 PBR/EEVEE 级渲染属于独立的配套应用，不属于 Forma 核心。

<a id="sending-changes"></a>
## 提交变更

- **是 bug 修复或小改进？** 直接提交 PR，并附上覆盖该变更的测试。
- **是大型新功能、新操作或新插件 crate？** 请先开一个简短的 GitHub Issue，在投入大量时间开发之前就整体形态达成一致。
- 许可证：`GPL-3.0-or-later`（[`LICENSE`](LICENSE)）。
