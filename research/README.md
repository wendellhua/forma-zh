<a id="forma-print-research-knowledge-base--rag-index"></a>
# Forma-Print 研究知识库与 RAG 索引

纯文本结构化研究语料库、仅依赖标准库的确定性 SQLite FTS5 + TF-IDF 混合 RAG 索引，以及用于支持 `crates/forma-print`（里程碑 M1–M3）的自动化验证套件。

---

<a id="1-zero-bloat--workspace-isolation-architecture"></a>
## 1. 零膨胀与工作区隔离架构

- **核心二进制 / WASM / npm 零占用：** `research/` 完全位于 `Cargo.toml`（`workspace.members` 与 `default-members`）和 `package.json`（`files`）之外。它对 `forma`、`forma-mcp`、`wasm/forma.wasm` 以及 npm 压缩包增加 **0 字节**，对核心 `forma-mcp` 增加 **0 token**。
- **可控存储（索引 `< 2 MB`）：** 不提交数 MB 的二进制 PDF、抓取的 HTML 转储或外部向量数据库权重，而是将所有一手研究提炼为规范化的 UTF-8 JSONL 记录（语料合计约 `283.5 KB` 原始数据，外加 `nurb_inspection.md`），并索引到单个确定性、经 `VACUUM` 压缩的 SQLite 数据库中（`research/rag/forma_print_kb.sqlite`，约 `1.72 MiB`，严格小于 `2 MiB`）。
- **零外部运行时依赖：** `build_rag.py` 与 `query_rag.py` 仅使用 **Python 3 标准库**（`sqlite3` 配合 FTS5 `porter unicode61`、`json`、`re`、`hashlib`、`math`、`pathlib`）。`validate_kb.py` 在安装了 `jsonschema` 时使用它，并附带严格的纯标准库 Draft 2020-12 回退实现（`--stdlib-only`）。

---

<a id="2-directory-layout"></a>
## 2. 目录结构

```text
research/
├── README.md                              # This document
├── schemas/
│   ├── software.schema.json               # Draft 2020-12 schema for R1 software records
│   ├── manufacturers.schema.json          # Draft 2020-12 schema for R2 manufacturer records
│   ├── papers.schema.json                 # Draft 2020-12 schema for R3 academic papers
│   └── rag_chunks.schema.json             # Draft 2020-12 schema for normalized RAG chunks
├── corpus/
│   ├── software.jsonl                     # 59 open-source 3D printing & agentic CAD tools
│   ├── manufacturers.jsonl                # 22 3D printer manufacturers / hardware ecosystems
│   └── papers.jsonl                       # 49 mesh-optimization & 3D-printing academic papers
├── reports/
│   └── nurb_inspection.md                 # Primary-source architectural inspection of Shpigford/nurb
├── rag/
│   ├── build_rag.py                       # Deterministic bit-identical SQLite FTS5 + TF-IDF builder
│   ├── query_rag.py                       # Hybrid BM25 + TF-IDF cosine CLI & Python API
│   └── forma_print_kb.sqlite              # Prebuilt compact RAG index (< 2 MiB, 448 chunks)
├── scripts/
│   ├── validate_kb.py                     # 5-stage offline KB, RAG & isolation validation suite
│   └── bench_efficiency.py                # Reproducible CLI/MCP/RAG efficiency & token benchmark
└── analysis/
    └── efficiency_justification.md        # 4-axis R5 efficiency & non-replacement justification report
```

---

<a id="3-corpus--schema-summary"></a>
## 3. 语料与 Schema 概要

| 来源 | 记录数 | 分块数 | 主要内容与策略 |
|---|---:|---:|---|
| `corpus/software.jsonl` | 59 | 177 | 切片器、网格修复与分析、主机/机队/耗材卷工具、固件、程序化 CAD/CLI、现代智能体 CAD（`nurb`、`nurb_benchmarks`）。 |
| `corpus/manufacturers.jsonl` | 22 | 160 | 直接的本地/云端协议、认证与局域网模式、监控/传感器，以及故障排除/故障码（按方面分块，外加 72 个按故障拆分的分块）。未公开文档的接口明确标记为 `not_publicly_documented` 或 `unavailable`。 |
| `corpus/papers.jsonl` | 49 | 98 | 在 7 个网格优化与可打印性类别间均衡分布，附已验证的 DOI/arXiv 编号（`10.*` / `arXiv:*`），并给出与 `forma-print` 的算法映射。 |
| `reports/nurb_inspection.md` | 1（13 个小节） | 13 | 对 `Shpigford/nurb`（`v1.6.0`/`v1.17.0`）及 `Shpigford/nurb-benchmarks` 的深入架构分析。 |
| **合计** | **130 + 1 份报告** | **448** | **逐位确定的 SQLite 索引（`forma_print_kb.sqlite`）** |

---

<a id="4-building--querying-the-rag-database"></a>
## 4. 构建与查询 RAG 数据库

<a id="build--rebuild-build_ragpy"></a>
### 构建 / 重建（`build_rag.py`）

```bash
python3 research/rag/build_rag.py
```

主要选项：
- `--db <path>`：覆盖输出的 SQLite 路径（默认：`research/rag/forma_print_kb.sqlite`）。
- `--emit-chunks-jsonl`：可选开关，同时导出 `research/rag/chunks.jsonl`（默认省略，以防仓库膨胀）。
- `--chunks-jsonl <path>`：在启用 `--emit-chunks-jsonl` 时覆盖输出路径（默认：`research/rag/chunks.jsonl`）。
- `--check-size-mb <float>`：若构建的 SQLite 文件超过 `<float>` MiB 则失败（默认：`2.0`）。
- `--quiet`：不输出 JSON 构建摘要。

