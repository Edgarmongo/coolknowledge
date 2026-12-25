# 《2026 奇点临界》12 条来源逐条事实核查清单

> 对象：`2026奇点临界-晓布研习社(1).pdf` 附录 P26（"证据、模型、与边界"）
> 核查日期：2026-12-20（网络检索，见各条 URL）
> 配套：文档分析见 [05-2026-singularity-pdf-analysis.md](05-2026-singularity-pdf-analysis.md)

## 判定口径

| 标记 | 含义 |
|---|---|
| ✅ 一致 | 在公开可访问的原始页面 / 摘要中找到对应内容，数字与口径一致 |
| ⚠️ 需修正 / 需限定 | 能找到来源，但标题、口径、范围有偏差，或原文附有重要限定语而文档未带 |
| ❓ 未核实 | 检索未找到足够证据（不等于错误，引用前需回溯原文） |
| — 非外部来源 | 思想史文献 / 自制内容，不适用"事实核查" |

## 总表

| # | 来源 | 文档所引内容 | 判定 | 一句话结论 |
|---|---|---|---|---|
| 01 | Epoch AI — Trends in AI（2026-10 更新） | 训练算力 5×/年、算力存量 3.4×/年、芯片性能/美元 1.49×/年、最大数据中心 1.1M H100e、Hyperion 3.7M | ✅ 一致（1 处时点差异） | 四项斜率全部对上；"最大数据中心"Epoch 现为 1.5M H100e |
| 02 | METR — Time Horizon 1.1（2026-01-29） | 长期趋势约 7 个月翻倍；2024 年以来约 89 天 | ✅ 一致 | 196 天 / 88.6 天，均为原文数字（两个不同拟合窗口） |
| 03 | METR — AI R&D-relevant model capabilities（2026-11-20） | TH1.1+TH2 综合时域约 3.6 个月翻倍；复合能力指数未见明显加速或减速 | ✅ 一致（需补限定） | 3.61 个月（95% CI 2.08–4.94）；MCI 无整体拐点，但原文自陈"不确定" |
| 04 | Kokotajlo 等 — AI 2027 | 条件性情景；SC→SAR→SIAR→ASI；非共识预测 | ✅ 一致 | 情景节点、中位约 1 年、2025-12 更新与原文一致 |
| 05 | Goldman Sachs — What Is AI Investment Crowding Out?（2026-08-11） | 2026 美国 AI 投资 ≈ $600B，≈GDP 2%，企业固定投资 10%+ | ✅ 一致（漏引限定） | 数字一致；原文结论是"对 GDP 拉动仅 0.1pp、挤出 ~$50bn、多为进口" |
| 06 | Davidson, Halperin, Houlden & Korinek — NBER WP 35155（2026） | 创新网络模型的"奇点"条件与自动化门槛 | ✅ 一致 | 作者、标题、结论一致（文档省略副标题） |
| 07 | Epoch AI — GATE 模型、芯片存量与数据中心追踪（2026） | 全面自动化下增长约 30%/年；2026.06 已售约 2,760 万颗 H100e；数据中心 13.3 GW | ✅ 基本一致（二手转述） | 三个数字均能找到出处；"30%/年"经中文二手转述，Epoch 自限定性 |
| 08 | Science — 2025 Breakthrough of the Year: LLMs aid scientific research（2025-12） | 列为年度"Breakthrough of the Year"；含 IMO 金牌、AlphaEvolve、AI co-scientist | ⚠️ **口径不符** | Science 2025 年度头奖是可再生能源；LLM 做科学是 9 项 runner-up 之一 |
| 09 | UC Berkeley / C&EN — New AI agent is 'a paradigm shift' for COF synthesis（2026-03） | 合成 COF-2000；基准材料结晶度 +350% | ✅ 一致 | C&EN 2026-03-09、JACS 2026 原文数字一致 |
| 10 | 澎湃新闻 / 21 世纪经济报道 — AI 自主科研与数学共同体讨论（2026） | Robin 研究流程；AlphaProof Nexus 与 AI4Math；2026-09 数学家联名声明"严重错位" | ✅ 基本一致（1 处拼写 + 1 处篇目未定位） | 澎湃稿、25 位菲尔兹奖得主 2026-09-11 声明均属实；"Robbin" 应为 "Robin" |
| 11 | 思想史来源 | Good (1965)、Vinge (1993)、Bostrom (2014) | — 均真实 | 三条文献均存在，作者/年份/标题正确 |
| 12 | 本片自制演示 | P06 阿姆达尔静态估算；曲线为示意 | — 已标注 | 复算默认值与极限值均自洽；声明与正文一致 |

