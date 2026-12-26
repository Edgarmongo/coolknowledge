# 19 · Hugging Face 大模型分类全景（2026-12 快照）

> 数据抓取自 huggingface.co/models、huggingface.co/tasks 与 `/api/models`（下载/点赞/趋势三个排序），**快照时间 2026-12-21**。
>
> 一句话：**HF 上的“模型”不是一个维度的东西**——同一批模型同时被 `pipeline_tag`（任务）、`library_name`（格式/框架）、`tags`（许可、基座、语言、精度、部署）切了至少七刀。看懂标签体系，比背模型清单更值钱。

---

## 0. 先立坐标系：HF 用三层元数据描述每个模型

| 层 | 字段 | 作用 | 例 |
|---|---|---|---|
| 任务 | `pipeline_tag`（单值） | 决定模型卡上的 Widget、Inference API 的任务类型、筛选项 | `text-generation`、`image-text-to-text`、`image-to-video`、`robotics` |
| 库/格式 | `library_name` + 若干 tag | 决定用什么代码加载 | `transformers`、`diffusers`、`gguf`、`sentence-transformers`、`vllm`、`mlx`、`diffusion-single-file` |
| 标签 | `tags`（多值） | 许可、基座关系、语言、精度、评测、部署 | `license:apache-2.0`、`base_model:Qwen/Qwen4-35B-A3B`、`base_model:quantized:...`、`fp8`、`nvfp4`、`arxiv:...`、`endpoints_compatible` |

在这三层之上，实际选型还要再叠加 **6 个维度**：能力域（做什么）→ 家族（谁做的）→ 架构（怎么做的）→ 规模（要多少卡）→ 开放度/许可（能不能商用）→ 生态位（基座还是衍生品）。下面逐层拆。

---

## 1. 按任务与模态（官方 Tasks 体系，带计数）

> 计数来自各任务页（同一模型可计入多个任务，相加只作量级参考；单是列出的这些任务就 ≥ **113 万** 个模型仓库）。

### 1.1 六个一级域

| 一级域 | 最大任务（模型数） | 特征 |
|---|---|---|
| **文本** | text-generation **458,412** · text-classification **132,186** · token-classification 32,319 · feature-extraction 23,196 · sentence-similarity 21,141 · translation 20,149 · fill-mask 18,714 · QA 14,458 · summarization 3,117 · text-ranking 1,704 | 绝对大头；但一多半是微调/量化/适配器 |
| **多模态理解** | image-text-to-text **57,213** · any-to-any 12,563 · VQA 1,011 · video-text-to-text 649 · audio-text-to-text 540 · 文档 QA/视觉文档检索 254/227 | 旗舰模型的默认形态：新模型几乎都是 `image-text-to-text` |
| **图像生成与编辑** | text-to-image **115,365** · image-to-image 5,314 · image-to-text 2,843 · image segmentation 4,745 · object detection 8,424 · mask-generation 444（SAM 系） | 扩散模型主战场，ComfyUI 单文件分发占比高 |
| **视频** | text-to-video 3,438 · image-to-video 2,247 · video-to-video 527 · image-text-to-video 475 · video classification 2,372 | 数量不多但声量大（LTX-2.5、MiniMax-H3、Wan-2.2） |
| **语音** | ASR **42,719** · TTS **13,040** · audio classification 5,886 · audio-to-audio 2,284 | Whisper 系一家独大；TTS 靠 Kokoro 等小模型 |
| **其他** | RL **82,921** · image classification 31,970 · tabular classification/regression 1,589/853 · depth 1,026 · keypoint 631 · image-to-3D 1,115 · text-to-3D 179 | 长尾但生态完整 |

### 1.2 任务速查：要做什么 → 看哪个 `pipeline_tag` → 当前代表模型（快照）

