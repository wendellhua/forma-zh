<a id="how-to-deploy-forma-http-docker-cloud-and-sandboxes"></a>
# 如何部署 Forma（HTTP、Docker、云端与沙箱）

本指南介绍如何将 Forma 作为无头 HTTP 微服务（`forma-server`）运行，如何将 `FROM scratch` 容器部署到云服务商（AWS、Cloudflare Containers、Google Cloud Run、Fly.io），或如何为 AWS Lambda 和离线沙箱打包静态 Linux `musl` 二进制文件。

`forma-server` 不纳入 Cargo 的 `default-members`，以保持核心 CLI/MCP 构建的精简。它禁用了宿主机文件系统访问（`allow_fs_import = false`），限制脚本大小（`max_statements = 1024`），强制执行 `16 MiB` 的请求体上限，并通过有界工作线程池处理任务。

<a id="option-a-build-and-run-forma-server-natively-with-cargo"></a>
## 方案 A：使用 Cargo 原生构建并运行 `forma-server`

使用 `--profile static-release`（完整 LTO、单一代码生成单元、去除符号）或 `--release` 进行构建：

```bash
cargo build --profile static-release -p forma-server
./target/static-release/forma-server --bind 127.0.0.1:8080 --workers 4
```

你也可以通过环境变量配置绑定地址和工作线程数：

```bash
FORMA_BIND=0.0.0.0:8080 FORMA_WORKERS=4 ./target/static-release/forma-server
```

验证服务器是否正常运行：

```bash
curl -s http://127.0.0.1:8080/health
```

预期响应：

```json
{"status":"ok","version":"0.4.5","workers":4}
```

<a id="option-b-deploy-the-from-scratch-docker-image-aws-cloudflare-cloud-run-flyio"></a>
## 方案 B：部署 `FROM scratch` Docker 镜像（AWS、Cloudflare、Cloud Run、Fly.io）

仓库中的 [`Dockerfile`](../../Dockerfile) 会构建静态 `musl` 二进制文件（使用 `--profile static-release` 构建 `forma-server` 和 `forma`），并将其复制到 `FROM scratch` 镜像中（最终镜像 `< 5 MB`），同时设置 `FORMA_BIND=0.0.0.0:8080` 并暴露端口 `8080`：

```bash
docker build -t forma-server:0.4.5 .
docker run --rm -p 8080:8080 -e FORMA_WORKERS=4 forma-server:0.4.5
```

由于该容器不需要 GPU，内存占用约 15 MB，因此可直接部署到 **AWS ECS/Fargate/App Runner**、**Cloudflare Containers**、**Google Cloud Run**、**Azure Container Apps**、**Fly.io**、**Railway** 和 **Render**。

<a id="option-c-static-linux-binaries--offline-sandboxes-aws-lambda-chatgpt-vm"></a>
## 方案 C：静态 Linux 二进制文件与离线沙箱（AWS Lambda、ChatGPT 虚拟机）

GitHub Releases（`.github/workflows/server-release.yml`）会为 **`x86_64`** 和 **`aarch64`**（AWS Lambda Graviton）发布静态链接（`+crt-static`）的 Linux `musl` 二进制文件：

- `forma-linux-{x86_64,aarch64}-musl.tar.gz` —— 独立的 `forma` CLI
- `forma-server-linux-{x86_64,aarch64}-musl.tar.gz` —— 独立的 `forma-server` HTTP 工作进程
- `forma-sandbox-linux-{x86_64,aarch64}.zip` —— 单文件离线套件（`forma` + [`sandbox/forma.py`](../../sandbox/forma.py) + `SKILL.md`）

对于 **AWS Lambda**：
- *Node.js 运行时：* `npm install forma-3d`（与架构无关的 WASM，可在 128 MB 的 Lambda 中运行）。
- *Python 运行时：* 打包 `forma-sandbox-linux-{x86_64,aarch64}.zip`（或将 `forma` 放入路径为 `/opt/bin/forma` 的 Lambda Layer 中），然后 `import forma`。
- *容器 / 自定义运行时：* 使用 AWS Lambda Web Adapter（`AWS_LWA_PORT=8080`）部署 `Dockerfile`。