**统计**：✅ 一致 / 基本一致 9 条（01–07、09、10）· ⚠️ 需修正 1 条（08）· — 非外部来源 2 条（11、12）· ❓ 完全未核实 0 条。

---

## 逐条核查

### 01 Epoch AI — Trends in AI（2026-10 更新）｜✅ 一致（1 处时点差异）

文档引："训练算力 5×/年（5.2 个月翻倍）；算力存量 3.4×/年；芯片性能/美元 1.49×/年；最大数据中心 1.1M H100e；Hyperion 计划 3.7M。epoch.ai/trends"

核查依据：https://epoch.ai/trends （2026-12-20 访问）
- Training compute **5×/year**，doubling **5.2 months**（since 2020，90% CI 4–6×）→ 一致
- Compute stock growth **3.4×/year**，doubling **6.8 months** → 一致
- Chip performance per dollar **1.49×/year**（+49%/yr，doubling 1.7 yr，since 2023）→ 一致
- Training cost **3.5×/year**（文档 P3）→ 一致
- Meta **Hyperion** expected "over 3× more computing capacity"，**3.7M H100e by January 2028** → 一致
- **⚠️ 时点差异**：页面一处仍写最大数据中心 **1.1M H100e**，另一快照（更新至 2026-12-14）已写 **1.5M H100e**（Colossus 2）。属 Epoch 数据刷新，不是错误；引用时注明 "截至 2026 年 X 月" 即可。
- **补充**：P3 的"2026 ≈ 2020 的 1.5 万倍"是 5^6 ≈ 15,625 的复利折算；Epoch 原文口径为 top-5 前沿模型 since 2020 ≈ **10,000×**。文档已在脚注标为"复利折算示意值"，可接受。

### 02 METR — Time Horizon 1.1（2026-01-29）｜✅ 一致

文档引："长周期时域翻倍约 7 个月；2024 年以来区间约 89 天。metr.org/blog/2026-01-29-time-horizon-1-1"

核查依据：METR Time Horizon 1.1（2026-01-29）及其多方转述
- 全序列（2019–2025）翻倍时间 **≈196 天（约 7 个月）** → 一致
- 仅 2024 年以后拟合 **88.6 天（约 89 天）** → 一致
- 背景：任务集由 170 → 228 项（+73 / −15 / 改 53），环境由 Vivaria 迁至 Inspect；Claude Opus 4.5 50% 时域 320 分钟、GPT-5 为 214 分钟
- **提示**：7 个月与 89 天是**两个不同拟合窗口**的结果（全期 vs 2024 起），不能读成"同一口径从 7 个月加速到 3 个月"。附录的概括本身没错，正文使用时要避免这种误读。

### 03 METR — AI R&D-relevant model capabilities…（2026-11-20）｜✅ 一致（需补限定）

文档引："TH1.1 + TH2 综合基准时域约 3.6 个月翻倍；复合能力指数未见明显加速或减速。metr.org/blog/2026-11-20-q4-2026-capability-update"

核查依据：https://metr.org/blog/2026-11-20-q4-2026-capability-update/
- "On the combined suite of TH1.1 and TH2, time horizons are doubling roughly every **3.6 months**"；二手报道给出 **3.61 个月（95% CI 2.08–4.94）** → 一致
- "we do not see strong acceleration or deceleration in model ability over the public frontier… on MCI"（有不确定的个别开发商斜率变化）→ 与"未见明显加速或减速"一致
- **原文自带的限定（文档未带）**：
  - TH2 verifiable 子集单独拟合 **1.65 个月（95% CI 0.79–3.99）**
  - "we are unsure of the validity of these findings due to their sensitivity to methodological choices"
  - "public evidence is insufficient to rule out drastic AI R&D acceleration in the next couple of years"（既不能排除、也未被确认）
  - 朴素的时域外推 → 50% 时域在 **2027 年 7 月**触及 200 小时阈值（仅对该任务集外推）