| 想做的事 | pipeline_tag / 任务 | 2026-12 页面上的代表 |
|---|---|---|
| 通用对话 / 推理 / Agent | `text-generation`、`image-text-to-text` | DeepSeek-V4.1-Flash-1214（763B）、Qwen4-35B-A3B（57B MoE）、gpt-oss-120b、GLM-5.2、Kimi-K3、Muse-Glimmer-1.5-30B、NemoChonk-Nano-95B-A7B |
| 数学 / 代码 / 思维链 | `text-generation` + `reasoning` tag | DeepSeek-R1、DeepSeek-V4 系、Qwen3 系、Ornith-1.5-9B-GGUF、Nemotron-Labs-Cascade-3-30B-A3B |
| 视觉理解（图 + 文 → 文） | `image-text-to-text` | Qwen3.8-27B / Flash-Next、DeepSeek-V4.1、Kimi-K3、Muse-Glimmer、Cloudflare/clef-2 |
| OCR / 文档 / 视觉文档检索 | `image-text-to-text`、`visual-document-retrieval` | 各家 VLM + Florence-2、PaddleOCR 系（旧） |
| 嵌入（RAG / 聚类 / 去重） | `feature-extraction`、`sentence-similarity` | all-MiniLM-L6-v2（累计 1.42 亿下载）、bge-m3、bge-small/large-en-v1.5、gte-multilingual-base、multilingual-e5-small、nomic-embed-text-v1.5、granite-embedding-small-en-r2 |
| 重排（RAG 第二阶段） | `text-ranking` | cross-encoder/ms-marco-MiniLM-L6-v2（4,801 万下载）、bge-reranker-v2-m3 |
| 分类 / 路由 / 护栏 | `text-classification` | Convai/Laya（guardrails、calibrated decisions、RLCD）、bge-reranker 也算在此 tag 下 |
| 语音识别 | `automatic-speech-recognition` | whisper-large-v3、WhisperKit-CoreML、faster-whisper-small、wav2vec2-large-xlsr-53-ja |
| 语音合成 | `text-to-speech` | Kokoro-82M（7,561 likes，13.8M 下载）、caramel-2、audio.cpp-gguf |
| 说话人分离 / 语音增强 | `automatic-speech-recognition`、`audio-to-audio` | pyannote/speaker-diarization-3.1、quail-voice-focus |
| 实时语音对话 | `audio-text-to-text` | fishaudio/realtime1-mini-thinker |
| 音乐 / 音效 | `text-to-audio` | ACE-Music-V1-Flash |
| 文生图 / 修图 | `text-to-image`、`image-to-image` | FLUX.1-dev / schnell、Stable Diffusion XL / 1.4、Qwen-Image-2.1、Z-Image-Turbo、Ideogram-4.6-dev、FLUX.3-image-klein |
| 视频生成 | `image-to-video`、`text-to-video`、`image-text-to-video` | LTX-2.5（16.4k likes）、Wan-2.2、MiniMax-H3（音视频同步生成） |
| 3D | `image-to-3D`、`text-to-3D` | Apple/FLiTo（图 → 3D）、SAM 3D body |
| 分割 / 检测 / 追踪 | `mask-generation`、`object-detection`、`image-segmentation` | facebook/sam3（9,113 likes） |
| 机器人 / 具身 | `robotics` | SteelmanLabs/Dexter-1-0.8B |
| 决策 / 打分模型 | 无统一 tag（`decision-model`、`text-classification`） | NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 |
| 时序预测 | `time-series-forecasting` | autogluon/chronos-2（1.33 亿下载）、amazon/chronos-2 |
| 表格 | `tabular-classification/regression` | 多为 AutoGluon / sklearn 系小模型 |

> 注意：**`image-text-to-text` 已经是“通用大模型”的默认标签**，Qwen4、DeepSeek V4.1、Muse-Glimmer、Kimi-K3、NemoChonk 全在这里。想筛“纯文本 LLM”，用 `pipeline_tag=text-generation` 反而会漏掉最新的多模态旗舰。

---

## 2. 按模型家族 / 发布机构（2026-12 版图）

