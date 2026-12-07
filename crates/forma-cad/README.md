<a id="forma-cad--opt-in-pure-rust-cad-stepnurbs-cnc-dfm--spatial-probing-plugin"></a>
# `forma-cad` — 可选的纯 Rust CAD、STEP/NURBS、CNC DFM 与空间探测插件

`forma-cad` 是 [Forma](../../README.md) 的可选配套 crate、CLI 二进制程序和 stdio MCP 服务器（与 [`forma-print`](../forma-print/README.md) 对应）。它**不在 `workspace.default-members` 中**，因此除非你主动启用，核心 `forma`、`forma-mcp` 和 `forma.wasm` 不会增加任何二进制体积或 token 开销。

核心的解析式 B-Rep STEP AP214 **导出**仍内置于 `forma-core`（`forma eval --out part.step`）。`forma-cad` 在其之上叠加了更深入的机械工程与交互式 CAD 工作流：

| 模块 | 功能 |
|---|---|
| `step_import` | 纯 Rust 的 ISO 10303-21 STEP AP203/AP214/AP242 解析器、检查器和解析式导入器（`PLANE`、`CYLINDRICAL_SURFACE`、`CONICAL_SURFACE`、`SPHERICAL_SURFACE`、`TOROIDAL_SURFACE`、`B_SPLINE_SURFACE_WITH_KNOTS`、`NEXT_ASSEMBLY_USAGE_OCCURRENCE` 树，以及 AP214 `COLOUR_RGB` 材质），并在导入的面上保留 `forma_core::AnalyticSurface` 标签。 |
| `nurbs` | 有理张量积 NURBS 曲面求值（Cox-de Boor 算法 A2.3 基函数及一阶偏导）、Coons 曲面、钳制均匀构造器，以及四边形/三角形细分。 |
| `cnc_dfm` | 6 项基于确定性规则的减材 CNC 可加工性检查，依托 `forma-core` 精确的 `AnalyticSurface` 与特征提取：`watertight_solid`、`bore_depth_ratio`、`internal_corner_radius`、`thin_wall_chatter`、`standard_drill_size`，以及 `setup_accessibility`（`3axis`/`5axis`/`lathe`，`alu6061`/`steel304`/`brass360`/`delrin`）。 |
| `fits` | ISO 286-1/2 孔轴公差与间隙/过渡/过盈配合计算器（`1..500 mm`，`IT5..IT11`），以及内置的 ISO 公制紧固件五金表（`M2`..`M12` 通孔、攻丝底孔、SHCS 沉孔和六角螺母槽）。 |
| `params` | 为 `.forma` 脚本提取双向参数化 schema（将顶层标量声明及可选的 `# [min..max, step=s] unit: Label` 注释转换为滑块规格，支持有界覆盖求值和变体漂移对比）。 |
| `spatial` | 对零件上某点进行解析曲面探测（`Plane`、`Cylinder` 孔/凸台直径与轴线、`Cone`、`Sphere`、`Torus`），以及跨参数化重建的持久命名 Spot 锚点验证（`on_surface` / `drifted` / `detached`）。 |

---

<a id="build--run"></a>
## 构建与运行

```bash
cargo build --release -p forma-cad
```

<a id="cli-examples"></a>
### CLI 示例

```bash
# Inspect an external or Forma-exported STEP assembly without tessellating
forma-cad inspect-step assembly.step --json

# Import a STEP file into Forma (preserving analytic surfaces & colors) and render/convert
forma-cad import-step assembly.step --out preview.png --view quad

# Run subtractive CNC machinability DFM checks
forma-cad cnc-check bracket.forma --machine 3axis --material alu6061

# Compute an ISO 286 hole/shaft fit or look up metric fastener clearance/counterbore dims
forma-cad fit 20 H7 g6
forma-cad hardware M4

# Extract parametric slider schema or re-evaluate a .forma script with bounded overrides
forma-cad params flange.forma --json
forma-cad params flange.forma --set width=80 --set bore_r=10 --out flange_v2.step

# Probe the exact analytic surface (plane vs cylindrical bore diameter) at a 3D point
forma-cad probe bracket.forma --point 7.9,0,0 --json
```

<a id="opt-in-mcp-server-forma-cad---mcp"></a>
### 可选 MCP 服务器（`forma-cad --mcp`）

在进行机械 CAD / STEP 导入 / CNC DFM 工作时，与 `forma-mcp` 一起添加：

```json
{
  "mcpServers": {
    "forma-cad": {
      "command": "/path/to/forma-cad",
      "args": ["--mcp"]
    }
  }
}
```

提供 6 个专注的工具：`cad_inspect_step`、`cad_import_step`、`cad_cnc_check`、`cad_iso_fit`、`cad_params` 和 `cad_probe`。
