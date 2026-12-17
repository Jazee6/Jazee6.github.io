# Hugging Face 发布 Diffusers.js，扩散模型终于跑进浏览器本地 GPU

> 拆解 Hugging Face Diffusers.js 的 257 个 WebGPU 定制算子与零格式转换架构，梳理首批 8 个图像、视频、音乐模型的体积、M4 Max 基准前提与商用许可边界。

- **URL**: https://vuiki.com/posts/diffusers-js/
- **Author**: Jazee
- **Published**: 2026-12-17
- **Updated**: 2026-12-17
- **Tags**: Diffusers.js, WebGPU, Hugging Face, 前端 AI, 扩散模型
- **Language**: zh-CN

---

独立开发者想做一个带 AI 画图、修图或视频生成的网页应用，最先拦路的多半是算力账单。租云端 GPU 实例，闲时照样按小时烧钱。接第三方推理 API，每一次生成都在扣费，还得额外处理密钥保护、并发限流，以及用户素材上传云端的隐私顾虑。

2026 年 12 月 15 日，Hugging Face WebML 团队（包含 Joshua、Xenova 等核心成员）发布了 Diffusers.js 预览版（npm 包 `@huggingface/diffusers@preview`，首版 `0.0.1-preview.1`，同时支持 jsDelivr ESM CDN 直引）。这套库把图像、视频和音乐扩散模型搬进了浏览器，直接调本机 WebGPU 跑完推理，不需要服务端，不需要 API Key，提示词和生成结果全程留在本地设备。

把官方发布稿、GitHub 仓库文档和基准测试口径逐条对照看完后，可以看到这次发布在浏览器端算子性能上跨出了一大步，但测试数字背后的前提条件、数 GB 级首访下载门槛和模型商用许可差异，也必须在立项前算清楚。

## 一、Transformers.js 跑通三年后，扩散模型为什么现在才进浏览器

早在 2023 年 2 月，Hugging Face 就推出了 Transformers.js，把常见文本、语音和视觉小模型带进了浏览器。到 2026 年 10 月，Transformers.js 的单月 npm 下载量超过 2450 万次，端侧 WebML 已经跑出相当可观的装机盘子。

Diffusers 一直排在路线图下一位，却卡了近三年，障碍集中在三处。一是扩散模型权重体积庞大，动辄几个 GB；二是过去进浏览器普遍依赖 ONNX 格式转换，每上新一个模型都要重写导出脚本，维护成本极高；三是浏览器可调用的 GPU 算子速度太慢，扛不住图像和视频多步去噪的计算密度。

Diffusers.js 这次通过底层算子和上层加载方式双线破局。底层由 `@huggingface/kernels` 提供 257 个定制 WebGPU 内核，全部在真实设备上做过测试与基准校准。上层则直接用 JavaScript 编写每个模型的推理实现，免去 ONNX 转换步骤，直接读取 Hugging Face Hub 上原版发布的 `safetensors`、`GGUF`、`MLX` 乃至 `bitsandbytes NF4` 权重。

```mermaid
flowchart LR
  Hub["Hugging Face Hub\nsafetensors / GGUF / MLX / NF4"]
  Check["checkAvailability\n探测浏览器与 GPU 能力"]
  Cache["浏览器本地缓存\n首访下载后二次复用"]
  Pipeline["JS Pipeline + CPU Offload\n分阶段调度 Encoder / Denoiser / Decoder"]
  Kernels["@huggingface/kernels\n257 个定制 WebGPU 算子"]
  Out["本机直接输出\n图像 / 视频 / 48 kHz WAV"]

  Hub --> Check --> Cache --> Pipeline --> Kernels --> Out
```

仓库里还有一个顺应工程趋势的细节，团队编写了 `AGENTS.md` 并随包打进 npm 发行版，开发者配合 Coding Agent 写集成代码时可以直接读取准确接口规范。