| 家族 / 机构 | 页面所见当前代表 | 标签与特征 | 许可 |
|---|---|---|---|
| **DeepSeek** | V4.1-Flash-1214（763B）、V4.1-Flash（0910/1017）、V4-Pro、V4-Flash-0731、V3.2、V3、R1 | MIT；`deepseek_v4/v41/v3` 架构；FP8/8-bit；趋势榜第一；R1 是点赞最高推理模型 | MIT |
| **Qwen（阿里）** | Qwen4-35B-A3B（57B 总参 / 3B 激活，MoE，10,857 likes）、Qwen3.8-27B（21,602 likes，**全站点赞第一**）、Qwen3.8-Flash-Next、Qwen3-4B/14B/0.6B、Qwen-Image-2.1、Qwen-Image-2.1-Turbo | Apache 2.0 为主；`qwen4_moe`；文生图线用 `other`；GGUF 衍生极多 | Apache 2.0 / other |
| **Meta** | **Muse-Glimmer-1.5-30B**（新家族，image-text-to-text，官方自带 GGUF）；Llama 3.x（3.1-8B/3.3-70B）仍是点赞常青树 | Llama 系 `license:llama3.x`；Muse 系 `other` | 社区许可 |
| **Mistral** | **NemoChonk-Nano-95B-A7B-Preview**、**NemoChonk-Flash-422B-A24B-Preview**（MoE，image-text-to-text）；Mistral-7B-v0.1（Apache 2.0） | 命名即规格：总参-激活参；`license:other`；多语言 tag 30+ | other / Apache |
| **Moonshot** | **Kimi-K3**（11,910 likes，compressed-tensors 8-bit，多模态） | `kimi_k3`、`feature-extraction`、`custom_code` | other |
| **Z.ai（智谱）** | **GLM-5.2**（5,110 likes，glm_moe_dsa，中英） | MIT；MoE + DSA | MIT |
| **MiniMax** | **MiniMax-H3**（图像+文本→音视频同步生成，6.9M 下载） | `diffusers`；Comfy-Org 单文件版 3,618 万下载 | other |
| **OpenAI** | gpt-oss-120b / 20b（Apache 2.0，MXFP4）、gpt2（老将，2,882 万下载） | 开放权重首次；`gpt_oss` | Apache 2.0 |
| **Google** | Gemma 4 系（如 gemma-4-12B-it 的 GGUF 衍生）、Gemma 7B 老将 | 社区许可；衍生极多 | Gemma terms |
| **NVIDIA** | Nemotron-Labs-Cascade-3-30B-A3B、Nemotron-3.5-Decision-8B-NVFP4 | Model Optimizer、NVFP4（Blackwell 原生）、MoE、decision-model | other |
| **Apple** | FLiTo（image-to-3D） | `apple-amlr` | AMLR |
| **Thinking Machines** | Inkling-2-Mini（MoE，多模态） | 社区 GGUF 热度高 | other |
| **新锐 / 社区** | Ornith-1.5-9B-GGUF（MIT，525 万下载）、Amazon-FMR/Ergo（MoE coding，MXFP4）、Convai/Laya（护栏分类）、LoyalAI/loyal-6gb（27B）、GeneralReasoning/Relic-Y2K-20B-Chat、Sandflow/dust-research | 命名越来越“产品化”，合规/安全定位模型增多 | 多为 Apache/MIT |

**图像 / 视频 / 语音厂牌**：Black Forest Labs（FLUX.1-dev / schnell、FLUX.3-image-klein）、Stability（SDXL、SD 1.4）、Tongyi-MAI（Z-Image-Turbo）、Lightricks（LTX-2.5）、Ideogram（4.6-dev）、Wan-AI（Wan-2.2）、hexgrad（Kokoro）、pyannote（说话人分离）、fishaudio（实时语音）。

**读命名后缀**：`Instruct/Chat` 对齐过指令；`Base` 未对齐；`Thinking/Thinker` 强推理；`Flash` 低延迟线；`Preview` 预览权重；`Pro` 旗舰；`Turbo/Schnell` 步数极少的蒸馏版；`-1214`/`-1017` 是日期；`-GGUF`/`-NVFP4` 是量化格式；`Uncensored/Abliterated` 是社区去审查分支。

