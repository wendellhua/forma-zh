<a id="rigid-assembly-recipe"></a>
# 刚体装配配方

本配方是 [跨引擎目标规划器](../goal-planner/README.md) 的一部分。对于独立的原生操作、任意命名产品以及其他引擎组合，请使用该规划器。

使用 Python 3.10 或更高版本运行本地 MCP 服务器。在同级检出目录中构建四个原生 release MCP 服务器，或将其二进制文件放入 PATH。BoneDry 通过命令 `bonedry mcp` 提供 MCP 服务。设置 `STACK_REPOS` 可覆盖用于定位检出目录的父目录。

```sh
python3 examples/rigid-stack/stack.py --output /tmp/rigid-scenes
```

使用该 Python 命令和脚本的绝对路径配置 stdio MCP 客户端。每个连接都会创建自己的输出目录并独占一个场景。连接关闭后，产物会保留在磁盘上。

<a id="build-and-revise-with-achieve"></a>
### 使用 `achieve` 构建与修订

默认网关仅公布一个 MCP 工具 `achieve`。对于随附的铰链示例，请将 [hinge.forma](hinge.forma) 的内容作为 `geometry`、[hinge.bd](hinge.bd) 的内容作为 `motion` 发送，并设置 `goals=["preview"]`、`frames=[0,24]` 和 `azimuth=32`。规划器会按顺序构建依赖项：Forma 提供零件，Hullyeah 烘焙贴图和各零件的碰撞外壳，BoneDry 生成运动，Jolteon 渲染所请求的帧。

响应包含会话目录、输出路径、修订版本、已执行的操作以及任何条件修复信息。对于动画资产，`verified` 会报告从 Hullyeah 保留的嵌入贴图、按连杆（link）统计的附加外壳数量，以及与 BoneDry 匹配的每个连杆的平移和旋转采样数。每个返回的预览都已通过 Jolteon 的严格渲染检查，并已校验其 PNG 文件头。对于 `cad` 这类部分目标，当你请求动画资产时即可获得动画证据。

若只想修改相机，请发送上一个修订版本和新的方位角。

```json
{"goals":["preview"],"revision":1,"azimuth":-40}
```

这将复用相同的动画 GLB 和帧选择。从默认条件开始。如果可选的 `preferred_condition` 管道失败，或生成的动画资产缺少贴图或外壳，规划器会使用默认配方重试并报告修复信息。失败的请求会保留最后一次成功的修订版本可用。

<a id="rootcause-environments"></a>
### RootCause 环境

对于混合场景，还需构建同级的 `rootcause` release 二进制文件，或将其放入 PATH。提供为名为 `world` 的资产赋值的 `world_source`，请求 `scene_preview`，并使用 `world_offset` 按 Jolteon 的 Z 轴向上（米）单位进行放置。`world` 目标也可以单独生成环境。

<a id="rigid-clip-and-asset-requirements"></a>
### 刚体片段与资产要求

适配器接收一个烘焙好的刚体片段，以及位于单位绑定帧（identity bind frame）中的、扁平、名称唯一且未量化的 Hullyeah 网格节点。零件名称必须是合法标识符。它仅将动画访问器复制到视觉 GLB 中，将碰撞外壳和 LOD 节点挂接到其视觉所属节点上，并保留原始二进制几何体和纹理。由于静止装配体中包含来自运动邻件的遮蔽，它将烘焙的环境光遮蔽强度设为零。打包的金属度和粗糙度通道保持有效。Jolteon 复用已加载的模型，恢复其静止姿态，然后将 BoneDry 采样的变换应用到对应的命名对象上。骨骼形变需要单独的蒙皮路径。

<a id="render-hinge-stills-through-the-four-mcps-directly"></a>
## 直接通过四个 MCP 渲染铰链静帧

绑定片段后，将 `animated.glb` 导入 Jolteon，并在未摆姿态的装配体上设置相机和灯光。用 `tx({"action":"checkpoint","tag":"rest"})` 保存一次该状态。对于四张 PNG 中的每一张，使用 Jolteon 的 `eval`，并设置 `from_checkpoint="rest"` 和 `strict=true`。按顺序将以下语句放入其 `code` 中：

1. 使用 `camera(fov=36) | frame(fill=0.62,az=AZ,el=25)` 对相机取景，并替换为该视角的方位角。
2. 为该端点追加 `pose_code(tracks, children, frame)` 生成的行。
3. 追加 `render(engine="fast",res=(480,480),tone="agx")`。eval 成功后，导出 PNG。

对 32° 和 −40° 两个视角的两帧都使用此流程。在较旧的 Jolteon 版本中，每次普通 eval 之前立即发送 `tx({"action":"rollback","tag":"rest"})`。旋转和平移为零时，将保持当前姿态。

<a id="reproduce-the-checks-and-mcp-comparison"></a>
## 复现检查与 MCP 对比

```sh
python3 -m pip install numpy pillow tiktoken
python3 examples/rigid-stack/check_hinge.py /tmp/hinge-trials --rounds 4
```

两种接口都执行相同的原生 MCP 工具，并获得相同的确定性姿态和缓存辅助函数。每次试验都会构建铰链、渲染其端点、更改相机，然后再次渲染两个端点。评分器检查尺寸、静止底座、枢轴、末端位移、动画轨迹、外壳归属、贴图、板件法线以及图像变化。交替接口顺序可减少启动偏差。token 计数基于序列化的工具 schema（仅计一次）、参数和结果，使用 o200k_base。耗时包括打开和关闭接口的时间。这些脚本化测量不包括模型推理、提示缓存和模型延迟。

<a id="scripting-and-existing-clients"></a>
## 脚本化与现有客户端

同一服务器有两种显式模式。每个连接只公布所选的接口。

```sh
python3 examples/rigid-stack/stack.py sdk --output /tmp/rigid-scenes
python3 examples/rigid-stack/stack.py receipt --output /tmp/rigid-scenes
```

若需要编写程序来驱动持久化的原生操作，请选择 `sdk`。使用相同的源文件调用 `execute`，程序按依赖顺序调用 `cad()`、`visual()`、`animated()` 和 `preview(azimuth,frame)`。多帧时，对字面量列表使用有界循环。混合场景中，程序可调用 `world()` 和 `scene_preview(azimuth,frame)`。

对于调用 `run` 和 `inspect` 的现有 MCP 客户端，请在其启动参数中于服务器脚本之后添加 `receipt`。其 `condition` 覆盖是严格的。无效编辑会返回错误，并保留上一版修订。现有的 `coordination.py planner|sdk|receipt` 启动命令同样可用。