对于**智能体虚拟机（`boat.dev`、Modal、E2B、Daytona、Colab）**：直接运行 `npx -y forma-3d`、`cargo build --release`，或使用静态 `musl` 压缩包。

<a id="evaluate-a-script-and-receive-a-binary-mesh-or-render"></a>
## 求值脚本并接收二进制网格或渲染结果

发送 `POST /v1/eval` 请求，并将 `format` 设为 `"glb"`、`"obj"`、`"stl"`、`"3mf"`、`"step"`、`"png"` 或 `"svg"`，即可获得二进制输出以及 `X-Forma-*` 不变量响应头：

```bash
curl -sS -D - http://127.0.0.1:8080/v1/eval \
  -H 'Content-Type: application/json' \
  -d '{
    "code": "p = box(40, 20, 6) | cut(cyl(5, 10)) | bevel(vertical, 1.5)",
    "unit": "mm",
    "strict": true,
    "format": "glb"
  }' \
  -o bracket.glb
```

检查响应头中的几何遥测数据：

- `X-Forma-Exec-Ms`：服务端执行时间（毫秒）。
- `X-Forma-Watertight`：`true` 或 `false`，表示是否水密。
- `X-Forma-NonManifold`：非流形边的数量。
- `X-Forma-Verts` / `X-Forma-Faces`：输出的顶点数与面数。

若需要 `ok`、`elapsed_ms`、`text`、`parts`、`diff` 和 `warnings`，请设置 `"format": "json"`（默认值）；若需要纯文本观测结果，则设置 `"format": "text"`。

<a id="pass-external-meshes-safely-without-host-disk-access"></a>
## 在无宿主机磁盘访问的情况下安全传入外部网格

由于 `forma-server` 设置了 `allow_fs_import = false`，`load("...")` 只能读取请求中 `assets` base64 映射所提供的键：

```bash
MESH_B64=$(base64 < input.glb | tr -d '\n')
curl -sS http://127.0.0.1:8080/v1/eval \
  -H 'Content-Type: application/json' \
  -d "{
    \"code\": \"p = load(\\\"input.glb\\\") | decimate(ratio=0.5)\",
    \"format\": \"glb\",
    \"assets\": { \"input.glb\": \"$MESH_B64\" }
  }" \
  -o lod.glb
```

若无需编写脚本即可清理单个资产，请调用 `POST /v1/process`：

```bash
curl -sS http://127.0.0.1:8080/v1/process \
  -H 'Content-Type: application/json' \
  -d "{
    \"asset_base64\": \"$MESH_B64\",
    \"input_format\": \"glb\",
    \"output_format\": \"glb\",
    \"yup\": true,
    \"center_z0\": true,
    \"decimate\": 0.5
  }" \
  -o cleaned.glb
```

<a id="handle-concurrency-and-backpressure-in-production"></a>
## 在生产环境中处理并发与背压

- 工作线程数默认为 `available_parallelism().clamp(1, 8)`，可通过 `--workers` 或 `FORMA_WORKERS` 调高至 `64`。
- 请求队列上限为 `workers * 8` 个待处理任务。队列饱和时，`forma-server` 会立即返回 `503 Service Unavailable`，并附带 JSON 错误 `"worker queue saturated"`，以便上游负载均衡器卸载流量或重试。
- 请勿发送 `Transfer-Encoding: chunked` 请求；`forma-server` 要求提供 `Content-Length`，对分块请求体返回 `501 Not Implemented`。
- 若需将 `forma-server` 暴露到回环地址之外，请将其置于终止 TLS 的反向代理（如 Caddy、nginx 或 Envoy）之后。

<a id="related-references"></a>
## 相关参考

- [参考：MCP、JS/TS 与 HTTP API](../reference/apis.md)
- [说明：架构](../explanation/architecture.md)