---

## 3. 按架构与参数形态

| 类别 | 形态 | 页面例子 | 识别方式 |
|---|---|---|---|
| 稠密解码器（Dense decoder-only） | Llama 式 self-attention + FFN | Llama 3.1-8B、Qwen3-14B、gpt-oss-20b | config `architectures` |
| **MoE（混合专家）** | 总参数大、每 token 只激活一小部分 | Qwen4-35B-A3B（57B/3B）、NemoChonk-Nano-95B-A7B、NemoChonk-Flash-422B-A24B、Cascade-3-30B-A3B、GLM-5.2 | 命名 `-A3B/-A7B/-A24B`；tag `moe`/`mixture-of-experts` |
| 多模态统一模型（early-fusion VLM） | 文本 + 图像（甚至视频/音频）一起进同一个 decoder | DeepSeek-V4.1、Qwen4、Kimi-K3、Muse-Glimmer | `pipeline_tag=image-text-to-text` + `custom_code` |
| 编码器（Encoder-only） | BERT 式，做嵌入/分类/重排 | bge 系（XLM-RoBERTa/ModernBERT）、all-MiniLM、cross-encoder | `fill-mask`/`feature-extraction`/`text-ranking` |
| 编码器-解码器 | T5/BART 式 | google-t5/t5-small、Chronos-2（T5 架构做时序） | `t5` |
| 扩散 / 流匹配（图像视频） | UNet → DiT / MMDiT，flow matching | FLUX、SDXL、LTX-2.5、Wan-2.2、Qwen-Image、Ideogram | `diffusers` 或 `diffusion-single-file` |
| 语音 | Whisper（enc-dec）、StyleTTS2 系 TTS、语音 LLM | whisper-large-v3、Kokoro-82M、realtime1 | `whisper`、`audio-text-to-text` |
| 时序 | 预训练时间序列基础模型 | Chronos-2 | `chronos-forecasting` |

**MoE 命名规则**：`总参数-A激活参数`。`35B-A3B` = 总 35B、每 token 激活约 3B；`Nano-95B-A7B` 同理。含义是**显存按总参算，算力按激活算**——这正是 2026 年本地/私有部署的主力形态。

**精度与量化格式（HF 上实际见到）**：

| 格式 | 谁用 | 备注 |
|---|---|---|
| BF16 / FP16 | 基座原版 | 默认 `safetensors` |
| FP8 / 8-bit | DeepSeek V4 系、Kimi-K3 | 原生训练/发布即 FP8 |
| **NVFP4 / MXFP4** | NVIDIA Nemotron、gpt-oss、Ergo | Blackwell / Hopper 的 4-bit 原生路径 |
| **GGUF** | unsloth、AtomicChat、SC117、ISTA-DASLab、mradermacher | llama.cpp / Ollama / LM Studio 生态；tag `imatrix`、`Q4_K_M`、`UD` |
| **GSQ-RCO** | ISTA-DASLab、AtomicChat | 2026 新出现的量化格式（GPTQ 系演进） |
| compressed-tensors | Kimi-K3、Era 系 | vLLM 的压缩张量格式 |
| MLX / CoreML / ONNX / OpenVINO | Apple 系、企业部署 | 平台专用 |

---

## 4. 按参数规模与硬件落点

