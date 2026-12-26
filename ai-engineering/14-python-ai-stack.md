# 14 · Python AI 生态技术栈

> 一句话：**Python 是 AI 的「指挥语言」**——训练、微调、推理、Agent 编排、评测、观测，所有新能力的第一份实现和文档几乎都在 Python 里。但它的强项不在速度，而在**胶水与生态**：把 GPU 内核（C++/CUDA）、推理引擎（C++/Rust 内核 + Python 接口）、外部服务（HTTP/gRPC）粘起来。理解这条边界，比背库名重要。

## 0. 全景：七层（自下而上）

| 层 | 解决什么 | 代表库 / 工具 |
|---|---|---|
| 工程与观测（横切） | 环境、依赖、测试、追踪、评测 | uv、pyproject.toml、ruff、pytest、Jupyter；W&B/MLflow、Langfuse/LangSmith、lm-evaluation-harness |
| 数据与数值 | 加载、清洗、计算、画图 | NumPy、pandas、Polars、PyArrow、DuckDB、Matplotlib/Plotly |
| 训练与框架 | 定义模型、分布式训练 | PyTorch、JAX、Transformers、Accelerate、DeepSpeed、FSDP2、Ray、Lightning |
| 微调与对齐 | 让开源模型适配任务 / 对齐偏好 | PEFT(LoRA/QLoRA)、TRL(SFT/DPO/GRPO)、Unsloth、Axolotl、LLaMA-Factory、verl |
| 推理与部署 | 把模型变成低延迟、高吞吐服务 | vLLM、SGLang、TGI、TensorRT-LLM、LMDeploy；Ray Serve、Triton、BentoML、FastAPI |
| RAG 与记忆 | 检索、重排、解析、向量存储 | sentence-transformers、TEI、BGE、rerankers、FAISS、pgvector、Milvus、Qdrant、Docling、RAGAS |
| 应用与 Agent | 调模型、编排、工具、工作流、评测 | OpenAI/Anthropic SDK、LiteLLM、LangGraph、LlamaIndex、DSPy、MCP SDK、Pydantic AI、OpenAI Agents SDK |

---

## 1. 工程与观测层（最容易被跳过，但每天在用）

### 环境与依赖
- **uv**（Astral）：2024 年后事实标准，包管理 + 虚拟环境 + Python 版本管理三合一，`pip install` 可由 `uv pip` 替代，速度快一个数量级；配合 `pyproject.toml` 声明依赖、`uv.lock` 锁版本。
- **conda / mamba**：仍常见于需要 CUDA、非 Python 依赖（如某些 C 库）的科研环境；纯 Python 项目不必上 conda。
- **Poetry / PDM**：老项目仍能看到；新项目优先 uv。
- **venv**：标准库自带，临时隔离够用。

### 代码质量
- **ruff**：lint + format 合一，替代 Flake8、Black、isort；启动快、配置少，新项目默认。
- **pytest**：测试事实标准；`pytest-mock`、`pytest-asyncio`、`pytest-cov`。
- **类型**：`typing` / `pydantic`（运行时校验）/ mypy 或 pyright（静态检查）。LangChain 生态与结构化输出里 **Pydantic 是事实中心**，必须先会。
- **Jupyter / ipykernel**：探索、demo、分析，不适合直接当生产代码（注意状态乱序问题）。

### 追踪与评测（LLM 特有）
| 类别 | 工具 |
|---|---|
| 调用链追踪 / LLM 可观测 | **Langfuse**（开源可自建）、LangSmith、Arize Phoenix、Opik，统一基于 OpenTelemetry 语义约定 |
| 实验管理 | Weights & Biases、MLflow、TensorBoard |
| 评测 | lm-evaluation-harness（学术 benchmark）、RAGAS（RAG）、DeepEval、Inspect AI（安全评测）、promptfoo（回归对比） |
| 数据版本 | DVC、LakeFS；标注 Argilla / Label Studio |

> 对应 08 号笔记「没有 eval 的 prompt 迭代 = 不上测试就上线」：Python 侧的 `DeepEval` / `RAGAS` 就是给 Agent 写断言的地方。

---

## 2. 数据与数值层

- **NumPy**：多维数组与向量化计算的基石，几乎所有库的底层约定。
- **pandas**：表格分析的老标准；数据量大（千万行以上）或要速度时用 **Polars**（Rust 内核、惰性求值、多线程）或 **DuckDB**（进程内嵌入式列存，直接 SQL 查 Parquet）。
- **PyArrow**：列式内存格式与 Parquet/ORC 读写，pandas/Polars/DuckDB 的公共底座。
- **可视化**：Matplotlib（基础、静态）、Plotly / Altair（交互）、Seaborn（统计图）。
- **实验跟踪和 ML 数据集**：Hugging Face `datasets`（内存映射、流式读取，训练必备）。