构建以原子方式执行（`<db>.tmp` -> `VACUUM;` -> `PRAGMA integrity_check;` -> 体积门禁 -> `os.replace`），`kb_manifest` 中不含易变时间戳，从而保证多次构建的 **SHA-256 逐位一致**。

<a id="cli-retrieval-query_ragpy"></a>
### 命令行检索（`query_rag.py`）

```bash
# Exact fault code lookup (punctuation-safe FTS5 sanitization)
python3 research/rag/query_rag.py --query "HMS_0700-0100-0002-0002" --domain manufacturer --top-k 3

# Protocol + technology faceted search
python3 research/rag/query_rag.py --query "WebSocket file upload" --tech msla --protocol sdcp --json

# Metadata-only fault prefix lookup
python3 research/rag/query_rag.py --fault-prefix HMS_ --top-k 5 --json

# Academic paper & architectural report retrieval
python3 research/rag/query_rag.py --query "overhang support bridging" --domain paper --top-k 3
python3 research/rag/query_rag.py --query "checks.py probe.py" --domain report --top-k 3
```

支持的参数：`--query`、`--domain`（`software|manufacturer|paper|report`）、`--tech`（`fdm|msla|sla|sls`）、`--manufacturer`、`--protocol`、`--category`、`--fault-prefix`、`--top-k`（默认 `5`）、`--db`、`--json`。

<a id="python-api"></a>
### Python API

```python
from research.rag.query_rag import query_kb, search  # `search` is an alias for `query_kb`

resp = search(
    "Bambu Lab MQTTS FTPS LiDAR",
    domain="manufacturer",
    tech="fdm",
    top_k=3,
)
for hit in resp["results"]:
    print(hit["entity_id"], hit["score"], hit["source_url"])
```

**混合评分与安全性：**
1. 查询词元会经过清洗，并为 FTS5 `MATCH` 加上短语引号（`"tok1" OR "tok2"`），因此故障码（`HMS_0700-0100-0002-0002`、`#31208`、`ER18`）、运算符（`c++`、`AND`、`OR`、`NOT`）以及空查询或缺失查询都不会抛出 `sqlite3.OperationalError`。
2. 候选结果使用 `chunks_fts`（`porter unicode61`）和 `vocab_idf`，按 `0.55 * norm(BM25) + 0.45 * tfidf_cosine + exact_match_bonus` 排序，实现 `p95 < 100 ms`（通常为 `10–65 ms`）。

---

<a id="5-automated-validation-validate_kbpy"></a>
## 5. 自动化验证（`validate_kb.py`）

```bash
# Default validation (uses jsonschema if installed, else stdlib fallback)
python3 research/scripts/validate_kb.py

# Structured JSON output
python3 research/scripts/validate_kb.py --json

# Pure-stdlib Draft 2020-12 validator check (zero external Python dependencies)
python3 research/scripts/validate_kb.py --stdlib-only --json

# Rebuild DB, verify bit-identical determinism, and run all 5 stages
python3 research/scripts/validate_kb.py --rebuild-rag
```

验证阶段（仅当全部通过时退出码为 `0`）：
1. **Schema：** 解析并校验全部 4 个 Draft 2020-12 schema。
2. **语料不变量：** 校验全部 `59 + 22 + 49` 条记录、ID 唯一性、`source_verified == true`、非空且已去除首尾空白的字符串、统一的 `^https?://[^\s]+$` + `urlparse` URL，以及 DOI/arXiv 引文。
3. **密钥扫描：** 扫描 `research/` 下所有文本文件中的 API 密钥/令牌/UUIDv4 密钥，且从不打印匹配到的密钥内容。
4. **RAG 数据库与仓库隔离：** 验证 `PRAGMA integrity_check`、`kb_manifest` 一致性，依据 `rag_chunks.schema.json` + `content_hash` 校验**全部 448 行分块**，检查数据库体积 `< 2 MiB` 且不含 `.pdf`/`.html` 转储，并验证 Cargo `default-members`、`package.json` 与 `.gitignore` 的隔离配置。
5. **RAG 检索套件：** 在全部 4 个领域上运行示例查询，覆盖元数据过滤、故障码、变音符号、空白/标点/空/缺失等边界情况，并强制 `p95 < 100 ms`。

---

<a id="6-efficiency-benchmark--justification-analysis-m3--r5"></a>
## 6. 效率基准与论证分析（M3 / R5）

- **分析报告：** [`analysis/efficiency_justification.md`](analysis/efficiency_justification.md) — 从四个维度与前沿 LLM 的凭经验猜测进行对比（`准确性与幻觉缓解`、`延迟`、`Token 与计算成本`、`确定性几何与打印机 API 验证`），并明确说明不可替代的架构边界。
- **可复现基准（`bench_efficiency.py`）：** 在 `tempfile.TemporaryDirectory()` 中离线测量二进制/知识库体积、`o200k_base` 的 MCP schema 与工具调用 token、CLI 的 DFM/定向/`.3mf`/`.step` 的 `p50`/`p95` 延迟，以及 18 条查询的 RAG 压缩率：
  ```bash
  python3 research/scripts/bench_efficiency.py --json
  ```

---

<a id="7-secret--environment-hygiene"></a>
## 7. 密钥与环境卫生

- `.env` 与 `.env.*` 已在 `.gitignore` 中忽略，绝不可读取、打印或提交。
- 所有 RAG 构建、查询和验证检查均**完全离线**运行，无需任何 API 密钥，也不发起网络调用。
