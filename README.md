# TeaCache

TeaCache 根据相邻去噪步骤的变化复用部分计算结果，减少重复的模型推理。可在固定种子下调整缓存阈值，比较采样耗时和细节差异，另有 CogVideoX 专用入口。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["加载待采样模型"] --> B["设置缓存生效区间"] --> C["调整复用阈值"] --> D["固定种子比较画质"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.9.3**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-teacache-offline@1.9.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Compile Model**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Compile Model](#node-1) | `CompileModel` | 5 / 0 | `MODEL` |
| [TeaCache](#node-2) | `TeaCache` | 6 / 0 | `MODEL` |
| [TeaCache For CogVideoX](#node-3) | `TeaCacheForCogVideoX` | 3 / 0 | `COGVIDEOMODEL` |

<a name="node-1"></a>

### Compile Model

工作流标识 `CompileModel`　·　菜单 `TeaCache`

```mermaid
flowchart LR
    N["Compile Model"]
    A["model · MODEL<br/>mode · COMBO<br/>backend · COMBO<br/>fullgraph · BOOLEAN<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `backend` | `COMBO` | 下拉选项 |
| 必填 | `fullgraph` | `BOOLEAN` | 布尔值 |
| 必填 | `dynamic` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### TeaCache

工作流标识 `TeaCache`　·　菜单 `TeaCache`

```mermaid
flowchart LR
    N["TeaCache"]
    A["model · MODEL<br/>model_type · COMBO<br/>rel_l1_thresh · FLOAT<br/>start_percent · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `model_type` | `COMBO` | 下拉选项 |
| 必填 | `rel_l1_thresh` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `cache_device` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### TeaCache For CogVideoX

工作流标识 `TeaCacheForCogVideoX`　·　菜单 `TeaCache`

```mermaid
flowchart LR
    N["TeaCache For CogVideoX"]
    A["model · COGVIDEOMODEL<br/>enable_teacache · BOOLEAN<br/>rel_l1_thresh · FLOAT"] -->|必填| N
    N -->|输出| Z["model · COGVIDEOMODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COGVIDEOMODEL` | — |
| 必填 | `enable_teacache` | `BOOLEAN` | 布尔值 |
| 必填 | `rel_l1_thresh` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `model` | `COGVIDEOMODEL` | — |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-teacache-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-TeaCache](https://github.com/welltop-cn/ComfyUI-TeaCache) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
