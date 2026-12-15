# TeaCache

简体中文 · [English](README.en.md)

## 简介

TeaCache 根据相邻去噪步骤的变化复用部分计算结果，减少重复的模型推理。

**主要功能**

- 用 `rel_l1_thresh` 控制缓存复用阈值
- 按采样进度限定缓存生效区间
- 通过 `cache_device` 选择缓存所在设备

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>对比缓存阈值对画质的影响</summary>

相关节点　[TeaCache](#node-2)

![对比缓存阈值对画质的影响](docs-cn/art/workflow.svg)

![TeaCache 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>对比 FLUX 启用缓存前后的细节</summary>

![对比 FLUX 启用缓存前后的细节](assets/compare_flux.png)

</details>

<details>
<summary>将 TeaCache 接入模型编译节点</summary>

![将 TeaCache 接入模型编译节点](assets/compile.png)

</details>

## ComfyUI 工作流

在画布上添加 [TeaCache](#node-2)。

相邻去噪步骤差异较小时，复用前一步的部分计算结果。可先固定种子和缓存区间，再逐步调整阈值，比较采样时间与细节保留程度。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-teacache-offline@1.9.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `TeaCache`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Compile Model</summary>

工作流标识 `CompileModel`　·　菜单 `TeaCache`

![Compile Model · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `backend` | `COMBO` | 下拉选项 |
| 必填 | `fullgraph` | `BOOLEAN` | 布尔值 |
| 必填 | `dynamic` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

</details>

<a name="node-2"></a>

<details>
<summary>TeaCache</summary>

工作流标识 `TeaCache`　·　菜单 `TeaCache`

![TeaCache · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `model_type` | `COMBO` | 下拉选项 |
| 必填 | `rel_l1_thresh` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `cache_device` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

</details>

<a name="node-3"></a>

<details>
<summary>TeaCache For CogVideoX</summary>

工作流标识 `TeaCacheForCogVideoX`　·　菜单 `TeaCache`

![TeaCache For CogVideoX · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COGVIDEOMODEL` | — |
| 必填 | `enable_teacache` | `BOOLEAN` | 布尔值 |
| 必填 | `rel_l1_thresh` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `model` | `COGVIDEOMODEL` | — |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
