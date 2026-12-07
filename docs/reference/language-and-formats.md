<a id="language-units-and-formats-reference"></a>
# 语言、单位与格式参考

本文是 Forma 两种建模方言、语义选择器、渐进式主题扩展、单位制以及导入/导出格式的权威规范（`v0.4.5`）。如需查看当前实际的已编译提示词（prompt）文本，请运行 `forma spec` 或 `npx forma-3d spec`。

<a id="coordinate-system-and-evaluation-rules"></a>
## 坐标系与求值规则

- **坐标轴**：内部采用右手系、Z 轴向上。`glTF`（`.glb`）导出时会自动转换为 Y 轴向上（`[x, z, -y]`）。
- **默认单位**：`1.0` 等于一米（`Unit::Meter`），除非通过 `units("...")`、`--unit`、JS 的 `{ unit }` 或 HTTP 的 `unit` 覆盖。
- **导出目标**：除非请求了特定的 `part`，或多部件 `scene` 导出/渲染（对 `.glb`、`.blend`、`.obj`、`.3mf`、`.stl`、`.step`、`.png` 或 `.svg` 使用 `scene: true` / `--scene`），否则默认导出最后一次被赋值或修改的零件。
- **变量与作用域**：标量变量会在有状态的 `eval` 调用（如 MCP 会话）之间保留，并可通过 `tx` 回滚。以 `_` 为前缀的网格变量（例如 `_tmp = ...`）仅在脚本内部有效，不会污染 `scene.parts` 或 `scene: true` 导出。使用 `del("name")` 可从 `scene.parts` 中删除指定的具名零件。
- **事务回滚**：每次 `eval_script` 调用在执行前都会压入一个撤销快照；若任一语句失败或违反严格不变量，则会恢复几何体、标量变量以及 `Scene.unit`。

<a id="dialects"></a>
## 方言

| 方言 | CLI `--dialect` 取值 | 结构 | 形式化语法 |
| --- | --- | --- | --- |
| `Forma-Pipe`（默认） | `pipe`, `forma-pipe`, `a`, `default` | 表达式流水线：`name = prim \| op \| op`，支持多行 `\|`、宏（`def name(p1, p2=default) = expr`）、列表推导式（`[expr for i in range(n)]`，支持 1/2/3 参数的 `range`）、算术运算（`+ - * / sqrt sin cos tan asin acos atan atan2 abs deg rad pi`）、关键字参数，以及坐标列表 `at=[(x,y,z), ...]`。 | `grammar/forma_pipe.gbnf`（`spec --gbnf`） |
| `Forma-DSL`（compact） | `compact`, `dsl`, `forma-dsl`, `b` | 面向行的命令式语句（`new`、`add`、`sub`、`int`、`bev`、`shl`、`ext`、`ins`、`subdiv`、`mov`、`rot`、`scl`、`z0`、`mir`、`del`、`ckpt`、`rb`、`undo`、`units`）。 | 内置 EBNF（`spec --dialect compact`） |

<a id="core-forma-pipe-primitives"></a>
## `Forma-Pipe` 核心基本体（primitives）

| 基本体 | 签名 | 说明 |
| --- | --- | --- |
| `box` | `box(sx, sy, sz, at=, z0=)` | 默认以原点为中心，除非给出 `at` 或 `z0`。 |
| `cyl` | `cyl(r, h, segs=32, axis=z, at=, z0=)` | `segs=6` 时顶点位于 `k * 60` 度处。 |
| `cone` | `cone(r0, r1, h)` | 渐缩锥台；当 `r1=0` 时为圆锥。 |
| `sphere` | `sphere(r)` | 封闭的水密 UV/多面体球体。 |
| `torus` | `torus(R, r)` | 大半径 `R`，小管半径 `r`。 |
| `revolve` | `revolve([(r, z), ...], segs=32)` | 绕 Z 轴旋转的车削轮廓；自动闭合至 `r = 0`。 |
| `arc_tube` | `arc_tube(center=(x, y, z), rx=, rz=, start=-90, end=90, r=0.08)` | 沿 XZ 平面椭圆弧（角度制）扫掠生成的管体。 |
| `tube` | `tube([(x, y, z), ...], r=0.08)` | 沿三维折线或 `bezier()`/`nurbs()` 路径生成的圆管。 |
| `extrude2d` | `extrude2d([(x, y), ...], z0, z1, holes=)` | 带可选内孔环的水密二维多边形拉伸。 |
| `pipe` | `pipe(ro, ri, h)` | 空心圆柱（外半径 `ro`，内半径 `ri`）。 |
| `gear` | `gear(teeth, module=1.0, h=1.0, pressure_angle=20, bore=0)` | 渐开线直齿轮（第 0 齿位于 `+X` 方向；啮合齿轮对的中心距为 `m*(z1+z2)/2`，当 `z2` 为偶数时齿轮 2 旋转 `180/z2` 度，为奇数时旋转 `0` 度）。 |
| `loft` | `loft([(z, [(x, y), ...]), ...])` | 在高度 `z` 处的平面截面之间放样生成的实体。 |
| `thread` | `thread(r0, r1, pitch, turns)` | 螺旋螺纹实体（`r0`/`r_minor` 为小径，`r1`/`r_major` 为大径）。 |
| `sweep` | `sweep(profile2d, path3d, scale_end=1.0, twist=0.0, closed=false)` | 平行传输式三维导轨扫掠，可选渐缩与扭转。 |
| `text3d` | `text3d("TEXT", height=0.5, depth=0.1)` | 水密的三维拉伸矢量文字（支持 `size=` 别名）。 |

