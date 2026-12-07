<a id="how-to-work-with-units-and-process-existing-meshes"></a>
# 如何处理单位并加工现有网格

本指南介绍如何以毫米或英制单位创建尺寸精确的零件，以及如何导入、规范化、二分、修复或减面现有的 3D 网格。

<a id="declare-model-units-inside-your-script-portable-across-all-surfaces"></a>
## 在脚本中声明模型单位（可在所有接口间通用）

Forma 的几何体在内部不带单位（`1.0` 等于一个模型单位，默认为米）。在 `Forma-Pipe` 脚本的开头添加 `units("mm")`（或 `m`、`cm`、`um`、`in`、`ft`），使同一脚本在原生 CLI、`forma-3d` WASM CLI、MCP 服务器、JS/TS/Edge API 和 `forma-server` 中的行为完全一致：

```text
units("mm")
enclosure = box(100, 60, 25, z0=0)
  | bevel(vertical, 4)
  | shell(2.4, open_top=true)
```

你也可以在脚本之外设置起始单位：在两个 CLI（`forma` 与 `forma-3d`）上使用 `--unit`，在 JS/TS API 中使用 `{ unit: "mm" }`，或在 `forma-server`（`POST /v1/eval`）中使用 `"unit": "mm"`：

```bash
forma eval --unit mm --out enclosure.3mf enclosure.forma
npx forma-3d eval --unit mm --out enclosure.3mf enclosure.forma
```

<a id="verify-how-each-exporter-handles-your-declared-unit"></a>
## 验证各导出器如何处理已声明的单位

- `.3mf`：嵌入 `model/@unit`（`millimeter`、`meter`、`centimeter`、`micron`、`inch` 或 `foot`），使切片软件以真实物理尺寸打开零件。
- `.step`：在 STEP AP214 文件头中声明模型的长度单位。
- `.glb`：由于 glTF 2.0 规范要求单位为米，因此会自动按 `unit.meters_per_unit()` 缩放顶点位置（并将 Z 轴向上转换为 glTF 的 Y 轴向上）。
- `.svg`：使用你声明的单位符号（`mm`、`in`、`m` 等）标注正交视图的尺寸标注、尺寸和体积。
- `.stl` 和 `.obj`：没有标准的单位元数据字段，以原始模型单位写入。

<a id="import-normalize-and-decimate-an-existing-mesh"></a>
## 导入、规范化并减面现有网格

使用 `load(...)` 加载现有的 `.glb`、`.obj` 或 `.stl` 网格，检查其不变量，并串联标准建模或网格处理算子：

```text
part = load("scan.obj")
  | remesh(voxel_size=0.05)
  | decimate(ratio=0.5)
  | smooth(angle=35, weighted=true)
  | align_z0(0)
```

使用 CLI 求值并导出：

```bash
forma eval --strict --out clean.glb --render preview.png cleanup.forma
```

<a id="operator-checklist-for-dirty-or-high-poly-meshes"></a>
### 针对脏数据或高面数网格的算子清单

- **修复开放孔洞或多壳扫描数据**：运行 `remesh(voxel_size=0.08)`（纯 Rust 实现的 Surface Nets 体素重网格化），在进行后续布尔运算前生成水密实体。
- **切平底面或将模型一分为二**：运行 `bisect(normal=(0, 0, 1), offset=0.0, clear_inner=false)`，以带水密平面封口的方式干净切割。
- **为实时引擎减少三角面数量**：运行 `decimate(ratio=0.5)` 或 `decimate(faces=2000)`（基于 Link-Condition QEM 的减面方法，可保持 `WT=ok NM=0`）。
- **生成干净的 UV 与着色法线**：先运行 `unwrap(angle=45, margin=0.01)`，再运行 `smooth(angle=35, weighted=true)`。

<a id="normalize-assets-over-http-without-writing-a-script"></a>
## 无需编写脚本，通过 HTTP 规范化资产

若运行 `forma-server`，可使用 `POST /v1/process` 在单次请求中完成以下操作：Y 轴向上到 Z 轴向上的转换（`"yup": true`）、统一或按轴缩放（`"scale": 0.001` 或 `"scale": [sx, sy, sz]`）、将模型底部置于 `z = 0` 平面上（`"center_z0": true`），以及 QEM 减面（`"decimate"` 和/或 `"target_faces"`）。参见[如何部署 Forma](deploy-http-server.md)。

<a id="related-references"></a>
## 相关参考

- [参考：语言、单位与格式](../reference/language-and-formats.md)
- [参考：CLI（forma 与 forma-3d）](../reference/cli.md)