- 结论：核心引用数字准确；演示稿主标题"每 3.6 个月翻一倍"语气强于原文。

### 04 Kokotajlo 等 — AI 2027: Summary & Takeoff Forecast（2025；2025-12 更新）｜✅ 一致

文档引："条件性情景：超级编程者 → 超级 AI 研究员 → 超智能研究员 → ASI，不是共识预测。ai-2027.com"

核查依据：https://ai-2027.com/summary 、/research/takeoff-forecast 、/research/timelines-forecast
- 情景节点：SC（2027.03）→ SAR → SIAR → ASI（2027 年底）→ 一致（P7 写 2027.08 / 2027.11 / 2027.12）
- Takeoff Forecast："median forecast … from the superhuman coder milestone to ASI is **~1 year**, with wide error margins" → 一致
- 页首注 "Summary **2025 Dec 31 update**: revamped timelines and takeoff model at aifuturesmodel.com"、免责声明（"relies substantially on intuitive judgment"）→ 与文档"2025-12 更新""这是情景，不是共识预测"一致
- P7 曲线的 4× / 25× / 250× / 2000× 与原文 summary 图的 AI R&D multiplier 标注一致。

### 05 Goldman Sachs — What Is AI Investment Crowding Out?（2026-08-11）｜✅ 一致（漏引限定）

文档引："2026 年美国 AI 投资约 6000 亿美元，接近 GDP 的 2%，占企业固定投资 10% 以上。goldmansachs.com"

核查依据：https://www.gspublishing.com/content/research/en/reports/2026/08/11/6b2c5efe-d675-4fa8-be17-f6fb52ab74d6.pdf （作者 Jessica Rindels、David Mericle 等）
- 原文："AI investment in the US will total **almost $600bn in 2026**, equivalent to **nearly 2% of US GDP**, and has amounted to **over 10% of business fixed investment** in recent quarters." → 一致（原文日期 2026-08-11，部分媒体按 08-10 报道）
- **⚠️ 需带上的限定**：报告主旨是"AI 的影子比多空双方想的都小"——直接拉动 GDP 增长**仅约 0.1pp**（调整统计口径后 0.3pp）；2026 年挤出效应约 **$50bn**；由于大部分设备为进口，不计入 GDP。文档仅取 $600B 作"物理底线"论据，容易被读成"投资额 = 国力"，建议补一句限定。

### 06 Davidson, Halperin, Houlden & Korinek — NBER WP 35155（2026）｜✅ 一致

文档引："创新网络模型中的'奇点'条件与自动化门槛：模型推演，依赖参数假设。nber.org · WP 35155"

核查依据：NBER Working Paper 35155；RePEc/EconPapers 条目
- 完整标题：*When Does Automating AI Research Produce Explosive Growth? **Feedback Loops in Innovation Networks***（文档省略副标题）
- 作者：Tom Davidson、Basil Halperin、Thomas Houlden、Anton Korinek → 一致
- 时间：NBER 页面标 **May 2026**（RePEc 记为 2026-04）→ 一致
- 摘要：带创新网络的半内生增长模型；给出增长变为超指数（"explosive"）的解析条件；校准到 AI 进展趋势的简单模拟中，**全面自动化软件研究 + 其他部门 5% 自动化 → 6 年内出现奇点**；若任务自动化足够快，瓶颈不推翻结论 → 与"奇点条件与自动化门槛、模型推演、依赖参数假设"一致。

### 07 Epoch AI — GATE 模型、AI 芯片存量与数据中心追踪（2026）｜✅ 基本一致（二手转述）

文档引："全面自动化下全球增长约 30%/年条件推演；2026.06 已售约 2,760 万颗 H100e；数据中心 13.3 GW。epoch.ai"