一句话选型：**小数据 pandas 够用；大数据 Polars 或 DuckDB；要 SQL 就 DuckDB；要共享零拷贝就用 Arrow。**

---

## 3. 训练与框架层

| 框架 / 库 | 定位 | 现状 |
|---|---|---|
| **PyTorch** | 主流深度学习框架 | 学术界与工业界事实标准；`torch.compile` 图优化；`torch.distributed` + **FSDP2** 做数据/参数分片；TorchScript 已过时 |
| **JAX** | 函数式、可自动微分与向量化 | Google/DeepMind 研究主流，TPU 友好；生产覆盖不如 PyTorch |
| **TensorFlow / Keras** | 老牌框架 | 存量部署仍在，新项目少 |
| **Hugging Face Transformers** | 模型/分词器/权重统一接口 | 加载任何开源模型的默认入口；`AutoModel`、`pipeline` |
| **Accelerate** | 把单卡代码改成多卡/多机 | 轻量，适合普通工程师 |
| **DeepSpeed / Megatron-LM** | 大模型训练并行（ZeRO、张量并行、流水并行） | 训练大模型才需要 |
| **Ray** | 分布式计算（Train / Tune / Data / Serve） | 从调参到放模型服务一体；KubeRay 对接 K8s |
| **timm** | 视觉模型库 | CV 常用 |
| **diffusers** | 扩散模型（图像/视频生成） | 生成类模型默认 |
| **PaddlePaddle / MindSpore** | 国产框架 | 国产化项目、特定硬件适配 |

> 定位提醒：这张图里绝大多数层你只需要会用，不需要精通。对应用 / Agent 工程师，PyTorch 到「能手写训练循环、看懂 loss/显存/梯度」即可，不必去读算子实现。

---

## 4. 微调与对齐层（按需）

| 工具 | 作用 |
|---|---|
| **PEFT** | LoRA / QLoRA / Prefix-tuning 官方实现，冻结基座只训练小矩阵 |
| **TRL** | Hugging Face 的后训练工具箱：SFT、DPO、GRPO、PPO；RLHF 的通用入口 |
| **Unsloth** | 优化 LoRA 训练速度与显存（单卡微调常用） |
| **Axolotl / LLaMA-Factory** | YAML 配置驱动的微调流水线，适合团队批量实验（后者国内社区活跃） |
| **verl / OpenRLHF** | 面向大模型的 RL 训练框架（GRPO/PPO 等） |
| **bitsandbytes** | 4/8bit 量化训练与推理的基础库 |

选型顺序：**先 prompt + 上下文 + RAG + 评测**；这四样解决不了，再考虑 LoRA；数据量小、效果不明显时，微调是最后手段而不是第一手段（与 07 号笔记「不要一头扎进训练」一致）。

---

## 5. 推理与部署层（Agent 工程师最常碰）

### 5.1 推理引擎（服务端，高吞吐）
| 引擎 | 特点 |
|---|---|
| **vLLM** | 事实标准之一；PagedAttention 显存分页、连续批处理、OpenAI 兼容 API；生态最全 |
| **SGLang** | 高吞吐 + 结构化输出/前缀缓存强，RADIX 前缀缓存、MoE 支持好；业内广泛用于大规模服务 |
| **TensorRT-LLM** | NVIDIA 官方，极致性能但绑定 GPU 与编译流程，部署重 |
| **TGI** | Hugging Face 的推理服务，集成度高，配 HF 生态顺 |
| **LMDeploy** | 国产（InternLM 系），TurboMind 内核 |
| **llama.cpp / Ollama** | 本地/端侧 CPU+GPU 推理，GGUF 格式；Ollama 一条命令跑模型，适合本地开发 |
| **MLC-LLM** | 跨平台（浏览器、移动端）编译部署 |

要点：vLLM/SGLang/TGI 都暴露**OpenAI 兼容接口**——所以业务代码写一个 `OpenAI` client、换 `base_url` 即可切换后端，不要把后端 SDK 写死。

### 5.2 量化
- **GPTQ / AWQ**：训练后量化（4bit 权重），配 vLLM/AutoAWQ 等；
- **GGUF**：llama.cpp 生态格式，本地运行常用；
- **bitsandbytes**：NF4/INT8，微调与加载方便；
- **FP8 / INT4**：新一代 GPU 原生低精度，看引擎支持。