<a id="core-forma-pipe-operators-and-queries"></a>
## `Forma-Pipe` 核心算子与查询

| 类别 | 算子 |
| --- | --- |
| 布尔运算 | `add(b, at=)`, `cut(b, at=)`, `intersect(b)`（`at` 接受 `(x,y,z)` 或 `[(x,y,z), ...]`） |
| 阵列与对称 | `mirror(x\|y\|z)`, `array(n, step)` / `pattern_linear(n, step)`, `radial(n, r=, axis=z)` / `pattern_radial(n, r=, axis=z)` |
| 拓扑修改器 | `shell(t, open_top=true)`, `subsurf(levels=1, crease=false)`, `bevel(edges, w, segs=1)`, `extrude(faces, d)`, `inset(faces, amt, depth=0)` |
| 变换与放置 | `move(x, y, z)`, `rot(rx, ry, rz)`, `scale(sx, sy, sz)`, `align(x\|y\|z, min\|center\|max, val)`, `on(base, gap=0)`, `align_z0(z)` |
| 材质 | `mat(name, color=(r, g, b[, a]), metallic=0.0, roughness=0.5, alpha=1.0, emissive=(r, g, b), emissive_strength=1.0, transmission=0.0, ior=1.5, double_sided=false, faces=)`, `color(r, g, b[, a], alpha=)`（显示用 sRGB 颜色在导出 `.glb` 时转换为线性 RGB） |
| 查询、状态与单位 | `clearance(a, b)`, `section(part, z)`, `units("m\|cm\|mm\|um\|in\|ft")`, `checkpoint(tag)`, `rollback(tag)`, `undo()`, `del(name)` |

<a id="semantic-selectors"></a>
## 语义选择器

| 选择器类型 | 内置选择器 |
| --- | --- |
| 边选择器（`bevel`） | `vertical`, `horizontal`, `top_rim`, `bottom_rim`, `outer_rim`, `sharp`, `sharp:<deg>`, `boundary`, `all` |
| 面选择器（`extrude`、`inset`、`mat`） | `top`, `bottom`, `front`, `back`, `left`, `right`, `sides`, `all` |

<a id="progressive-spec_topic-domains"></a>
## 渐进式 `spec_topic` 领域

可通过以下方式查询：`forma spec --topic <name>`、`npx forma-3d spec --topic <name>`、`GET /spec?topic=<name>`、`getSpecTopic(name)`，或 MCP 的 `inspect({ topic })`。

| 主题 | 别名 | 暴露的算子 / 行为 |
| --- | --- | --- |
| `deform` | `deform` | `solidify(t, offset=-1.0, open_top=false)`, `deform("bend"\|"twist"\|"taper", axis=, angle=, factor=, subdivs=)`, `deform("curve", path=, axis=)`, `deform("lattice", corners=[8 Vec3 points in (x,y,z) bit order])` |
| `curves` | `curves` | `bezier([(x,y,z), ...], segs=24)`, `nurbs([(x,y,z), ...], degree=3, segs=32, weights=)`, `extrude2d(outer, z0, z1, holes=...)`, `sweep(profile2d, path3d, scale_end=1.0, twist=0.0, closed=false)` |
| `uv` | `uv`, `normals` | `smooth(angle=35, weighted=true)`, `flat()`, `unwrap(angle=45, margin=0.01)`, `decimate(ratio=0.5, faces=)` |
| `remesh` | `remesh` | `remesh(voxel_size=0.0)`（`0` 表示自动，即 `diag/28`），`bisect(normal=(0,0,1), offset=0.0, clear_inner=false)`, `load("path.glb\|obj\|stl", yup=)` |
| `scene` | `scene` | 多对象场景图导出与渲染（CLI 中使用 `--scene`，MCP `export` 中使用 `scene: true`，适用于 `.glb`、`.blend`、`.obj`、`.3mf`、`.stl`、`.step`、`.png` 和 `.svg`；JS/TS 中使用 `exportSceneBytes(format)`）；`_` 前缀的局部变量和 `del("name")`。 |