| 规模带 | 页面例子 | 单机可行性 | 定位 |
|---|---|---|---|
| **≤ 1B** | Qwen3-0.6B、Dexter-1-0.8B（机器人） | 手机/树莓派/浏览器 | 分类、路由、端侧、机器人控制 |
| **1–4B** | Qwen3-1.7B/4B、Llama-3.2-3B、caramel-2（TTS 1B） | 消费显卡 8–16 GB | 端侧助手、语音、轻量化微调 |
| **7–14B** | Llama-3.1-8B、Qwen3-14B、Ornith-9B、Gemma-4-12B、gpt-oss-20b | 单卡 16–24 GB（量化后） | 私有化部署主力 |
| **20–35B** | Qwen4-35B-A3B、Muse-Glimmer-1.5-30B、Cascade-3-30B-A3B、Loyal-6gb（27B）、Relic-20B | 单卡 24–48 GB（FP8/4-bit） | **2026 工作站/私有化甜点位**（MoE 让激活只有 3B） |
| **70–120B** | gpt-oss-120b、NemoChonk-Nano-95B-A7B、Llama-3.3-70B | 1–2 张 80 GB 或 Mac Studio 512 GB | 部门级服务 |
| **120–430B** | NemoChonk-Flash-422B-A24B | 8×H100/H200 级 | 企业自建旗舰 |
| **700B+** | DeepSeek-V4.1-Flash-1214（763B） | 多节点集群 / 走 API | 前沿能力，开源但门槛在推理集群 |

> 记住 2026 年的换算直觉：**30B 级 MoE（3B 激活）≈ 过去 7B 稠密的推理成本，但能力接近 30B 级稠密**。这就是“旗舰越做越大、可落地的反而越来越甜”的原因。

---

## 5. 按开放程度与许可证（能不能商用，看这里）

| 类型 | 标签 / 例子 | 能否商用 |
|---|---|---|
| **宽松开源**（可商用、可改、可闭源分发） | `license:apache-2.0`（Qwen、gpt-oss、Kokoro、gpt2）、`license:mit`（DeepSeek、GLM、Ornith、pyannote-3.1） | ✅ 最省心，看 NOTICE |
| 社区式 / 自定义许可 | `license:llama3.1`、`license:gemma`、`license:other`（Mistral、Kimi、MiniMax、LTX、Ideogram、FLUX-dev、NVIDIA） | ⚠️ 各有条款：用户量门槛、竞品限制、输出归属、再分发条件 |
| 开放但带使用限制 | `license:openrail++`（SDXL）、`license:creativeml-openrail-m`（SD1.4）、`license:cc-by-nc-4.0`、`license:bigscience-bloom-rail-1.0` | ⚠️ 非商用/用途限制，要读原文 |
| 平台条款 | `license:apple-amlr`、`license:openmdw-1.1` | 以条款为准 |

**开放度的四个层级**（HF 大多数落在前两层）：
1. 权重 + 数据 + 训练代码都公开（少数，如早期 OLMo/Pythia 系）
2. 权重 + 技术报告 + 评测（DeepSeek、Qwen、GLM、gpt-oss、Kimi——主流）
3. 只开放权重（部分社区模型）
4. 只有 API，HF 上只有蒸馏/量化衍生（闭源厂商）

> 结论：**“开放权重”≠“开源”**。可下载不等于可商用，可商用不等于无限制；`license:other` 占比这两年明显上升，企业落地前必须法务审一遍。

---

## 6. HF 独有的生态位分类：别把“衍生品”当“新模型”

HF 上一个模型页 90% 概率是衍生品。用 `base_model:` 标签一眼分清：