核查依据：Epoch AI "AI and explosive growth redux"（GATE 模型说明）；多家媒体引 Epoch 芯片销量与数据中心追踪
- **GATE 模型存在**：Growth and AI Transition Endogenous 模型；Epoch 自述"designed to provide high-level qualitative insights, **not** make precise quantitative predictions"
- "**全面自动化下全球增长约 30%/年**"：中文二手报道（36 氪等）称"Epoch AI 的 GATE 模型预测，一旦 AI 能够自动化全部任务，全球 GDP 增长率保守估计也将高达 30%"。Epoch 原文的相关表述更谨慎：默认模拟中 30% 任务自动化即可 >20% 增长，但 **>30% 的严格门槛需 50–70% 任务自动化**；并称默认预测的 2027 年 23%/年 "far too aggressive to be plausible"。→ 数字有出处，但属模型输出 + 二手转述，引用应写"GATE 模型条件推演"
- **27.6M H100e（截至 2026-06）** → 一致
- **13.3 GW**：截至 2026-09，Epoch 追踪 86 个 AI 设施，约 13.9M H100e、合计 **13.3 GW**（约占全球 AI 算力 44–46%）→ 一致
- 另：2026 年底存量约 46M H100e、2028 年底约 **140M H100e**（文档 P8 的 "1.4 亿颗"）→ 一致（属 Projection）

### 08 Science — 2025 Breakthrough of the Year: LLMs aid scientific research（2025-12）｜⚠️ 口径不符（建议修改）

文档引："LLM 在广泛科学领域展现博士级洞察；与 IMO 金牌、AlphaEvolve、AI co-scientist 并列入年度突破。science.org"

核查依据：Science 2025-12-18 刊（vol 390, issue 6779）目录；Science 官网 "Breakthrough of the Year" 专题；新华社/人民网/中科院转载
- **Science 2025 年度头号突破（Breakthrough of the Year）是"可再生能源增长势不可挡 / The unstoppable rise of renewable energy"**（正文起始 p.1208）
- **"Large language models do science" 是 9 项 runners-up（入围奖）之一**（p.1225）→ **文档把 runner-up 写成了 "Breakthrough of the Year"**，属于标题级口径错误
- 内容部分可核实：Science 的表述为 LLM 展现"博士水平的敏锐洞察力"；例子包括 Gemini 在 IMO 获金牌、GPT-5 在组合数论/图论取得进展、微调后的 Meta Llama 仅 15 次实验找到新反应最佳条件、Google "AI co-scientist" 快速筛出肝纤维化候选药物并在 2 天内复现细菌 DNA 寄生扩散研究
- **❓ 未核实**："AlphaEvolve" 未出现在检索到的中文摘要中（Science 原文 runner-up 正文可能提及，但本次检索未能确认）

### 09 UC Berkeley / C&EN — New AI agent is 'a paradigm shift' for COF synthesis（2026-03）｜✅ 一致

文档引："LLM 智能体自主优化实验，合成此前未知的 COF-2000；基准材料结晶度提升 350%。bidmap.berkeley.edu/news"

核查依据：https://bidmap.berkeley.edu/news/new-ai-agent-paradigm-shift-cof-synthesis （转发 C&EN 2026-03-09 文章）；JACS 原文 DOI 10.1021/jacs.5c23233
- 标题一致；出处为 UC Berkeley BIDMaP 官网转发 Chemical & Engineering News（2026-03-09）
- 论文：*Synthesis of Highly Crystalline Covalent Organic Frameworks Using Large Language Models*，J. Am. Chem. Soc. 2026, 148(9), 10094–10104（线上 2026-02-23）
- **COF-2000**：此前未报道的 β-ketoenamine 连接 COF → 一致
- **350%**：摘要原文 "a **350% increase** in crystallinity index (CI) relative to prior reports"，基准材料为 TpPa-SO3H → 一致
- **细节修正建议**：这是"ChatGPT 深度研究智能体 + 自动化合成平台 + 高通量 PXRD"的闭环（方法名 LFAST，周期从数月至数年压到不足一个月），属于半自主闭环而非端到端无人；"基准材料"应写明 TpPa-SO3H。

### 10 澎湃新闻 / 21 世纪经济报道 — AI 自主科研与数学共同体讨论（2026）｜✅ 基本一致

文档引："AI 系统 Robbin 的研究流程；AlphaProof Nexus 与 AI4Math；2026-09 数学家联名声明'严重错位'。thepaper.cn · 21jingji.com"