### 5.3 服务化与网关
- **FastAPI + Uvicorn**：Python 服务的事实标准，配 Pydantic 自动校验、自动文档；流式用 SSE / `StreamingResponse`。
- **Ray Serve**：Python 原生模型服务与扩缩容，和 Ray 训练共栈。
- **Triton Inference Server**：NVIDIA 多框架推理服务器（Python backend），企业侧常见。
- **BentoML**：打包为可部署服务。
- **K8s 侧**：KServe、vLLM production stack、GPU Operator、KubeRay（见 11 号笔记）。
- **网关 / 路由**：LiteLLM Proxy（统一多家模型、限流、记账、fallback）。

---

## 6. RAG 与检索层

| 环节 | 常用库 |
|---|---|
| 文档解析 | **Docling**（PDF/表格/版式强）、Unstructured、PyMuPDF、marker |
| 切分 | LangChain/LlamaIndex 的 splitter 或自己写按结构切 |
| Embedding | sentence-transformers、Hugging Face **TEI**（服务端）、BGE / FlagEmbedding、各家 API embedding |
| 重排 Reranker | bge-reranker、cross-encoder、Cohere Rerank 等 |
| 向量存储 | **FAISS**（本地算法库）、**pgvector**（已有 PG 首选）、Milvus、Qdrant、Chroma、LanceDB、Elasticsearch dense_vector |
| 检索策略 | 向量、BM25 关键词、混合检索（hybrid）、元数据过滤、多查询改写、父子块 |
| 评估 | **RAGAS**（忠实度/相关性/召回）、DeepEval |

一张经验表（与 09 号笔记「数据量小先用 pgvector」呼应）：原型用 FAISS/Chroma；已有 PostgreSQL 用 pgvector；千万级以上、要高可用再上 Milvus/Qdrant；不要一开始就上向量数据库集群。

---

## 7. 应用与 Agent 层（你的主战场）

### 7.1 模型调用与网关
- **OpenAI Python SDK**：已事实上成为多家兼容接口的通用客户端（`base_url` 切换 DeepSeek、Qwen、vLLM 等）；Anthropic SDK、Google GenAI SDK 各有所长。
- **LiteLLM**：统一 100+ 模型的接口、成本追踪、重试、fallback，既可当库也可当网关。
- **httpx**：异步 HTTP 客户端（比 requests 更现代，FastAPI 生态默认）。

### 7.2 编排框架（按复杂度选，别一上来就上重框架）
| 工具 | 定位 | 何时用 |
|---|---|---|
| 直接调 SDK + Pydantic | 最小栈 | 单轮/少量工具；**能直接调就别绕框架** |
| **Pydantic AI** | 类型安全、结构化输出为中心的 Agent 框架 | 偏工程、重 schema 校验 |
| **OpenAI Agents SDK** | 轻量 Agents + Handoff + Guardrails + Tracing | 用 OpenAI 兼容接口、想要官方小内核 |
| **LangGraph** | 图/状态机式编排，支持持久化、中断、人工审批、子图 | 多步、长时、需可恢复/可审的 Agent（最常被用于生产） |
| **LlamaIndex** | 数据/检索优先 | RAG 重、知识库、文档问答 |
| **DSPy** | 用「声明式模块 + 优化器」自动调 prompt/权重 | 想系统化迭代 prompt、要指标驱动优化 |
| **CrewAI / AutoGen(Microsoft Agent Framework) / smolagents / Google ADK** | 多 Agent 角色协作 | 明确需要多个角色分工时；多数业务单 Agent 足够 |
| **Temporal Python SDK** | 持久化工作流（任意代码，重试/恢复强） | 长时任务、跨天、强一致状态机（与 Java 世界 Temporal 同源） |

### 7.3 工具与协议
- **MCP（Model Context Protocol）官方 Python SDK + FastMCP**：把内部 API/数据库/文件系统暴露成工具的事实标准协议；Java 侧也有 MCP SDK。
- **工具 schema**：优先用 Pydantic model 生成 JSON Schema，和 02 号笔记里手写 `TOOLS` 是同一件事的工业化版本。
- **结构化输出**：`response_format=json_schema`、`pydantic_ai`、`instructor` / `outlines`；用 schema 约束替代「求它输出 JSON」。

### 7.4 护栏与安全
- NeMo Guardrails、Guardrails AI、Presidio（PII 脱敏）、LLM Guard；再加应用层 RBAC、工具白名单、写操作人审闸门（对应 07/08 号笔记）。

---

## 8. 2026 年「默认推荐栈」（个人 / 小团队 → 生产）

