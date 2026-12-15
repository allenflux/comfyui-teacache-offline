# TeaCache

[简体中文](README.md) · English

## About

Reuse intermediate results across similar denoising steps. Set the reuse threshold and sampling interval, or use the dedicated CogVideoX node.

**Features**

- Cache reuse threshold set by `rel_l1_thresh`
- Configurable caching window within the sampling schedule
- Storage device selection with `cache_device`

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Compare image quality across cache thresholds</summary>

Nodes · [TeaCache](#node-2)

![Compare image quality across cache thresholds (Chinese diagram)](docs-cn/art/workflow.svg)

![TeaCache wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Compare FLUX image detail with and without caching</summary>

![Compare FLUX image detail with and without caching](assets/compare_flux.png)

</details>

<details>
<summary>Connect TeaCache to model compilation</summary>

![Connect TeaCache to model compilation](assets/compile.png)

</details>

## ComfyUI workflow

Start with [TeaCache](#node-2).

1. Load the diffusion model.
2. Choose the active caching interval.
3. Tune the reuse threshold.
4. Compare results with a fixed seed.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-teacache-offline@1.9.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `TeaCache`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Compile Model</summary>

Workflow ID `CompileModel` · Menu `TeaCache`

![Compile Model · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `backend` | `COMBO` | Dropdown |
| Required | `fullgraph` | `BOOLEAN` | Boolean |
| Required | `dynamic` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

</details>

<a name="node-2"></a>

<details>
<summary>TeaCache</summary>

Workflow ID `TeaCache` · Menu `TeaCache`

![TeaCache · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `model_type` | `COMBO` | Dropdown |
| Required | `rel_l1_thresh` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `cache_device` | `COMBO` | Dropdown |
| Output 1 | `model` | `MODEL` | Diffusion model |

</details>

<a name="node-3"></a>

<details>
<summary>TeaCache For CogVideoX</summary>

Workflow ID `TeaCacheForCogVideoX` · Menu `TeaCache`

![TeaCache For CogVideoX · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COGVIDEOMODEL` | — |
| Required | `enable_teacache` | `BOOLEAN` | Boolean |
| Required | `rel_l1_thresh` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `model` | `COGVIDEOMODEL` | — |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
