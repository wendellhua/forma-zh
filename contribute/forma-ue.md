<a id="forma-ue-optional-unreal-engine-5456--openusd-addon-specification"></a>
# `forma-ue`：可选的 Unreal Engine 5.4–5.6 与 OpenUSD 插件规范

- **状态：** 已批准的技术规范 — 实现跟踪见 [#87](https://github.com/wrong-nebula/forma/issues/87)
- **目标 crate：** `crates/forma-ue`（按需启用的工作区成员，已从 `default-members` 中排除）
- **对核心的影响：** 对核心 `forma` / `forma.wasm` 为 `0 bytes`，对核心 `forma-mcp` 为 `0 tokens`，新增外部 crate 为 `0` 个
- **默认配置：** `classic`（通用的 UE 5.4–5.6 兼容配置：LOD 链 + 光照图 UV1 + 碰撞 + 切线），另有 `--profile nanite` 与 `--profile mobile`
- **跟踪：** [里程碑 #3](https://github.com/wrong-nebula/forma/milestone/3) · 提案 [#87](https://github.com/wrong-nebula/forma/issues/87) · 对接 [#65](https://github.com/wrong-nebula/forma/issues/65)（`COLOR_0`）、[#67](https://github.com/wrong-nebula/forma/issues/67)（`box_uv`）、[#68](https://github.com/wrong-nebula/forma/issues/68)（非布尔合并与层级）

> [!IMPORTANT]
> **零膨胀保证：** `crates/forma-ue` 位于 `workspace.members` 中，但已从 `default-members` 中排除（与 `crates/forma-print` 和 `crates/forma-server` 已验证的模式完全相同）。在未构建或未启用时，它不会给核心 `forma` / `forma-mcp` / `forma.wasm` 增加 **`0 bytes`**，也不会给 `forma-mcp` 的 `<800`-token 模式（schema）增加 **`0 tokens`**。

---

<a id="1-design-goals--constraints"></a>
## 1. 设计目标与约束

`forma-ue` 是一个可选的、纯 Rust 实现的 **Unreal Engine 5.4–5.6 静态网格体（Static Mesh）语义编译器与离线预检验证器**，直接基于 `forma-core` 与 `forma-lang` 构建。

| 约束 | 要求 |
|---|---|
| **工作区隔离** | 列在根 `Cargo.toml` 的 `workspace.members` 中，但**排除**在 `default-members` 之外。`cargo build --release`（默认）增加 `0 bytes`。 |
| **零核心改动（Tier 1）** | 第一层（Tier 1）中对 `forma-core`、`forma-lang`、`forma-cli`、`forma-mcp`、`forma-wasm` 或 `package.json` 零修改。 |
| **零新增外部 crate** | 仅使用工作区已有依赖：`forma-core`、`forma-lang`、`serde`、`serde_json`、`thiserror`。不使用 C++ USD SDK、FBX SDK，也不使用 C/C++ FFI。 |
| **确定性与无头运行** | 纯 Rust，可按位复现的 `.glb`、`.usda` 以及 JSON 清单/报告，毫秒级生成，无需启动 Unreal Editor。 |
| **按需启用的 MCP 预算** | `forma-ue --mcp` 暴露 3 个紧凑工具，总计 **`<= 350 o200k` tokens**（对核心 `forma-mcp` 为 `0` tokens）。 |
| **如实的验证边界** | 离线验证保证可移植容器、几何、UV、切线、碰撞凸包与策略的正确性；最终的 UE Interchange / `DataValidation` commandlet 检查仍作为可选的工作室 CI 阶段。 |

---

<a id="2-critical-format-contract-glb-interchange-vs-usda-openusd"></a>
## 2. 关键格式契约：`.glb`（Interchange）与 `.usda`（OpenUSD）

UE 5.4、5.5 和 5.6 中的 **Interchange glTF** 与 **OpenUSD** 具有**不同**的导入契约。`forma-ue` 绝不可混淆二者。

| 能力 | `.glb`（UE 5.4–5.6 Interchange glTF 2.0） | `.usda`（UE 5.4–5.6 USD Stage / Interchange USD） |
|---|---|---|
| **坐标系与单位** | **右手坐标系，`+Y` 朝上，`+Z` 朝前，单位为米**（Khronos 规范）。UE Interchange 会自动施加 `100×` 的米到厘米换算以及基变换 `(x,y,z)_m → 100*(z,-x,y)_cm`。**绝不可对 `.glb` 预先乘以 100×。** | **`upAxis = "Z"`，`metersPerUnit = 0.01`，坐标单位为厘米**（`Scene.unit → cm`）。显式设置 `subdivisionScheme = "none"` 与 `orientation = "rightHanded"`。 |
| **单网格多材质** | 单个 glTF `mesh` 包含多个 `primitives`（每个 `mat_id` 一个），每个都引用一个具名的 `pbrMetallicRoughness` 材质。 | 单个 `UsdGeomMesh`，带有 `UsdGeomSubset` 子节点（`elementType = "face"`，`familyName = "materialBind"`，面索引）以及 `UsdPreviewSurface`。 |
| **简单碰撞** | **命名约定：** 同级或子级网格节点 `UBX_<Mesh>_00`、`UCP_<Mesh>_00`、`USP_<Mesh>_00`、`UCX_<Mesh>_00`（需要 Interchange 的 `collision=true` + `import_collision_according_to_mesh_name=true`）。标准 UE glTF 不支持 `KHR_physics_rigid_bodies`。 | **OpenUSD 物理模式（UE 5.4+）：** `prepend apiSchemas = ["PhysicsCollisionAPI", "PhysicsMeshCollisionAPI"]`，`bool physics:collisionEnabled = 1`，`physics:approximation = "convexHull" \| "boundingCube" \| "none"`。独立的自定义凸包使用同级 `Mesh`，并设置 `purpose = "guide"` + `physics:approximation = "none"`。**不要在 USD 中依赖 `UCX_`/`UBX_` 命名。** |
| **已编写的静态网格体 LOD** | **标准 UE 5.4–5.6 glTF 翻译器并不可靠地支持**（`MSFT_lod` 以及 `LOD0`/`LOD1` 节点并未被确认为标准 glTF LOD）。对于 `.glb`，输出 Nanite LOD0，或拆分的 LOD 文件（`--split-lods`）加上用于流水线组装的套件清单。 | **支持（USD Stage 导入器）：** `variantSet "LOD"`，变体名精确为 `"LOD0"`、`"LOD1"`、`"LOD2"`……，并设置 `variants = { string LOD = "LOD0" }`（通过 `interpret_lods = true` 启用）。 |
| **插槽（Sockets）** | 名为 `SOCKET_<MeshName>_xx` 的空叶子节点（Interchange `import_sockets = true`）。注意：需在目标 UE 小版本上验证 `Bake Meshes` 与枢轴保留的关系。 | `def Xform "SOCKET_<MeshName>_xx"` 作为空间标记输出（文档说明需要导入后转换，或经过验证的 Interchange USD 构建，才能成为 `UStaticMeshSocket`）。 |
| **UV0 与光照图 UV1** | `TEXCOORD_0`（box/LSCM）+ `TEXCOORD_1`（光照图，互不重叠的 `[0,1]²`）。设置 Interchange 的 `src_lightmap_index=0`、`dst_lightmap_index=1`（若已预先编写，则禁用自动生成）。 | `texCoord2f[] primvars:st` + `texCoord2f[] primvars:st1`（`vertex` 或 `faceVarying`，接缝处使用 `:indices`）。 |
| **切线** | `TANGENT`（`VEC4<f32>`，归一化 XYZ，`W ∈ {-1, +1}`，`B = cross(N, T) * W`）。在 glTF 右手空间中通过 MikkTSpace 计算；**绝不可手动取反 `W`**。 | **省略自定义切线 primvar**（UE USD 静态网格体没有标准的切线导入契约）；编写准确的法线 + `primvars:st`，让 UE 自行计算 MikkTSpace 切线。 |
| **顶点颜色 / 遮罩** | `COLOR_0`（`VEC4`，归一化 `u8` 或 `f32`，**线性 `[0, 1]`**，绝不可为 sRGB 编码）。 | `color3f[] primvars:displayColor` + `float[] primvars:displayOpacity`（线性 Rec.709），以及可选的用途命名 `float[]` primvar（`primvars:ao`、`primvars:edgeWear`、`primvars:height`、`primvars:blend`）。 |

> [!WARNING]
> **运行时打包 GLB 碰撞注意事项：** 启用后，编辑器时的 Interchange GLB 碰撞可以工作，但在 UE 5.4–5.6 中，打包后的/运行时 GLB 导入已知存在碰撞限制。`forma-ue` 面向**编辑器 / CI 资产导入**（`InterchangeGenericMeshPipeline` / USD Stage）。

---

<a id="3-unit-conversion-coordinate-frames--pivots"></a>
## 3. 单位换算、坐标系与枢轴

<a id="31-unit-normalization-unitsrs"></a>
### 3.1 单位归一化（`units.rs`）
通过 `forma_core::units::Unit` 读取 `Scene.unit`（默认 `Meter`，与 `crates/forma-print/src/units.rs` 一致）：
- 为 `.glb` 导出将坐标换算为**米**（`scale_to_m`），为 `.usda`、碰撞容差、网格吸附检查及清单尺寸换算为**厘米**（`scale_to_cm = scale_to_m * 100.0`）。
- 在 `verify` / `export` 中，若物理尺寸可疑（默认 `Meter` 下 `< 1 cm` 或 `> 100 m`），则发出警告。

<a id="32-pivot-modes-pivotrs"></a>
### 3.2 枢轴模式（`pivot.rs`）
| 模式 | 锚点 | 预期资产类别 |
|---|---|---|
| `bottom-center` *（默认）* | `((min_x + max_x)/2, (min_y + max_y)/2, min_z)` | 放置在地面上并可原地旋转的独立道具、家具、机械。 |
| `corner` | `(min_x, min_y, min_z)` | 模块化建筑墙体、地板、天花板、装饰线条（在 90° 旋转过程中保持一个网格角点锁定在网格上）。 |
| `origin` | `(0, 0, 0)`（保留已编写的原点） | 对称零件、轮子、带有已编写铰链原点的门，以及带有显式世界偏移的装配体。 |

所有枢轴偏移都会烘焙进顶点位置（以及匹配的碰撞/插槽变换），因此导出的根变换具有单位平移、旋转和缩放（`(1, 1, 1)`）。

<a id="33-naming-grammar-namingrs"></a>
### 3.3 命名规则（`naming.rs`）
可配置的前缀策略，默认为 `SM_`（通过 `--prefix S_` 支持 Allar 的 `S_`）：
- 渲染网格：`<Prefix><SanitizedName>`（例如 `SM_Wall_A_01`）
- 材质：`M_<MatName>`（保留已带有 `M_` / `MI_` 前缀的名称）
- 碰撞凸包（`.glb`）：`UBX_<MeshName>_00`、`UCX_<MeshName>_00`、`UCX_<MeshName>_01`，……
- 插槽：`SOCKET_<MeshName>_<SocketName>`（例如 `SOCKET_SM_Door_01_Handle`）

---

<a id="4-pure-rust-geometry--attribute-specifications"></a>
## 4. 纯 Rust 几何与属性规范

<a id="41-non-boolean-multi-material-merge-mergers--bridges-68"></a>
### 4.1 非布尔多材质合并（`merge.rs`）— *对接 [#68](https://github.com/wrong-nebula/forma/issues/68)*
- 将多个 `Scene` 部件合并为一个渲染资产，**不使用 CSG 布尔运算**（保留每个部件的 `mat_id`、平滑法线，并在相接的建筑装饰条/框架/玻璃上做到零接缝破坏的水密外壳）。
- 同时支持**单一合并静态网格体**模式（默认）与**模块化套件拆分**模式（`--split-parts`，每个具名部件一个资产，加上共享的套件清单）。

<a id="42-world-scale-box--triplanar-uv0-uv_boxrs--bridges-67"></a>
### 4.2 世界尺度盒式 / 三平面 UV0（`uv_box.rs`）— *对接 [#67](https://github.com/wrong-nebula/forma/issues/67)*
- 设 `p = (x, y, z)` 为 UE Z 轴向上的位置（单位厘米），`p_0` 为枢轴/世界原点，`S` 为以厘米计的物理重复周期（默认 `S = 100.0 cm`，即 `1 UV = 1 m`，在 `1024 px` 纹理上为 `10.24 px/cm`；可通过 `--uv-scale` / `--uv-period-cm` 配置）。
- 归一化坐标 `q = (p - p_0) / S`，投影到主导的向外面法线平面 `(|n_x|, |n_y|, |n_z|)` 上：
  - `|n_x|` 占主导（朝向 X 的墙）：`u = sign_x * q_y`，`v = q_z`（`+X` 时 `sign_x = +1`，`-X` 时 `-1`）。
  - `|n_y|` 占主导（朝向 Y 的墙）：`u = sign_y * q_x`，`v = q_z`（`+Y` 时 `sign_y = -1`，`-Y` 时 `+1`）。
  - `|n_z|` 占主导（地板/天花板）：`u = q_x`，`v = q_y`。
- 确保砖纹/木纹在四面墙上都保持直立，且没有上下颠倒的翻转。
- 模式：`--uv0 box`、`--uv0 lscm`（复用 `forma_core::uv`），或 `--uv0 preserve`（若缺失则回退为 `box`）。

<a id="43-lightmap-uv1-uv_lightmaprs--texcoord_1--primvarsst1"></a>
### 4.3 光照图 UV1（`uv_lightmap.rs` → `TEXCOORD_1` / `primvars:st1`）
在 `classic`（默认）和 `mobile` 配置中必需；在 `nanite` 中可选：
- 每个三角形映射到严格位于 `[0, 1]²` 内的**唯一、互不重叠、不回绕**的坐标。
- 复用 `forma_core::uv` 的折痕分割分块（默认 `angle_deg = 66°`），进行统一的面积归一化（`A_uv / A_3 ≈ const`）与确定性打包。
- 目标光照图分辨率 `R ∈ {64, 128, 256, 512}`（默认 `128`），最小分块间距 **`P = 4` 个纹素**（对 DXT 4×4 块，`margin >= 4 / R`），以及可选的 Epic 可用网格吸附 `g'_R = 1 / (R - 2)`（`1/62`、`1/126`、`1/254`、`1/510`）。

<a id="44-mikktspace-tangents-tangentrs--glb-tangent"></a>
### 4.4 MikkTSpace 切线（`tangent.rs` → `.glb` `TANGENT`）
纯 Rust 实现，遵循 Morten S. Mikkelsen 的参考规范（`mikktspace.c`）：
- 对于三角形 `(p_0, p_1, p_2)`，其 UV0 为 `(s_i, t_i)`：
  `e_1 = p_1 - p_0`，`e_2 = p_2 - p_0`，`D = (t_2 - t_0)(s_1 - s_0) - (s_2 - s_0)(t_1 - t_0)`。
  当 `|D| > 1e-12` 时：`S = [(t_2 - t_0) e_1 - (t_1 - t_0) e_2] / D`，`S_⊥ = S - N(N · S)`，`T = normalize(S_⊥)`，`W = sign(D) ∈ {-1, +1}`。
- 在**未索引的面角点**上评估，按角度加权（`θ = acos(clamp(u · v, -1, 1))`），**仅**对位置、法线、UV0 以及 UV 方向符号 `sign(D)` 完全相同的角点进行分组。
- 在 UV/法线/手性接缝处干净地分裂顶点，然后再焊接完全匹配的顶点元组；退化的 UV 三角形继承有效的邻居，或使用确定性的正交归一回退值。
- 在 `.glb` 右手空间中以 `VEC4<f32>` 输出；在 `.usda` 中省略。

<a id="45-simple-collision-collisionrs--ubx_--ucx_--usd-physics"></a>
### 4.5 简单碰撞（`collision.rs` → `UBX_` / `UCX_` / USD 物理）
- **保守的 Chaos 契约：** 默认 **`<= 32` 个凸包，每个凸包 `<= 16` 个顶点**（与 Epic 的 Auto Convex Collision 基线一致；可配置）。
- **第一层模式（Tier 1）：**
  1. `auto`（默认）：当组件体积与 AABB 的差异 `<= 2%` 时输出 `UBX_` AABB；否则使用纯 Rust 的 `f64` 三维 QuickHull 输出 `UCX_`（尺度感知的 epsilon `ε_f = 1e-9 + 1e-6 * L`，经验证的向外绕序，顶点预算简化至 `<= max_hull_verts`）。
  2. `box`：始终输出 `UBX_` 包围盒。
  3. `hull`：为每个连通分量始终输出 `UCX_`。
  4. `none`：不输出碰撞。
- **第二层凹体凸分解（`decomp`）：**
  - 纯 Rust 的 V-HACD 风格递归体素平面切分（零 C++ 依赖），用于凹形资产（管道、拱门、门洞、支架），使用体积凹度 `C_vol(S) = [3 * (Vol(CH(S)) - Vol(S)) / (4 * π)]^(1/3)`。

<a id="46-auto-lod-chain-lodrs--profiles"></a>
### 4.6 自动 LOD 链（`lod.rs`）与配置
复用 `forma_core::ops::decimate_mesh()`（Link-Condition QEM，保留 `mat_id`）：

| 配置 | 是否默认？ | LOD 比例 | 光照图 UV1 | 碰撞 | 额外检查 |
|---|---|---|---|---|---|
| `classic` | **是（默认）** | `[1.0, 0.50, 0.25, 0.12]`（跳过 `< 64` 个三角形） | 必需（`R = 128`，`P = 4`） | `auto`（`UBX_`/`UCX_`） | 完整 UV1 重叠检查 + `[0,1]²` 门禁 |
| `nanite` | 否（`--profile nanite`） | `[1.0]`（仅 LOD0） | 可选（`--lightmap-uv1`） | `auto`（`UBX_`/`UCX_`） | 拒绝半透明（`opacity < 1.0`）材质 |
| `mobile` | 否（`--profile mobile`） | `[1.0, 0.40, 0.15]` | 必需（`R = 64`，`P = 4`） | `auto`（`<= 8` 个凸包） | 更严格的材质槽位（`<= 2`）与三角形警告 |

- `.usda` 写入原生 `variantSet "LOD"`（`"LOD0"`、`"LOD1"`，……）。
- `.glb` 写入 LOD0（可选 `--split-lods` 会写入 `<name>_LOD0.glb`、`<name>_LOD1.glb`，……，并在套件清单中建立索引）。

<a id="47-procedural-linear-color_0-vertex-masks-color_maskrs-tier-2--bridges-65"></a>
### 4.7 程序化线性 `COLOR_0` 顶点遮罩（`color_mask.rs`，第二层）— *对接 [#65](https://github.com/wrong-nebula/forma/issues/65)*
- 线性 `[0, 1]` RGBA 打包：`R` = AO/凹腔，`G` = 边缘磨损/曲率，`B` = Z 高度渐变，`A` = 逐部件混合/变化。
- 在 `.glb` 的 `COLOR_0` 中编码为线性归一化 `VEC4<u8>`；在 `.usda` 中编码为线性的 `color3f[] primvars:displayColor`，以及用途命名的 `primvars:ao`、`primvars:edgeWear`、`primvars:height`、`primvars:blend`。

---

<a id="5-pure-rust-usda-minimal-verified-output-schema"></a>
## 5. 纯 Rust 的 `.usda` 最小已验证输出模式

```usda
#usda 1.0
(
    defaultPrim = "SM_Wall_A_01"
    upAxis = "Z"
    metersPerUnit = 0.01
    doc = "Exported by forma-ue"
)

def Xform "SM_Wall_A_01" (
    kind = "component"
    variants = {
        string LOD = "LOD0"
    }
    prepend variantSets = "LOD"
)
{
    def Scope "Materials"
    {
        def Material "M_Brick"
        {
            token outputs:surface.connect = </SM_Wall_A_01/Materials/M_Brick/PreviewSurface.outputs:surface>
            def Shader "PreviewSurface"
            {
                uniform token info:id = "UsdPreviewSurface"
                color3f inputs:diffuseColor = (0.45, 0.16, 0.12)
                float inputs:metallic = 0.0
                float inputs:roughness = 0.78
                float inputs:opacity = 1.0
                color3f inputs:emissiveColor = (0, 0, 0)
                token outputs:surface
            }
        }
    }

    variantSet "LOD" = {
        "LOD0" {
            def Mesh "Render"
            {
                uniform token subdivisionScheme = "none"
                uniform token orientation = "rightHanded"
                uniform token family:materialBind:familyType = "partition"
                float3[] extent = [(-200, -10, 0), (200, 10, 300)]
                point3f[] points = [ ... ]
                int[] faceVertexCounts = [3, 3, ...]
                int[] faceVertexIndices = [ ... ]
                normal3f[] normals = [ ... ] (interpolation = "faceVarying")
                texCoord2f[] primvars:st = [ ... ] (interpolation = "faceVarying")
                texCoord2f[] primvars:st1 = [ ... ] (interpolation = "faceVarying")

                def GeomSubset "M_Brick_Faces"
                {
                    uniform token elementType = "face"
                    uniform token familyName = "materialBind"
                    int[] indices = [0, 1, ...]
                    rel material:binding = </SM_Wall_A_01/Materials/M_Brick>
                }
            }
        }
        "LOD1" {
            def Mesh "Render" { ... }
        }
    }

    def Mesh "Collision_00" (
        prepend apiSchemas = ["PhysicsCollisionAPI", "PhysicsMeshCollisionAPI"]
    )
    {
        uniform token purpose = "guide"
        uniform token subdivisionScheme = "none"
        uniform token physics:approximation = "none"
        bool physics:collisionEnabled = 1
        float3[] extent = [(-200, -10, 0), (200, 10, 300)]
        point3f[] points = [ ... ]
        int[] faceVertexCounts = [3, 3, ...]
        int[] faceVertexIndices = [ ... ]
    }

    def Xform "SOCKET_SM_Wall_A_01_SnapR"
    {
        double3 xformOp:translate = (200, 0, 0)
        uniform token[] xformOpOrder = ["xformOp:translate"]
    }
}
```

---

<a id="6-offline-preflight-verifier-verifyrs--kit-manifest"></a>
## 6. 离线预检验证器（`verify.rs`）与套件清单

`forma-ue verify <asset.glb|asset.usda> [--profile classic|nanite|mobile] [--strict] [--json]` 运行确定性的离线 QA 检查，通过时返回退出码 `0`，出现硬错误时返回非零值：

| 类别 | 检查项 | 门禁 |
|---|---|---|
| **容器 / 语法** | 有效的 GLB 头/块对齐/JSON/访问器边界，或有效的 `.usda` 头（`#usda 1.0`、`upAxis`、`metersPerUnit`、括号平衡、索引在界内、`subdivisionScheme = "none"`）。 | **错误** |
| **几何** | 坐标有限，零退化/零面积三角形，一致的向外绕序，流形性报告（`NM`、`B`）。 | **错误** |
| **尺度与变换** | 根尺度为单位 `(1,1,1)`（无负值/零值/未应用的缩放）；对可疑物理尺寸（`< 1 cm` 或 `> 100 m`）发出警告。 | **错误** / 警告 |
| **UV0 与切线** | 存在 `TEXCOORD_0` / `primvars:st`，无 NaN/退化 UV 三角形；`.glb` 的 `TANGENT` 为单位长度 XYZ（`|len - 1| < 1e-3`）且 `W ∈ {-1, +1}`。 | **错误** |
| **光照图 UV1** | `classic`/`mobile` 必需：存在 `TEXCOORD_1` / `primvars:st1`，所有 UV 位于 `[0, 1]²` 内，无重叠三角形。 | **错误** |
| **碰撞** | 除非指定 `--no-collision` 否则必须存在；`.glb` 的 `UBX_`/`UCX_` 前缀与目标网格名匹配；`.usda` 具有 `PhysicsCollisionAPI` + `PhysicsMeshCollisionAPI`；凸包闭合、向外绕序、凸形，并在 `(max_hulls, max_hull_verts)` 范围内。 | **错误** |
| **Nanite 策略** | 在 `nanite` 下：标记半透明材质（`opacity < 1.0`）。 | **错误** |
| **工作室预算** | 材质槽数（超过 `4` 时警告，可通过 `--max-materials` 配置）、三角形预算、模块化网格吸附检查（`--grid-cm 10\|50\|100`）、命名前缀检查。 | **警告**（`--strict` 时为错误） |

可选的 `--manifest <path.json>` 输出带版本号的 `forma-ue.kit.v1` JSON 旁路文件，列出 `profile`、`units: "cm"`、`grid_cm`、`recommended_interchange` 标志、每个资产的尺寸/枢轴/LOD/材质槽/碰撞/插槽，以及供 UE Interchange Python 自动化使用的 `sha256` 哈希值。

---

<a id="7-cli--opt-in-mcp-surface-mainrs-mcprs"></a>
## 7. CLI 与按需启用的 MCP 接口（`main.rs`、`mcp.rs`）

```bash
# Default profile (classic): LODs, lightmap UV1, MikkTSpace tangents, auto collision
forma-ue export model.forma --pivot bottom-center --uv0 box --uv-period-cm 100 \
  --collision auto --out SM_Crate_01.glb --usd SM_Crate_01.usda --manifest kit.json

# Modular kit split (Nanite profile, corner pivots snapped to 100 cm grid)
forma-ue export kit.forma --split-parts --profile nanite --pivot corner --grid-cm 100 \
  --out-dir ./ue_export --manifest ./ue_export/kit.json

# Offline preflight QA
forma-ue verify SM_Crate_01.glb --profile classic --json
forma-ue verify SM_Crate_01.usda --profile classic --strict --json

# Opt-in stdio MCP server (<= 350 o200k tokens; 0 tokens on core forma-mcp)
forma-ue --mcp
```

**按需启用的 MCP 工具（`forma-ue --mcp`）：**
1. `ue_export` — 将 `.forma` 源码/文件编译为 `.glb` 和/或 `.usda`，并可选输出套件清单。
2. `ue_verify` — 离线 UE5 预检 QA，返回紧凑的通过/失败诊断及指标。
3. `ue_profiles` — 列出配置预设（`classic`、`nanite`、`mobile`）、默认值以及推荐的 UE Interchange 流水线标志。

---

<a id="8-phased-implementation-plan"></a>
## 8. 分阶段实施计划

1. **PR 1 — Tier 1 MVP（`crates/forma-ue`，独立 CLI + 库，核心零改动）：**
   - 仅在 `workspace.members` 中搭建 crate 骨架（排除在 `default-members` 之外，零新增外部 crate）。
   - `units.rs`、`pivot.rs`、`naming.rs`、`merge.rs`、`uv_box.rs`、`uv_lightmap.rs`、`tangent.rs`、`collision.rs`（`UBX_` AABB + `f64` 三维 QuickHull `UCX_`）、`lod.rs`、`export_glb.rs`、`export_usda.rs`、`verify.rs`、`manifest.rs`，以及单元/集成测试。
2. **PR 2 — 第二层高级功能与按需启用的 MCP：**
   - 凹形 V-HACD 体素凸分解（`--collision decomp`）。
   - 程序化线性 `COLOR_0` / USD primvar 顶点遮罩（`color_mask.rs`）。
   - 模块化套件拆分模式（`--split-parts`）、`SOCKET_` 辅助函数，以及网格吸附检查。
   - 按需启用的 `forma-ue --mcp` 服务器，附带自动化的 `<= 350 o200k` token 预算测试。
3. **PR 3（可选后续）— CLI 分发与验证测试套件：**
   - 在 `forma-ue` 得到验证后，于 `crates/forma-cli` 中（或通过 `--features ue`）可选地增加 `forma ue ...` 子命令分发。
   - 可选的 CI 夹具验证，使用 Khronos `glTF-Validator` / OpenUSD `usdchecker`，以及 UE5 Interchange Python 导入示例脚本。

---

<a id="9-verification-references"></a>
## 9. 验证参考资料
- Khronos glTF 2.0 规范：https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html
- Epic UE 5.4–5.6 `InterchangeGenericMeshPipeline` 与 `InterchangeGenericCommonMeshesProperties`：https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeGenericMeshPipeline?application_version=5.6
- Epic 关于导入 glTF 与 Nanite 虚拟化几何的文档：https://dev.epicgames.com/documentation/unreal-engine/importing-gltf-files-into-unreal-engine · https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine
- Epic 关于 UE 中的 USD 与 `UsdStageImportOptions`：https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/UsdStageImportOptions?application_version=5.6
- OpenUSD 模式（`UsdGeomMesh`、`Primvars`、`UsdGeomSubset`、`UsdPreviewSurface`、`PhysicsMeshCollisionAPI`）：https://openusd.org/release/api/class_usd_geom_mesh.html · https://openusd.org/release/api/class_usd_physics_mesh_collision_a_p_i.html
- MikkTSpace 参考规范：https://github.com/mmikk/MikkTSpace/blob/master/mikktspace.c
- Epic 光照图 UV 与 Chaos Auto Convex Collision：https://dev.epicgames.com/documentation/unreal-engine/generating-lightmap-uvs-in-unreal-engine · https://dev.epicgames.com/documentation/en-us/unreal-engine/add-a-collision-hull-to-a-static-mesh-using-the-auto-convex-collision-tool-in-unreal-engine
- Allar UE5 风格指南与 Epic 模块化工作流：https://github.com/Allar/ue5-style-guide · https://docs.unrealengine.com/udk/Two/WorkflowAndModularity.html