## 二、首批 8 个模型覆盖图文音视频，API 沿用 Python 习惯

首版采取严格策展路线，导出的 `SUPPORTED_MODELS` 收录了 8 个模型家族。每个默认 Hub 仓库都在固定随机种子（seeded run）下做过跨端校验，确认浏览器输出与 Python Diffusers 一致。

![Diffusers.js 首批 8 个模型家族体量、性能与商用许可速览](https://blog-cdn.vuiki.com/2026/12/7c0790a215eb2bdac47f43a6f1a6577a.avif)

| 模型 | 任务类型 | 默认 Hub 仓库 | 权重格式 | 首次下载体积 | 许可协议 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Qwen-Image 2.1 Turbo | 文生图、多图编辑（支持 Picture 1/2） | `unsloth/Qwen-Image-2.1-Turbo-GGUF` | GGUF | 9.3 GB | Qwen research |
| FLUX.3 Klein | 文生图（蒸馏版，走 ModularPipeline） | `unsloth/flux-3-image-klein-GGUF` | GGUF | 13.1 GB | FLUX Kommunity License |
| Ideogram 4.6 | 文生图（默认 2048×2048，DMD2 LoRA 压至 2 步） | `ideogram-ai/Ideogram-4.6-dev-nf4` | bitsandbytes NF4 | 9.7 GB | 非商用（需登录签协议并传 token） |
| DreamLite | 轻量文生图（4 步出 1024×1024） | `carlofkl/DreamLite-mobile` | safetensors | 3.6 GB | CC BY-NC 4.0 |
| Bonsai Image | 轻量文生图（三值与 2-bit 量化，4 步） | `prism-ml/bonsai-image-ternary-4B-mlx-2bit` | MLX 2-bit | 3.9 GB | Apache 2.0 |
| Kandinsky ImageSR 2.0 | 单步 2× 与 4× 图像超分修复（`creativity` 0 到 8） | `kandinskylab/Kandinsky-ImageSR-2.0-GGUF` | GGUF | 4.4 GB | MIT |
| Wan 2.1 1.3B | 文生视频（最高 5 秒 / 16 fps，配 CausVid LoRA 需 4 步） | `Wan-AI/Wan2.1-T2V-1.3B-Diffusers` | safetensors + GGUF | 6.7 GB | Apache 2.0（CausVid LoRA 限非商用） |
| ACE-Step 1.5 XL Turbo | 文生音乐（支持 `[Verse]`/`[Chorus]` 歌词、BPM、调式，48 kHz WAV） | `ACE-Music/acestep-v15-xl-turbo-diffusers` | safetensors | 10.8 GB | MIT |

![官方博客展示的 FLUX.3 Klein 浏览器端本地生成样图](https://blog-cdn.vuiki.com/2026/12/0c5a55bf4836da72684ba0535a08d81f.avif)

API 风格高度沿用 Python `diffusers`，保留了 `from_pretrained`、`load_lora_weights`、`enable_model_cpu_offload` 和 `export_to_video` 等方法名，仅改为 JavaScript options 对象和 `await` 异步调用。除了通用 `DiffusionPipeline` 和组合式 `ModularPipeline`，也支持按具体 Pipeline 类单独导入，方便构建工具执行 Tree-shaking。

针对浏览器缺乏显存上报、容易卡死页面等特点，库里内置了预检、分阶段卸载、进度回调和步间中断一套完整生命周期控制。

```ts
import { DiffusionPipeline, Generator } from "@huggingface/diffusers";

const modelId = "carlofkl/DreamLite-mobile";
const available = await DiffusionPipeline.checkAvailability(modelId);
if (!available) throw new Error("当前浏览器或 GPU 不满足该模型运行条件");

const pipe = await DiffusionPipeline.from_pretrained(modelId, {
  progress_callback: (info) => console.log(info),
});

// 浏览器无法上报可用显存，按阶段仅保留单个子模块在 GPU，用完释放
pipe.enable_model_cpu_offload();

const controller = new AbortController();
const generator = new Generator().manual_seed(42); // 传入 "mps" 可匹配 Apple MPS 种子

const result = await pipe({
  prompt: "A quiet rainy alley in Kyoto at dusk",
  generator,
  signal: controller.signal,
  callback_on_step_end: (step) => console.log("step", step),
});

// 任务结束后主动归还显存
await pipe.dispose();
```

这套工程设计里有几个容易被忽略但很实用的细节。开启 `enable_model_cpu_offload()` 后，系统按 text encoder、denoiser 和 decoder 分阶段加载到 GPU，用完立刻释放，下一次再从浏览器缓存重载，还可以通过 `_exclude_from_cpu_offload` 白名单保留高频子模块。少步数加速依赖 `load_lora_weights`、`set_adapters` 与 `unload_lora_weights`（例如 DMD2 2 步 LoRA 或 CausVid 4 步 LoRA）。若想给用户做去噪过程实时预览，在 `callback_on_step_end` 里接上 `madebyollin/taeqi2_1` 这类轻量解码器就能逐帧出图。

## 三、冷静拆解 M4 Max 基准数据，跑赢 PyTorch 的前提是什么

官方发布的基准测试在同一台 Apple M4 Max MacBook Pro 上完成，对比浏览器端 Diffusers.js（Chrome Dawn WebGPU，开启 `chrome://flags/#enable-unsafe-webgpu`）与本地 Python Diffusers（PyTorch 2.14，MPS 后端）。数据取跳过首步热身后的单步去噪中位数耗时。

| 模型 | 单步任务规格 | Diffusers.js (WebGPU) | PyTorch 2.14 (MPS) | 相对加速比 |
| :--- | :--- | :--- | :--- | :--- |
| Qwen-Image 2.1 Turbo (GGUF 4-bit) | 1024×1024 图像 | 5.77 s | 6.56 s | 1.14× |
| FLUX.3 Klein (GGUF 4-bit) | 1024×1024 图像 | 3.56 s | 4.20 s | 1.18× |
| DreamLite (bfloat16 权重) | 1024×1024 图像 | 276 ms | 280 ms | 1.01× |
| Kandinsky ImageSR 2.0 (GGUF 8-bit) | 1024×1024 瓦片 | 3.77 s | 3.83 s | 1.02× |
| Wan 2.1 + CausVid LoRA (float16) | 480×832 × 33 帧 | 6.63 s | 6.63 s | 1.00× |
| ACE-Step 1.5 XL Turbo (bfloat16 权重) | 60 秒歌曲 | 593 ms | 599 ms | 1.01× |
| Bonsai Image (MLX 2-bit) | 1024×1024 图像 | 2.76 s | n/a（Python 端无法直读） | n/a |
| Ideogram 4.6 (NF4) | 1024×1024 图像 | 9.09 s | n/a（官方 NF4 限 CUDA/ROCm） | n/a |

数据背后有一处容易被低估的工程含量。除 Wan 2.1 外，PyTorch 在 MPS 上使用 `bfloat16` 计算，而当前 WebGPU 尚未支持 `bfloat16`，Diffusers.js 是在 `float32` 精度下跑出 `1.00×` 到 `1.18×` 的相对速度。此外，Bonsai Image 的 MLX 2-bit 与 Ideogram 4.6 的 NF4 在 macOS 的 Python Diffusers 下原本无法直接运行，浏览器端靠自研 WebGPU 算子一步接管了过来。

与此同时，这组基准有三项硬前提不能省去。

1. **硬件基线极高。** 测试跑在 Apple M4 Max MacBook Pro 上，普通轻薄本与核显设备的单步耗时会有明显落差。
2. **依赖实验性浏览器开关。** 成绩是在 Chrome 开启 `chrome://flags/#enable-unsafe-webgpu` 以启用 subgroup matrices 的前提下测得的。官方明确说明，未开启该开关仍可运行，但速度会下降。
3. **仅统计单步去噪中位数。** 模型下载、权重加载、WebGPU Shader 编译、Prompt 编码和最终图像解码均未计入表格。用户从打开网页到拿到第一张图的端到端耗时，会明显高于单步数字。

目前手头所有耗时数据均来自官方 M4 Max 加实验开关的基准记录，在常规主力机与默认无 flag Chrome 下打开官方 Space Demo 的真实下载耗时、首图延迟与显存占用，仍需真机实测验证。

## 四、现实边界与落地方案判断

把 Diffusers.js 放进真实产品架构评估时，有四道约束需要提前掂量。

**首访下载体积过重。** 最小的 DreamLite 也要 3.6 GB，FLUX.3 Klein 达到 13.1 GB。浏览器缓存可以解决老用户的二次复用，但面对公网自然流量的首次访客，数 GB 冷启动下载加上各家浏览器的磁盘配额限制，会让转化率掉得很快。

**显存黑盒与预览期限制。** 浏览器不向脚本暴露显存容量，9 GB 到 13 GB 级别的权重依然挑硬件。每个 Pipeline 一次只接一个 Prompt、生成一份结果，必须串行 `await`。当前包版本仍在 `@preview` 预览阶段，API 可能调整，官方建议安装时通过 `--save-exact` 锁死版本。

**仅限白名单仓库。** 现阶段 `from_pretrained` 只接受 `SUPPORTED_MODELS` 里经过校验的 8 个仓库，同架构的其他社区微调权重还不能直接替换加载。

**模型商用许可参差不齐。** 8 个模型里，DreamLite 为 CC BY-NC 4.0（非商用）；Ideogram 4.6 为非商用且 gated，需登录签协议并传 token；Wan 2.1 本体是 Apache 2.0，但能把它压到 4 步出视频的 CausVid LoRA 限非商用，去掉 CausVid 后需跑约 30 步，网页端耗时陡增；Qwen-Image 2.1 Turbo 走 Qwen research 协议，FLUX.3 Klein 走 FLUX Kommunity License，商业使用前都需要逐条核查授权条款。

首批按 MIT 或 Apache 2.0 授权、商用边界清晰的模型只有 4 个，分别是 Bonsai Image、Kandinsky ImageSR 2.0、无 CausVid LoRA 的 Wan 2.1 本体与 ACE-Step 1.5 XL Turbo。

综合这四条边界，Diffusers.js 现阶段不适合直接替代面向公网大众用户的云端生图 API，但在三类场景下已经具备实用价值。

- **隐私敏感的本地优先工具。** 例如纯前端图像超分与修复，Kandinsky ImageSR 2.0 体积 4.4 GB 且为 MIT 许可，单步即可 2× 或 4× 放大，缓存后离线可用，原始图片完全不离开用户设备。
- **创作者向桌面 PWA 与内网工具。** 目标用户本身具备高配硬件，愿意用一次权重下载换取零 API 成本与完全可控的本地环境。
- **快速原型与纯静态演示。** 免去配置 Python 环境与租用云端 GPU 实例的开销，静态站点就能验证多模态扩散工作流。

从 Transformers.js 到 Diffusers.js，浏览器端跑扩散模型最难的算子效率问题已经补上了一大截。接下来决定它能否走出极客圈的，是数 GB 权重如何更顺畅地分发缓存、浏览器标准何时开放显存查询，以及默认 Chrome 通道何时全量放开 WebGPU subgroup 特性。

## 参考信源

- [Hugging Face 官方发布博客（Diffusers.js）](https://huggingface.co/blog/diffusersjs)
- [Diffusers.js GitHub 仓库](https://github.com/huggingface/diffusers.js)
- [Diffusers.js 在线 Demo Space](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)