核查依据：澎湃新闻《AI 距离单独贡献一个诺奖级成果，还有多远》；中国新闻网/光明网/南方+ 2026-09 报道
- **Robin**：澎湃稿称该系统"完整实现了从假设生成到数据分析的全流程自动化"，自主发现并验证干性年龄相关性黄斑变性候选药物（提出增强 RPE 细胞吞噬功能策略，识别两种体外有效药物）→ 一致；**文档"Robbin"拼写有误，应为 "Robin"**
- **AlphaProof Nexus**：DeepMind 智能体，解决 9 个 Erdős 开放问题、证明 44 个 OEIS 猜想 → 一致
- **AI4Math**：北大董彬/刘若川团队，解决交换代数 Anderson 猜想，Lean 4 中完成约 19,000 行形式化验证 → 一致
- **2026-09 数学家联名声明**：2026-09-11，25 位菲尔兹奖得主（陶哲轩、邓煜、Peter Scholze 等）发表《人工智能在数学中的严重错位》(A Severe Misalignment of AI in Mathematics) → 一致（"严重错位"即该声明标题的通行中译）
- **❓ 未核实**：21 世纪经济报道的对应篇目未能定位（检索仅命中澎湃、中国新闻周刊、光明网、南方+ 等），引用时建议只保留澎湃链接或补上确切篇目。

### 11 思想史来源：Good (1965)、Vinge (1993)、Bostrom (2014)｜— 均真实

- I. J. Good, "Speculations Concerning the First Ultraintelligent Machine", *Advances in Computers*, vol. 6 (1965) → 真实；P5 引用句"第一台超智能机器，将是人类需要做出的最后一个发明"为原文名句（"the last invention that man need ever make"）
- V. Vinge, "The Coming Technological Singularity: How to Survive in the Post-Human Era", VISION-21 Symposium, NASA (1993) → 真实
- N. Bostrom, *Superintelligence: Paths, Dangers, Strategies*, Oxford University Press (2014) → 真实

### 12 本片自制演示｜— 已按规范标注

- 声明："第 06 页为阿姆达尔静态估算模型；各页曲线为示意，用于比较斜率与量级，不是任何机构的预测，也不构成投资或政策建议。"与正文脚注一致
- 复算校验（按页面公式 有效人力 = (1−f)+f·s；提速 = 1/((1−f)+f/s)；基线 6 个月翻倍）：
  - 默认 60% × 50× → 有效人力 0.4+30 = **30.4×**；提速 1/(0.4+0.012) = **2.43×**；翻倍 6 / 2.432 = **2.47 ≈ 2.5 个月** → 与页面一致
  - 滑块极限 99% × 1000× → 有效人力 0.01+9.9 = 9.91×；提速 1/(0.01+0.00099) = **90.8 ≈ 91×**；翻倍 6 / 90.8 ≈ **2.0 天** → 与页面一致
- 结论：该页自算自洽，且已声明为静态示意。注意其性质是"条件推演"而非"预测"。

---

## 建议修改清单（按优先级）

| 优先级 | 位置 | 现状 | 建议 |
|---|---|---|---|
| P0 | 附录 08 | 写成 "Science — 2025 Breakthrough of the Year: LLMs aid scientific research" | 改为 "Science 2025 年度十大突破（runner-up）：Large language models do science"；年度头奖是 "The unstoppable rise of renewable energy"（可再生能源增长势不可挡） |
| P1 | 附录 10 | "Robbin" | 改为 "Robin" |
| P1 | P4 标题/脚注 | "从约 7 个月进一步缩短至 3.6 个月" 易被读成同一把尺 | 补注：7.0 个月为 2019–2025 全期拟合；3.6 个月为 TH1.1+TH2 合并新基准的拟合，含基准变更效应 |
| P2 | 附录 01 | "最大数据中心 1.1M H100e" | 注明 "截至 2026 年 X 月"，Epoch 现值为 1.5M H100e |
| P2 | 附录 05 / 07 | 只取了大数字 | 补一句来源本身的限定：Goldman"对 GDP 直接拉动约 0.1pp、多为进口"；Epoch"GATE 为定性洞察、默认模拟过于激进" |
| P3 | 附录 09 | "基准材料"未点名 | 写明基准材料为 TpPa-SO3H，方法为 LFAST 闭环（智能体 + 自动化平台） |
| P3 | 附录 10 | 21 世纪经济报道篇目未定位 | 补确切篇名或删去该链接 |