<a id="invariant-metrics-meshinvariants"></a>
## 不变量指标（`MeshInvariants`）

| 字段 | 观测键 | 严格模式要求 |
| --- | --- | --- |
| `watertight` | `WT=ok` / `WT=OPEN` | 必须为 `true`（`boundary_edges == 0`，且每条无向边都由 2 个半边共享）。 |
| `non_manifold_edges` | `NM=0` | 必须为 `0`。 |
| `boundary_edges` | `B=0` | 必须为 `0`。 |
| `consistent_winding` | 包含在 `ok` 中 | 共享边两侧的半边方向相反。 |
| `nan_verts` | 包含在 `ok` 中 | 必须为 `0`（所有顶点坐标均为有限值）。 |
| `degenerate_faces` | 包含在 `ok` 中 | 面积小于 `1e-12`，或顶点数少于 3。 |
| `volume`, `surface_area` | `vol=...` | 体积为正；紧致度 `volume / surface_area^1.5 >= 1e-9`（`MIN_COMPACTNESS`）。 |
| `verts`, `faces`, `genus` | `V=`, `F=`, `g=` | 与 `bbox`、`size`、`tags` 一起为每个具名零件报告。 |

<a id="unit-conversion-table-cratesforma-coresrcunitsrs"></a>
## 单位换算表（`crates/forma-core/src/units.rs`）

| 符号 | 可接受的别名（不区分大小写） | 每单位对应的米数 | 3MF `model/@unit` |
| --- | --- | --- | --- |
| `um` | `micron`, `microns`, `micrometer`, `micrometers`, `micrometre`, `micrometres` | `1e-6` | `micron` |
| `mm` | `millimeter`, `millimeters`, `millimetre`, `millimetres` | `1e-3` | `millimeter` |
| `cm` | `centimeter`, `centimeters`, `centimetre`, `centimetres` | `1e-2` | `centimeter` |
| `m`（默认） | `meter`, `meters`, `metre`, `metres` | `1.0` | `meter` |
| `in` | `inch`, `inches` | `0.0254` | `inch` |
| `ft` | `foot`, `feet` | `0.3048` | `foot` |

<a id="export-and-import-formats"></a>
## 导出与导入格式

| 格式 | 扩展名 | 方向 | 单位处理 | 坐标轴 / 说明 |
| --- | --- | --- | --- | --- |
| 二进制 glTF 2.0 | `.glb` | 导入 + 导出 | 按米缩放（`meters_per_unit()`） | Y 轴向上转换，sRGB→线性 PBR 材质（`alphaMode: "BLEND"`、`doubleSided`、`emissiveFactor`、`KHR_materials_transmission`、`KHR_materials_ior`、`KHR_materials_emissive_strength`），可选的 `TEXCOORD_0` UV（通过 `unwrap()` 生成）；支持多节点的 `--scene` / `scene: true`。 |
| STEP AP214 | `.step`, `.stp` | 导出 | 在文件头中声明模型单位 | 解析式 B-Rep 实体（`PLANE`、`CYLINDRICAL_SURFACE`、`CONICAL_SURFACE`、`SPHERICAL_SURFACE`、`TOROIDAL_SURFACE`，边使用精确的 `LINE`/`CIRCLE`/`ELLIPSE` 以及 C¹ 连续的 `B_SPLINE_CURVE`；对于未标记或变形的网格，回退为水密的平面面片），用于下游 CAD 互操作；支持多实体的 `--scene` / `scene: true`。 |
| 3D 制造格式 | `.3mf` | 导出 | 声明 `model/@unit` | 适用于现代 3D 打印切片软件；支持多对象的 `--scene` / `scene: true`。 |
| 二进制 STL | `.stl` | 导入 + 导出 | 原始模型单位（该格式无单位字段） | 三角化网格；支持合并的 `--scene` / `scene: true`。 |
| Wavefront OBJ | `.obj` | 导入 + 导出 | 原始模型单位（该格式无单位字段） | 多边形/三角形；支持多对象的 `o <name>` 与 `--scene` / `scene: true`。 |
| PNG 预览 | `.png` | 导出 | 与尺度无关的取景视图 | 纯 Rust 软件光栅化器（默认四视图 `quad`；原生 CLI 支持单视图）；支持 `--scene` / `scene: true`，可连同材质一起渲染所有具名零件。 |
| SVG 蓝图 | `.svg` | 导出 | 以模型单位标注尺寸 | 三视图正交工程图；多零件场景支持 `--scene` / `scene: true`。 |
| Blender 文件 | `.blend` | 导出（CLI 与 MCP） | 通过 glTF 桥接按米缩放 | 调用本地 Blender（`BLENDER_BIN` 或 `PATH` 中的 `blender`）；支持 `--scene` / `scene: true`。 |