| 生态位 | 判定 | 页面例子 |
|---|---|---|
| **基座模型**（发布） | 机构官方仓库，无 `base_model:` | deepseek-ai/*、Qwen/*、meta-llama/*、mistralai/*、nvidia/* |
| **官方量化 / 官方 GGUF** | `base_model:quantized:<同一机构>` | unsloth/Qwen4-35B-A3B-GGUF、Muse-Glimmer 官方 GGUF |
| **社区量化** | `gguf` + `base_model:quantized:` + 第三方账号 | unsloth、AtomicChat、SC117、ISTA-DASLab、mradermacher |
| **微调 / 蒸馏** | `base_model:finetune:` | banyohavlusu23/*-Coding-Distilled-GGUF、yuxinlu1/gemma-4-12B-coder |
| **去审查分支** | `abliterated`、`uncensored`、`refusal-direction` | AtomicChat、OpenUncensored、SC117（下载量很高，但**企业别直接用**，合规与行为不可控） |
| **工具链镜像** | `library_name=diffusion-single-file`（ComfyUI）、`coreml`（WhisperKit） | Comfy-Org、argmaxinc |
| **老将常青** | 2022 年的小模型，靠生态内置下载 | all-MiniLM-L6-v2、gpt2、bert-base-uncased、whisper-small |

**为什么下载量排行榜会被“带歪”**：
- 第 1 名 `all-MiniLM-L6-v2`（1.42 亿）是 RAG/嵌入库默认拉取的小模型，被无数工具链镜像、CI 反复下载；
- `autogluon/chronos-2`（1.33 亿）同理，是库内置；
- 排名第 5、7、12、14 的 GGUF/Comfy 单文件版，下载里包含**社区量化变体的重复计数**；
- 因此**下载榜 ≈ 生态集成度**，不是能力榜；**点赞榜 ≈ 发布声势**；**趋势榜 ≈ 最近两周的新模型**（看看趋势榜前 6：DeepSeek-V4.1-Flash-1214、NemoChonk 两个预览、Qwen4-35B-A3B、Muse-Glimmer-1.5-30B、ACE-Music-V1-Flash，全部是 12 月新发布）。

---

## 7. 30 秒读懂一个模型页（检查清单）

1. **`pipeline_tag`**：它到底干什么（`image-text-to-text` 现在约等于“全能对话模型”）。
2. **`library_name`**：怎么加载——`transformers` / `diffusers` / `gguf`（llama.cpp/Ollama）/ `sentence-transformers`。
3. **`base_model:` 标签**：是基座、微调、量化还是适配器；看它衍生自谁，直接跳到原模型页看数据与评测。
4. **`license`**：商用先看这里，`other` 必读原文。
5. **参数量与激活参数量**：`35B-A3B` 的显存按 35B 算、算力按 3B 算；看显存需求按权重文件大小（`safetensors` 总大小 ×1.2）。
6. **精度 tag**：`fp8`/`nvfp4`/`gguf`/`8-bit` 决定你的卡能不能跑；GGUF 看 `Q4_K_M` 等后缀。
7. **`eval-results` / 技术报告 arxiv**：有没有自己的评测表，对比的是谁。
8. **`endpoints_compatible` / `deploy:*`**：能否托管，是否标注了 SageMaker/Azure 部署。
9. **更新时间与 `createdAt`**：HF 上“新”比“大”更重要——同一家族三个月可能换一代。
10. **看社区讨论区**：量化分支的报错、模板（chat template）问题都在那里。

---

## 7.5 附：Hugging Face Transformers 是什么（怎么「用」这些模型）

19 号前面盘点了「HF 上有什么模型」（货架），这一节补上「怎么用」（取货工具）。核心是 `library_name=transformers` 对应的 **transformers 库**。

**一句话本质**：transformers 是 Python 生态里「加载、运行、微调预训练模型」的事实标准库——**模型界的 Maven Central + 统一调用 API 的合体**。

它其实是两样东西的组合：

| 是什么 | 类比（Java 经验） |
|---|---|
| **HF Hub**（huggingface.co） | 模型界的 **Maven Central / GitHub**——下载模型的地方 |
| **transformers 库**（`pip install transformers`） | **统一 API 框架**——不管模型谁训的、什么架构，同一套代码加载调用 |

**为什么重要**：HF 上模型架构五花八门（GPT/BERT/LLaMA/T5/扩散……），transformers 用 `AutoModel` 统一加载，**把「用哪个模型」和「怎么用」解耦**：

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

# 换模型 = 只改这一行字符串，代码不动
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-7B")
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-7B")

inputs = tokenizer("你好", return_tensors="pt")
outputs = model.generate(**inputs)
print(tokenizer.decode(outputs[0]))
```

**三类能力**：推理（加载即跑）、微调（自己数据续训）、pipeline（一行跑完一个任务如摘要/情感分析）。

**⚠️ 对 Java 应用工程师的关键提醒**：transformers 主要服务「模型侧」（研究/微调/自建推理）。而 44 号笔记确立的「LLM 应用开发」路线是**直接调 API，不必先学 transformers**：

| 路线 | 用什么 | 场景 |
|---|---|---|
| 调 API（你的路线） | OpenAI SDK、Spring AI、HTTP | 做应用、快速落地，**推荐** |
| 本地跑模型 | transformers / vLLM / llama.cpp / Ollama | 私有化、离线、深度定制 |

**一句话**：可以「知道」transformers 是什么（看得懂别人的代码），但**不必先学会它**才能做 LLM 应用——和 44 号「PyTorch/CUDA/vLLM 不是应用开发前置课」同一判断。第 8 节的 Java 落点也强调：**别直接接 HF 原始权重**，经过 vLLM/Ollama 统一成 OpenAI 兼容接口，Java 只认这一个接口。

### 7.6 附：transformers vs vLLM vs Ollama —— 三个「加载器」什么时候用哪个

同样是「把 HF 上的模型跑起来」，transformers、vLLM、Ollama 定位完全不同。一句话分清楚：

- **transformers** = 研究/微调/原型验证的「通用取货 API」，正确性优先、不追求速度
- **vLLM** = 生产推理的「高性能引擎」，吞吐优先（PagedAttention、连续批处理）
- **Ollama** = 本地一键跑模型的「桌面工具」，省心优先（一条命令下载即跑）

| 维度 | transformers | vLLM | Ollama |
|---|---|---|---|
| 定位 | 通用框架（研究/微调/原型） | 高吞吐推理引擎（生产） | 本地傻瓜式运行 |
| 安装 | `pip install transformers` | `pip install vllm`（要 GPU/CUDA） | 装一个桌面 App / 一条命令 |
| 速度 | 慢（按 batch 跑） | **极快**（连续批处理 + PagedAttention） | 中（底层也常套 llama.cpp） |
| 微调 | ✅ 核心能力 | ❌ 只做推理 | ❌ 只做推理 |
| 多模型支持 | 最全（HF 全量） | 主流 LLM/多模态 | 常见开源模型（GGUF） |
| 出接口 | 无（自己写服务） | ✅ **OpenAI 兼容 /v1 端点** | ✅ **OpenAI 兼容端点** |
| 面向谁 | 研究者、要微调的人 | 平台/运维（要扛 QPS） | 个人、要离线用 |

**给你的选型结论（直接照抄）**：

| 你的场景 | 选谁 |
|---|---|
| 做 LLM 应用、要接 Java | 都不用碰模型加载器，**直接调 API**（云端或自建的 OpenAI 兼容端点） |
| 公司要私有化部署、扛并发 | **vLLM** 起服务 → 暴露 OpenAI 兼容 `/v1` → Java 用 Spring AI 接 |
| 本地想零成本跑个小模型试效果 | **Ollama**（一条命令，自带 OpenAI 兼容端点，本机 127.0.0.1:11434） |
| 看论文/复现/微调垂直模型 | **transformers**（这时候才真正需要它） |

**关键直觉**：它们不是「三选一」的竞争关系，而是**同一条链路上的不同环节**——模型权重在 HF Hub，transformers 是「研究入口」，vLLM/Ollama 是「部署入口」，而你（Java 应用工程师）站在最上层，**认准 OpenAI 兼容接口这一个契约**，下面换 vLLM 还是 Ollama 都不影响你的代码。这正是第 8 节「Java 只认一个接口」的展开。

---

## 8. 对 Java / Spring 工程师的选型落点

| 需求 | 选 | 怎么接 |
|---|---|---|
| 通用对话 / 工具调用（云端） | DeepSeek-V4.1、Qwen4-35B-A3B、GLM-5.2、gpt-oss-120b、Mistral NemoChonk | 全部 OpenAI 兼容端点 → Spring AI `ChatClient` + `base-url` |
| 私有化 / 本地 | Qwen4-35B-A3B（MoE，3B 激活）、Muse-Glimmer-1.5-30B、Ornith-1.5-9B | vLLM / SGLang 起服务，或 Ollama 跑 GGUF |
| RAG 向量化 | bge-m3（多语言）、gte-multilingual-base、multilingual-e5-small | 走 TEI/Python 服务 → Spring AI `EmbeddingModel` 调端点 |
| 重排 | bge-reranker-v2-m3、cross-encoder/ms-marco-MiniLM-L6-v2 | 同上，Spring AI `VectorStore` 二次排序 |
| 视觉理解 | Qwen3.8-27B / Qwen3.8-Flash-Next、Kimi-K3 | 多模态消息体 |
| 语音 | whisper-large-v3 / faster-whisper（ASR）、Kokoro-82M（TTS） | 本地小服务或云端 STT/TTS |
| 生图 / 视频 | FLUX、Qwen-Image-2.1、Z-Image-Turbo、LTX-2.5 | 多为 Python diffusers / ComfyUI，Java 侧只调任务接口 |
| 评分 / 路由 / 护栏 | Convai/Laya、Nemotron-Decision-8B | 走 `text-classification` 端点做闸门 |

> 与 16 号笔记呼应：**不要直接接 HF 上的原始权重**（`pipeline_tag` 只是元数据，不是服务契约）；经过 vLLM/Ollama/TEI 统一成 OpenAI 兼容 HTTP 或 gRPC/MCP，Java 侧只认这一个接口。

---

## 9. 注意事项

1. **HF 上“模型总数”≠“大模型数”**：`text-generation` 的 45.8 万里大量是 LoRA 适配器、量化副本、微调分支；真正的基座模型数量少两个量级。
2. **同一模型多标签重复计数**：一个模型同时出现在 image-text-to-text / feature-extraction / any-to-any 里；看任务计数只当量级。
3. **下载量滞后且被工具链放大**：2022 年的 MiniLM 仍是第一；不要用下载量判断“谁最强”。
4. **时间戳要留一手**：页面上的 `lastModified` 与 `createdAt` 语义不同，部分 API 字段缺失；以模型卡与 commit 历史为准。
5. **社区 `uncensored/abliterated` 分支**：下载量很大，但行为不可控且许可与合规风险高，**企业生产不要用**。
6. **名字带 `Preview`**：权重可能随时撤回或变更；生产要固定 revision（commit hash），不要只写 `main`。

---

## 10. 自检问题

1. 为什么“纯文本大模型”筛 `pipeline_tag=text-generation` 会漏掉 2026 年的旗舰？
2. `Qwen4-35B-A3B` 的 `35B` 和 `A3B` 分别决定什么资源（显存 vs 算力）？
3. `all-MiniLM-L6-v2` 下载量 1.42 亿，为什么这不是“最强模型”的证据？
4. `license:other` 和 `license:apache-2.0` 的差别是什么？落地时要看哪三件事？
5. `base_model:quantized:` 和 `base_model:finetune:` 有什么区别？各举一个页面例子。
6. 为什么 DeepSeek-V4.1-Flash 这类模型被标成 `image-text-to-text` 而不是 `text-generation`？
7. GGUF、FP8、NVFP4、compressed-tensors 各面向什么硬件和运行时？
8. 一个 30B 级 MoE 模型（3B 激活）能不能在 24 GB 消费显卡上跑？要看哪三个字段？

---

## 相关笔记

- [14-python-ai-stack.md](14-python-ai-stack.md)：这些模型的加载/推理库（transformers、vLLM、Ollama、sentence-transformers）
- [15-spring-ecosystem-stack.md](../java/15-spring-ecosystem-stack.md)：Spring AI 2.x 接 OpenAI 兼容端点
- [16-python-java-ai-stack-map.md](../java/16-python-java-ai-stack-map.md)：Java 侧 embedding / rerank / 模型调用对照
- [09-database-catalog.md](../java/09-database-catalog.md)：向量库与 pgvector 的位置
