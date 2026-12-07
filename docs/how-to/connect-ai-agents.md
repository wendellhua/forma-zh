<a id="how-to-connect-ai-agents-mcp-cli-gbnf-and-sandboxes"></a>
# 如何连接 AI 智能体（MCP、CLI、GBNF 与沙箱）

本指南介绍如何通过 MCP、Shell CLI、语法约束解码或离线沙箱压缩包，将 AI 编码智能体、云虚拟机或本地大语言模型（LLM）接入 Forma。

<a id="option-a-connect-via-mcp-recommended-for-interactive-agents"></a>
## 方案 A：通过 MCP 接入（推荐用于交互式智能体）

Forma 提供基于 stdio 的 JSON-RPC 2.0 MCP 服务器（`protocolVersion: "2024-11-05"`），包含四个工具（`eval`、`inspect`、`tx`、`export`），合计 `721` 个 `o200k` token。

<a id="zero-install-setup-with-npm-forma-3d-mcp"></a>
### 通过 npm 零安装配置（`forma-3d-mcp`）

在你的 MCP 客户端配置中添加以下条目（Claude Code 使用 `.mcp.json`，Cursor 使用 `.cursor/mcp.json`，Antigravity 使用 `mcp_config.json`，Codex 使用其 MCP 配置）：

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

<a id="native-rust-binary-setup-forma-mcp"></a>
### 原生 Rust 二进制配置（`forma-mcp`）

若你已构建原生工作区（`cargo build --release`），可将客户端指向 `target/release/forma-mcp` 以降低启动延迟（只要本地安装了 Blender，`forma-mcp` 与 `forma-3d-mcp` 都支持导出 `.blend`）：

```json
{
  "mcpServers": {
    "forma": {
      "command": "/absolute/path/to/forma/target/release/forma-mcp"
    }
  }
}
```

<a id="verify-the-mcp-server-over-stdio"></a>
### 通过 stdio 验证 MCP 服务器

发送 `initialize` 与 `tools/list` 请求，确认服务器返回全部四个工具：

```bash
printf '%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | npx -y -p forma-3d forma-3d-mcp
```

预期结果：两行 JSON-RPC 响应，其中 `id: 2` 的响应列出 `eval`、`inspect`、`tx` 和 `export`。

<a id="token-efficient-agent-sessions-batching-checkpoints-and-progressive-topic-specs"></a>
## 高 token 效率的智能体会话（批处理、检查点与渐进式主题规范）

1. **将完整的零件或装配体批量合并到 1–2 次 `eval` 调用中**，参数为 `{"code": "...", "strict": true}`。标量变量可在多次 MCP `eval` 调用之间保留（并可通过 `tx` 回滚）；`def name(p1, p2=default) = expr` 和 `[expr for i in range(n)]` 可避免重复代码；以 `_` 开头的网格变量（如 `_tmp = ...`）保持局部作用域，不会污染 `scene.parts`；`del("name")` 可删除过时的部件。若任一语句失败，或违反水密性（`WT!=ok`、`NM>0`、`NaN` 或退化体积），Forma 会自动同时回滚几何体与标量。
2. **有选择地使用检查点。** 由于 `eval` 出错时已会自动回滚，因此只需在真正的探索性编辑之前调用 `tx`（参数为 `{"action": "checkpoint", "tag": "base"}`），即使这些编辑成功，你也可能想将其丢弃。使用 `{"action": "rollback", "tag": "base"}` 可回退到检查点，或使用 `{"action": "undo"}` 撤销一次求值。
3. **按需加载专用算子**：通过带 `topic` 参数的 `inspect` 调用加载，避免基础系统提示词变得臃肿：
   - `{"topic": "deform"}`：`solidify`、`deform("bend"|"twist"|"taper"|"curve"|"lattice")`。
   - `{"topic": "curves"}`：`bezier`、`nurbs`、`extrude2d(..., holes=...)`、`sweep`。
   - `{"topic": "uv"}`（别名 `"normals"`）：`smooth`、`flat`、`unwrap`、`decimate`。
   - `{"topic": "remesh"}`：`remesh`、`bisect`、`load`。
   - `{"topic": "scene"}`：多部件场景导出与渲染（针对 `.glb`、`.blend`、`.png` 和 `.svg` 使用 `export(..., scene: true)`）、`_tmp` 局部变量以及 `del("name")`。
4. **一次预览，然后导出：** 调用 `export`，参数为 `{"path": "preview.png", "scene": true, "size": 512}`（或 `{"path": "blueprint.svg", "scene": true}`），连同材质一起直观核对所有命名场景部件，无需借助布尔合并的虚拟装配体；随后导出最终资产（`{"path": "model.glb"}`、`{"path": "model.blend"}` 或 `{"path": "scene.glb", "scene": true}`）。

<a id="option-b-drive-forma-from-a-shell-capable-agent-or-vm-boatdev-e2b-modal"></a>
## 方案 B：从支持 Shell 的智能体或虚拟机中驱动 Forma（`boat.dev`、E2B、Modal）

具备终端访问能力的智能体（Claude Code、Codex、`boat.dev`、E2B、Modal、Daytona）无需任何 MCP 配置，即可直接使用开箱即用的 [`SKILL.md`](../../SKILL.md) 文件：

1. 将 [`SKILL.md`](../../SKILL.md) 复制到智能体的技能目录中（或保留在仓库根目录）。
2. 指示智能体使用 `npx forma-3d spec`（原生环境下为 `forma spec`）获取一次已编译的语言参考，并通过 `eval --strict` 运行每个脚本。
3. 在自动化流程中检查退出码：`0` 表示几何体有效，`3` 表示严格不变量检查失败（`WT!=ok` 或 `NM>0`）。

<a id="option-c-air-gapped--no-network-sandboxes-chatgpt-vm--custom-gpts"></a>
## 方案 C：离线 / 无网络沙箱（ChatGPT 虚拟机与自定义 GPT）

在没有外网连接的离线容器中（如 ChatGPT Code Interpreter），请从 GitHub Releases 上传 `forma-sandbox-linux-x86_64.zip`（其中包含静态链接的 `musl` 版 `forma`、零依赖的 [`sandbox/forma.py`](../../sandbox/forma.py) 以及 `SKILL.md`）：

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

`sandbox/forma.py` 会自动将二进制文件从 `noexec` 挂载点（如 `/mnt/data`）复制到 `/tmp/forma`，并执行 `chmod 0755`。

<a id="option-d-constrain-local-llms-with-the-gbnf-grammar"></a>
## 方案 D：使用 GBNF 语法约束本地大语言模型

对于 `llama.cpp`、`vLLM` 或 `XGrammar`，可直接从 CLI 导出内嵌的 `Forma-Pipe` 语法：

```bash
npx forma-3d spec --gbnf > forma_pipe.gbnf
```

将 `forma_pipe.gbnf` 传给本地采样器（例如在 `llama-cli` / `llama-server` 中使用 `--grammar-file forma_pipe.gbnf`），使模型每次生成都输出语法有效的 `Forma-Pipe` 语句。

<a id="related-references"></a>
## 相关参考

- [参考：MCP、JS/TS 与 HTTP API](../reference/apis.md)
- [参考：语言、单位与格式](../reference/language-and-formats.md)