| 阶段 | 默认选择 |
|---|---|
| 环境与工程 | Python 3.12 + **uv** + ruff + pytest + pyright/mypy |
| 调模型 | OpenAI SDK（兼容接口）或 LiteLLM；结构化输出用 Pydantic |
| 本地模型 | Ollama / llama.cpp；服务化试 vLLM 或 SGLang（OpenAI 兼容端点） |
| Agent | 简单场景直接用 SDK；复杂场景 **LangGraph**（或 Pydantic AI）；RAG 重选 LlamaIndex |
| 工具协议 | FastMCP / 官方 MCP SDK |
| 检索 | sentence-transformers/BGE + pgvector（或 FAISS）；RAGAS 评估 |
| 服务 | FastAPI + Uvicorn（SSE 流式）；Ray Serve 可选；部署上 K8s（KServe） |
| 观测与评测 | Langfuse（或 LangSmith）+ OpenTelemetry；DeepEval / RAGAS + lm-eval-harness |
| 微调 | 先不动；确有必要：PEFT + TRL / Unsloth |

---

## 9. 不必花时间的内容（对应用/Agent 工程师）

- **从头刷 PyTorch 源码、手推反向传播**：会用即可；模型是外脑不是你的产品。
- **CUDA / Triton 写算子**：除非做推理引擎内核优化，否则 ROI 极低。
- **追每个框架 API**：LangChain 版本差异大，学 `LangGraph 的核心状态机` 与 `Pydantic 结构化` 比跟笔记本式学习每条链稳定。
- **把 Jupyter notebook 直接搬去生产**：要落成模块、加测试、加日志、加超时。
- **同时上多个 Agent 框架 / 多 Agent 编排**：先跑通单 Agent 闭环再谈分工。

---

## 10. 和你的路线怎么接（Java 6 年 → AI 操控者）

| Java 世界的经验 | Python AI 侧对应 |
|---|---|
| Maven / Gradle + 多环境 | uv + pyproject.toml + lockfile |
| Spring Boot + Bean Validation | FastAPI + Pydantic |
| JUnit / Mockito | pytest + pytest-mock |
| SLF4J + Micrometer | 标准 logging + OpenTelemetry + Langfuse |
| Spring AI / LangChain4j | LangGraph / Pydantic AI / LlamaIndex（概念相通，实现更先发） |
| 线程池写异步 | asyncio + httpx + FastAPI async |
| Spring 处理超时、重试、熔断 | httpx timeout + tenacity + LiteLLM fallback（再套 08 的闸门） |

**12 周映射（对应 07 号笔记路线）**
- W1–2：uv + Python 工程 + pytest + Pydantic + httpx + FastAPI；把 `agents/agent.py` 改成真实模型版本，加每步日志与超时。
- W3–5：用官方 SDK 或 Pydantic AI / LangGraph 重写循环；把 3–5 个业务只读能力做成 MCP 工具；结构化输出替代正则解析。
- W6–8：加检索（pgvector/FAISS）+ RAGAS/DeepEval 的 30–50 条评估；跑基线 → 改上下文 → 出对比报告。
- W9–12：FastAPI + SSE 服务化；本地 vLLM（OpenAI 兼容）做离线模型；接 Langfuse；写操作「草稿 + 人审」；上线。

**给 Java 工程师的提醒**：Python 的动态类型不是缺点，用 `Pydantic + 类型注解 + pyright` 把它变成「有边界、有契约」的语言；生产代码里所有外部输入（模型输出、工具结果、网络返回）一律按不可信处理——和 08 号笔记要求一致。

---

## 11. 自检问题

1. 为什么 Python 在 AI 里赢的是生态而不是性能？哪些部分实际是 C++/Rust/CUDA 在跑？
2. `uv` 和 `pip + venv`、`conda` 各解决什么问题？什么时候用哪个？
3. 同一个业务代码，怎样做到在 OpenAI API、vLLM、在线模型之间切换而不改逻辑？
4. 什么时候该用 LangGraph 而不是直接调 SDK？LangGraph 的 checkpoint 解决什么问题？
5. 什么情况下优先 RAG 而不是微调？什么情况下 LoRA 是唯一选项？
6. RAG 的「解析→切分→embedding→检索→重排→生成」哪一步最常决定最终质量？
7. 为什么说「没有 eval 的 prompt 改版不算工程」？RAGAS 与 DeepEval 各测什么？
8. 如何把模型输出当不可信输入：JSON Schema、校验、重试、失败回退各怎么做？

## 相关笔记

- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：转型路线与 12 周计划
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：生产级代码闸门与 eval
- [09-database-catalog.md](../java/09-database-catalog.md)：pgvector 与向量数据库选型
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：KServe/GPU Operator/KubeRay 部署
- [12-network-research-map.md](../network/12-network-research-map.md)：推理集群网络、KV Cache 传输
