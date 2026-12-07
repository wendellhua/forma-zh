<a id="forma-benchmarks--verification-suite"></a>
# Forma 基准测试与验证套件

Forma 的独立几何验证、LLM 基准测试框架，以及归档的评估日志。

<a id="requirements"></a>
## 环境要求

- Python 3.10+，并安装 `trimesh`、`scipy`、`numpy`、`tiktoken`（如需生成图表，还需 `matplotlib`）。
- 已编译的 Forma 二进制文件（`cargo build --release`）。
- 可选：本地 Blender 可执行文件，用于 `bpy` 对比和 `.blend` 导入检查。若 `blender` 不在 `PATH` 中，请设置 `BLENDER_BIN=/path/to/blender`。
- 可选：运行 LLM 评估矩阵（`eval_baseline.py`、`eval_ablation.py`、`eval_matrix.py`）所需的 `OPENROUTER_API_KEY`。

<a id="key-scripts"></a>
## 关键脚本

| 脚本 | 用途 |
|---|---|
| `verify.py` | 独立网格验证器（基于 `trimesh` + `scipy` 的 Chamfer、Hausdorff-99、广义绕数 IoU、水密/非流形检查、16 层切片、Blender 导入检查）。 |
| `tasks.py` | 标准的 12 项精确尺寸基准任务定义，以及 Blender 参考网格生成器（`ref_meshes/*.glb`）。 |
| `gate_verify.py` | 端到端自动化验证门禁，覆盖全部 12 个标准几何体、MCP token 预算、二进制体积以及模糊测试套件。 |
| `verify_tier1_parity.py` | 针对 Blender 的变形器、曲线、LSCM UV 排样、QEM 抽稀和 Surface Nets 重网格化的一致性检查。 |
| `eval_baseline.py` / `eval_ablation.py` / `eval_matrix.py` | 多模型 LLM 评估框架（`bpy` 对比 `Forma-Pipe` / `Forma-DSL`）。 |

请在仓库根目录下直接运行脚本（例如 `python3 bench/gate_verify.py`）。

<a id="archived-optimization-scripts--results"></a>
## 归档的优化脚本与结果

- `results/` 存放 [`docs/EXTENDED_BENCHMARK_REPORT.md`](../docs/EXTENDED_BENCHMARK_REPORT.md) 所引用的原始 JSON/JSONL 试验日志，以及 `docs/` 中归档的报告。
- `colab_autoresearch.py`、`colab_autoresearch_w2.py`、`colab_autoresearch_w3.py`，以及 [`notebooks/forma_autoresearch_colab.ipynb`](../notebooks/forma_autoresearch_colab.ipynb) 是**历史优化脚本**，基于较早的中间提交编写（其内嵌的源码补丁已集成到 `crates/forma-core` 中，不打算在 `main` 上重新应用）。
