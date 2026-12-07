<a id="export-transparent-materials-to-glb"></a>
# 将透明材质导出为 GLB

使用两个白色球体和两个不透明的标记条，对比 alpha 混合与光线透射。两个球体具有相同的几何形状和粗糙度。标记条位于它们在 Forma 正视图中的后方，因此标记条的颜色以及它们之间的间隙，可以显示背景对图像的贡献位置。

在仓库根目录下，使用 Node.js 运行内置的 WASM CLI。

```sh
node bin/forma.mjs eval --strict --scene --out transparency.glb \
  --render transparency-front.png --view front --size 720 <<'FORMA'
alpha_only = sphere(1, at=(-1.35, 0, 0))
  | mat("alpha_only", color=(1, 1, 1), alpha=0.25, transmission=0, roughness=0.2)

transmission_only = sphere(1, at=(1.35, 0, 0))
  | mat("transmission_only", color=(1, 1, 1), alpha=1, transmission=0.6, roughness=0.2)

upper_marker = box(5.2, 0.25, 0.95, at=(0, 1.5, 0.5))
  | mat("upper_marker", color=(0.05, 0.7, 0.55))

lower_marker = box(5.2, 0.25, 0.95, at=(0, 1.5, -0.5))
  | mat("lower_marker", color=(0.95, 0.32, 0.08))
FORMA
```

<a id="check-the-exported-materials"></a>
## 检查导出的材质

使用 Python 3 读取 GLB 的 JSON 块。

```sh
python3 - <<'PY'
import json
import struct
from pathlib import Path

data = Path("transparency.glb").read_bytes()
size, kind = struct.unpack_from("<I4s", data, 12)
assert kind == b"JSON"
gltf = json.loads(data[20:20 + size])
for material in gltf["materials"]:
    if material["name"] in {"alpha_only", "transmission_only"}:
        print(json.dumps(material, indent=2))
print("extensionsUsed", gltf.get("extensionsUsed", []))
PY
```

| 球体 | 基础颜色 alpha | 文件中的 `alphaMode` | `KHR_materials_transmission` |
| --- | ---: | --- | --- |
| 左侧，`alpha_only` | 0.25 | `BLEND` | 材质中不存在该扩展 |
| 右侧，`transmission_only` | 1 | 省略该字段，因此 glTF 使用 `OPAQUE` | `transmissionFactor` 约为 0.6 |

GLB 在 `extensionsUsed` 中列出了 `KHR_materials_transmission`。对于右侧球体，`OPAQUE` 描述的是 alpha 覆盖方式。若查看器实现了透射扩展，仍可显示光线穿过表面的效果。

<a id="compare-the-previews"></a>
## 对比预览效果

打开 `transparency-front.png` 查看 Forma 的软件预览。标记条的颜色以及水平间隙在两个球体中都清晰可见。Forma 使用 alpha 混合近似来预览仅含透射的材质。

使用支持 WebGL 2 的浏览器，在 [Khronos glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/) 中打开同一个 `transparency.glb`。让标记条正对观察者，青绿色条位于橙色条上方，球体位于前方。

在测试所用的 [Khronos 查看器版本](https://github.com/KhronosGroup/glTF-Sample-Viewer-Release/commit/76cf7976126b9a42a88d6e9c77cec22f2a288a03)中，使用默认环境和正对镜头的相机时，两个球体中都能看到标记条的颜色。分隔线在 alpha 球体中保持较清晰，在透射球体中显得较柔和。Forma 的正视预览则使分隔线在两个球体中都保持清晰。

这些材质描述的是网格表面。alpha 混合描述的是表面覆盖率，而 `KHR_materials_transmission` 描述的是光线穿过薄表面的情况。体积型蒸汽需要能够模拟体积内散射的渲染器。[Khronos 透射扩展](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_transmission/README.md)
