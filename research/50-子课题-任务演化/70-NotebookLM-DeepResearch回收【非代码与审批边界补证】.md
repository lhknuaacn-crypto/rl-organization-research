---
type: subtopic-synthesis
parent_issue: Q09
subtopic: Q09-B
created: 2026-12-06
source: NotebookLM Deep Research (Q09-B 任务演化研究, 39 sources)
status: audited
---

# 70-NotebookLM Deep Research 回收【非代码与审批边界补证】

[返回子课题卡](<00-子课题卡【任务演化：从流程外挂到RL闭环】.md>) · [60-对现有体系的启示](<60-对现有体系的启示【任务演化×本机Agent体系可执行映射】.md>) · [返回母课题问题卡](<../00-问题卡【材料已归档·因果未解】.md>)

> [!NOTE] 回收来源与审计原则
> 本笔记回收自 NotebookLM 笔记本 `Q09-B 任务演化研究`（共 39 个来源：1 份本地导入的 `Q09 核心研究与任务演化笔记` + 1 份 `Deep Research 报告：Paradigm Shift in Enterprise Task Automation (2025–2026)` + 37 条外部网页/论文引用，其中 `mindstudio.ai` 重复抓取 1 次）。
> 严格按母题 [30-纠偏与验收【不把分类当答案】](../30-纠偏与验收【不把分类当答案】.md) 执行**来源分层**：绝不把厂商内容营销/SEO 博客当成企业实证，所有二手转引数据均显式标明“待核原报告/原文”。

---

## 一、38 条新增外部来源的证据质量体检（去水留真）

NotebookLM Deep Research 擅长拼出宏观架构全景，但本次检索的 37 条外部网页中**超过一半（约 20+ 篇）为同质化厂商博客或 SEO 盘点**（如 7 篇重复复述 HITL 矩阵的博客、财务/集成/图谱产品软文）。按证据硬度和可验证性分为三档：

### A 档：高信号来源（一手工程实证 / 同行评审论文 / 一线工程师深度分析）

| 编号 | 来源与链接 | 证据级别 | 核心补证内容（仅录可核实事实/机制） |
|---|---|---|---|
| **N01** | Anthropic 审批疲劳与沙箱隔离（经 [Thuận Lương 2026-09 梳理](https://luonghongthuan.com/en/blog/anthropic-approval-fatigue-agent-guardrail-checklist) 转引 Anthropic 2026-05-25 / 03-25 / 2025-10-20 工程博文） | **二手转述（指向一手工程实证，待核 Anthropic 原文）** | 开发者对高频权限弹窗约 **93% 盲点批准**（审批疲劳令人工把关形同虚设）；改用 OS 级沙箱（Linux `bubblewrap` / macOS `Seatbelt`）后权限弹窗减少 **84%**；仅对 4 类高危不可逆动作（毁坏/外泄数据、降级安全基线、跨信任边界、绕过影响他人的评审）触发硬阻断或 `canUseTool` 暂停审批。 |
| **N02** | Margaret Mitchell, Avijit Ghosh (Hugging Face) & Samir Passi (Data & Society), Aug 2026 — [*AI Agents Push Humans Out of the Loop*](https://www.researchgate.net/publication/413631962_AI_Agents_Push_Humans_Out_of_the_Loop) (`arXiv:2608.23642`, 101 refs) | **学术立场论文（机制与反例论证）** | 论证当前 Agent 设计不仅妨碍有效人类监督，长期自动化依赖还会**主动导致监督者认知能力退化（skill atrophy）**，把人“挤出闭环”；主张把监督者的认知脚手架（cognitive scaffolding）与 Agent 能力同等设计。 |
| **N03** | Rainer Schmidt, Rainer Alt & Alfred Zimmermann, **HICSS 59 (2026)** — [*Agentic AI Readiness: A Process-Oriented Assessment Framework*](https://scholarspace.manoa.hawaii.edu/bitstreams/8610b05c-71c4-49e1-a8eb-c4a9d9abb968/download) | **同行评审论文 + 真实组织案例（德国大学 40+ 利益相关者、9 条流程）** | 从 5 个 BPM 维度评估就绪度，并显式度量**“流程债（process debt）”**——即书面制度流程与真实执行做法之间的脱节。直接印证本子课题：不带真实执行校验的书面文档/SOP 往往是噪声。 |
| **N04** | Aditi Kapildev Vatse — [*The Delegation Decision: A Product Manager's Framework for Deciding What to Hand to AI Agents*](https://pdfs.semanticscholar.org/ce0c/f257f68b64911aaf5a3899a0cc7d7896966c.pdf) | **应用框架论文 + 3 个匿名 Fortune 500 运营技术（OT）企业工作示例** | 提出 **ADAPT 五维委派决策尺**：Ambiguity Tolerance（模糊容忍度）、Decision Reversibility（决策可逆性）、Audit & Compliance Exposure（审计合规敞口）、Process Stability（流程稳定性）、Trust Threshold（信任阈值），用于划分“确定性脚本 vs 自主 Agent vs 人工执行”。 |
| **N05** | Birgitta Böckeler (Thoughtworks / Martin Fowler, 2026-04-02) — [*Harness engineering for coding agent users*](https://martinfowler.com/articles/harness-engineering.html) | **一线资深工程师深度综述** | 区分**前馈引导（feedforward guides：LSP/skill/MCP）**与**反馈传感器（feedback sensors：linter/静态分析/ArchUnit/critic）**；区分计算型检查与推理型检查；引用 **Ashby 必要多样性定律**——标准化代码库/业务拓扑以压缩搜索空间，才能显著提升 Agent 成功率。 |
| **N06** | [*The Last Human-Written Paper: Agent-Native Research Artifacts*](https://arxiv.org/html/2604.24658v2) (`arXiv:2604.24658v2`) | **预印本论文（含 RE-Bench 复现实验）** | 提出 **Ara Protocol**（`/logic`、`/src`、`/trace` 探索图 DAG、`/evidence`）及三段式验证（概念 → 实证 → 人工），展示如何将隐性试错路径沉淀为可溯源的探索图。 |

### B 档：架构参考来源（大厂/咨询框架，偏概念与工程原则，缺少公开对照实验）

- **Boomi / Databricks / LangChain / BCG (2026)**（[Boomi](https://boomi.com/blog/what-is-agent-harness-engineering/) / [Databricks](https://www.databricks.com/blog/ai-harness) / [LangChain](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) / [BCG](https://www.bcg.com/publications/2026/harness-engineering-scale-agentic-ai)）：提炼出企业 Harness 的 6 个功能组件、Governance OS 五层模型（Specs / Constitution / Control Panel / Context Hub / Quality Gates），以及两条可落地的工程纪律：
  1. **Permanent Failure Encoding（失败永久编码）**：每次真实故障必须固化为确定性中间件 hook、schema 约束或硬门禁，而不是改一句模糊 prompt；
  2. **Assumption Pruning（假设定期裁剪）**：每一条护栏都编码了对旧模型能力的假设，模型变强后必须定期清理冗余护栏，避免系统膨胀与性能退化。
- **John Cachat (Texas A&M, Jul 2026)** — [*Organizational RLHF with IPE*](https://www.researchgate.net/publication/410404898_Prepared_by_AI_Agent_Organizational_Reinforcement_Learning_System_RLHF_with_IPE)：将传统精益/流程卓越（SIPOC、因果图）映射到组织级 RL 四要素，但属于概念整合稿，缺乏企业上线后的真实对照组结果。
- **Celonis / DataHub / Atlan / Neo4j / MindStudio**：梳理了企业世界模型的三种架构与各自典型失败模式（向量：语义漂移/过时不敏感/检索幻觉/上下文塌缩；知识图谱：schema 脆弱/维护滞后/查询翻译空集误判；实时信号流：噪声放大/近因偏差/事件乱序），主张用 MCP 网关整合三者为混合上下文层。

### C 档：降权来源（厂商营销 / SEO 盘点 / 重复抓取，不可作为实证依据）

- **ChatFin 财务 RPA 对比博客**（[`chatfin.ai`](https://chatfin.ai/blog/ai-powered-ai-agents-vs-rpa-finance-cfo-comparison-2026/)）：典型卖方视角对比文；唯一有参考价值的指标是转引 **Forrester (2025)** 称“中型企业财务团队平均 **35% 的 RPA 项目成本花在维护上**”（标为`二手引用，待核 Forrester 原报告`）。
- **7 篇高度雷同的 HITL 博客**（`mitacore`、`vdf.ai`、`squirro`、`heym.run`、`promptessor`、`munderdiffl.in`、`pickaxe.co`）：均停留在“风险 × 可逆性矩阵 + 审批界面设计建议”，缺少真实误批率与故障复盘；其中 `mitacore` 与 `promptessor` 给出的**五要素审批包**（单行摘要 / 可直接编辑的完整载荷 / 来源证据回链 / 显式不确定性披露 / 批准·编辑批准·结构化拒批三选一）及**延迟审批后的状态重校验（state re-validation）**可作工程设计参考（归类为`待检验设计`）。
- **重复与术语表噪音**：`mindstudio.ai` 被重复抓取两次；`Dawiso`、`Opsera`、`QbitNeural`、`Forage.ai`、`SimplAI`、`WUF.AI`、`Graphwise` 等多为科普/产品页。

---

## 二、对照母题 15 问：本轮到底补上了什么，什么依然空着？

衔接 [60-对现有体系的启示](<60-对现有体系的启示【任务演化×本机Agent体系可执行映射】.md>) 的 15 问逐条审计结果，本轮 Deep Research 的真实增量如下：

| 对应问题 | 本轮变化 | 补上了什么（机制 / 指标 / 反例） | 仍然缺什么 |
|---|---|---|---|
| **P1-03 人类监督与审批不退化** / **P2-02 执行与风控拆权** | **显著补强** | 补上了 **Anthropic 93% 盲点审批 / 沙箱降 84% 弹窗**（待核原文）与 **Mitchell 等 (2026) 认知退化（skill atrophy）论文**；补上了非代码五要素审批包 + 延迟执行状态重校验。 | 仍缺非代码业务部门（财务/客服/法务）上线该审批流后的真实误放行率与人工耗时前后对比。 |
| **P1-04 确定性边界（脚本 vs Agent）** | **中度补强** | 补上了 **ADAPT 五维委派框架**（3 个 Fortune 500 OT 工作示例）与 **混合架构范式**（Agent 吞非结构化与异常 → 输出经校验结构化载荷 → 交给确定性脚本执行）。 | 仍缺不同业务线“AI 改造后回滚回确定性脚本”的一手失败案例与维护成本账。 |
| **P0-01 / P1-01 隐性判断沉淀与验证** | **机制细化** | 补上了 **HICSS 2026“流程债（process debt）”实证**（40+ 人、9 条流程）、**Permanent Failure Encoding**、**Assumption Pruning** 与 **Ashby 定律**。 | 仍缺跨季度追踪：把隐性判断写成 skill/hook 后，任务返工率与 token 成本的真实变化曲线。 |
| **P0-03 / P1-02 组织上下文与记忆边界** | **失败模式补齐** | 补齐向量 / 图谱 / 信号流三类记忆的典型失败模式（语义漂移、过时不敏感、schema 脆弱、查询空集误判、事件乱序）。 | 仍缺真实企业多 Agent 共享世界模型的规模上线实证（目前仍以厂商方案叙事为主）。 |
| **P0-02 规模上限与跨部门协同** | **几乎未补** | 无真实跨部门多 Agent 长期运行实证。 | 缺组织规模/复杂度上升后的协同失效拐点与真实复盘。 |
| **P0-04 卡在 L1/L2 的原因** / **P2-01 权力、预算与组织摩擦** | **完全空白** | 本轮报告纯工程视角，几乎未触及预算归属、中层抵制、责任兜底、KPI 冲突。 | **最硬缺口**：为什么工具可用但组织推不动？谁为 Agent 犯错背锅？ |
| **P0-05 相对传统方法的净增量** | **极弱补强** | 仅得一条二手转引（Forrester 2025：35% RPA 维护成本）。 | 缺“传统流程再造/RPA vs Agentic 改造”的同口径对照数据（总成本、周期、错误率）。 |

---

## 三、对 HY 现有体系（8 组件）的 3 条增量可执行动作

不重复 [60-对现有体系的启示](<60-对现有体系的启示【任务演化×本机Agent体系可执行映射】.md>) 已有清单，仅提炼本轮新增、可立即落地的 3 条动作：

1. **用沙箱边界替代高频弹窗（直击 Antigravity 默认用法 / 任务管家 / Broadcast）**
   - 吸收 Anthropic 93% 盲点审批教训：只读检索、本地草稿、沙箱内分析默认自动执行并留痕；仅在 **4 类不可逆高危动作**（对外发布 Broadcast、跨库/生产写入、删除文件、外发消息）触发暂停审批。
   - 审批交互升级为简化版五要素卡片：**单行动作摘要 + 可直接修改的正文/载荷 + 依据链接 + 不确定性提示 + 拒绝原因回写**（拒批原因直接沉淀到对应 skill/规则）。
2. **建立“失败永久编码 + 假设定期裁剪”双节奏（直击 X雷达 / 南添 / 任务管家）**
   - 遇到真实运行故障（抓取失效、格式偏移、误报、重复入库）时，优先补一条**确定性前置/后置校验脚本或 schema 门禁**（Permanent Failure Encoding），而不是只在 prompt 里多写一句“请务必注意”。
   - 每次底层模型跨代升级后，定期清理一次旧的冗余兜底规则（Assumption Pruning），防止护栏过重拖慢执行。
3. **给 Vault 第二大脑加“流程债与过时性体检”（直击 Vault 第二大脑）**
   - 吸收 HICSS 2026“流程债”与向量世界模型“过时不敏感”教训：把 Vault 里的 SOP/规范笔记区分**生效状态与最后核验日期**，抽查书面约定与 Agent 真实执行轨迹之间的偏差，避免过期笔记持续污染上下文。

---

## 四、给下一轮定向检索（Grokbot / 人工补证）的精准靶点

本轮 NotebookLM Deep Research 已经把**工程架构、Harness 组件、审批疲劳、世界模型分类**搜得足够饱和，**不要再重复搜通用 Harness / HITL 科普**。后续只需把火力集中到本轮完全漏掉的两个硬缺口：
1. **非代码场景的真实生产翻车与回滚账本**（财务/客服/运营/采购 Agent 上线后因何失败、维护成本多少、退回脚本的边界在哪）；
2. **组织政治与权责摩擦（`P0-04 / P2-01`）**（预算谁出、出事谁背锅、中层阻力与激励重构的真实一线复盘）。

---

## 五、第二轮回收（组织政治阻力与责任边界，2026-12-06 去水审计）

> **来源**：基于 NotebookLM `Q09-B 任务演化研究`（扩展至 118 个来源后）生成的《企事业自主 AI Agent 部署的实证失败案例与组织政治阻力研究报告》（本地下载副本：`~/Downloads/企事业自主 AI Agent 部署的实证失败案例与组织政治阻力研究报告.md`）。

### 1. 证据标签纠偏（反注水声明）

原报告将大量**二手转引、第三方聚合博客及自引综合报告**统统标成“一手实证”。按 [30-纠偏与验收](../30-纠偏与验收【不把分类当答案】.md) 强制降级与纠偏如下：
1. **自引当一手（降级）**：Uber（4 个月耗尽全年 Token 预算）、Salesforce（3 亿美元 Anthropic 账单）、微软/Meta 管控动作、亚马逊员工死循环刷 AI 采纳率、前端客服追 75%+ 拦截率伤及后端——原稿出处仅指向 NotebookLM 自己的《困局、实证翻车与组织政治阻尼研究报告》，均降级为 **AI 综述转述线索（待核原始报道/财报/当事方原帖）**。
2. **聚合博客当一手（降级）**：MIT NANDA（95% 试点无 P&L 影响）、McKinsey（88% 使用 / 39% 正 EBIT / 6% 超 5% EBIT）、BCG AI Radar（26%）经由 *Alice Labs* 博客转引，Dataiku/Harris Poll（5% / 92%）经由治理博客转引，均降级为 **二手转引（待核原报告全文与抽样口径）**。
3. **与已入库一手冲突（直接剔除）**：原稿引二手博客称 Klarna 在 2025 年 5 月对客服 AI 策略“进行了调整与反转”；与已入库的 [C06](<80-案例拆解-Klarna-AlwaysHuman与工单外置质量信号.md>) 直接核过的 CEO `@klarnaseb` 一手 X 帖（`not reversing course`，继续投 AI 同时把降本红利用于 `Always human` 双轨）冲突，**以 C06 一手为准，不采用该二手表述**。

### 2. 去水后的 4 块真实增量（按重校后证据层级归档）

| 补证板块 | 重校后证据层级 | 真实增量（机制 / 判例 / 调研线索） | 对应母题 |
|---|---|---|---|
| **司法与责权铁锚** | 已知公开判例（二手综述转引）+ 学术论文分析 | ① **加拿大航空客服幻觉退费案**（*Moffatt v. Air Canada*, `2024 BCCRT 149`）：法庭驳回“Agent 属于独立法律实体”抗辩，认定企业须为 Agent 幻觉承诺担责赔付；② **欧盟法院 `CJEU CK 2025`**：裁定商业秘密不能豁免自动化决策的逻辑解释义务；③ **Tanudjaja / Rauba (2026) 论文**：跨部门 API 调用使责任在“业务主管（委托人）—Agent（代理人）—开发者”链条中被稀释，法务与中层因此拒绝为无法解释的终审指令签字背锅。 | **`P2-01` 责权归属（强机制）** |
| **中层「虚假合规」内耗机制** | 学术框架综述（Neu-Ulm / ADO）+ 心理/管理分析（Synottic） | Agent 决策权侵入中层职业角色身份认同（Professional Role Identity Threat）；面对高层强推指标时，中层不公开反对，而是采取**「虚假合规（Fake Compliance）」**：表面维持 Agent 调用率满足 KPI，私下强迫基层对全部产出做人工重审或双轨并行——结果**既付算力成本、又叠加人工审核工时**（机制极有价值；**仍缺单企业实测工时账本**）。 | **`P2-01` + `P1-03`（重要机制假说）** |
| **预算错配与跨部门 KPI 割裂** | 厂商联合调研（Omdia × HCLTech 2026，467 家企业）+ 待核 AI 转述线索 | ① **Omdia × HCLTech 2026（467 家大中型企业）**：**40%** 因 IT 与业务目标/评估标准割裂致项目停滞；**76%** 因 Responsible AI 不成熟与安全合规延迟部署（22% 频繁 / 54% 有时）；② 传统确定性 IT 预算难以匹配动态边际 Token 消耗，且把 Token/采纳率直接入 KPI 会触发**古德哈特定律**（Uber/Salesforce/Meta/Amazon 线索待核原文）；③ 局部最优化冲突：前端客服追求 75%+ 拦截率降工时，后端法务与品牌承受诉讼与退订净亏损（推理机制）。 | **`P2-01` + `P0-04`（调研线索 + 机制）** |
| **采购/供应链事务闭环** | 学术论文（*Delegated AI Requires Transaction Closure*） | 跨供应商采购/下单 Agent 瘫痪的工程根因在于缺少 **`typed mandates`（类型化授权指令）**、可逆承诺生命周期、**`Linked Receipts`（关联支付/状态回执）**与异常撤销机制，否则接口波动或价格漂移即导致重复下单或对账中断——与 C06/C07「外置完成态」高度同构。 | **`P1-04` + `P0-01`（非代码机制补强）** |

### 3. 待核原报告的宏观调研线索（未核全文前不作定论）

以下数字在本轮均来自二手转引或聚合文章，按 `30-纠偏与验收` 仅作待核线索登记，不作为已核验定量依据：
- MIT NANDA (2025) 称约 **95%** GenAI 试点无显著 P&L 影响；McKinsey (2026) 称 **88%** 使用 / **39%** 正 EBIT / **6%** 超 5% EBIT；McKinsey 对 **10,018** 名领导者调查称 **86%** 感觉未准备好、仅 **14%** 能清晰推动架构调整；BCG AI Radar（1,800+ 高管）称仅 **26%** 报告规模化价值；Gartner 预测至 2027 年底超 **40%** Agentic AI 项目将被取消；Dataiku/Harris Poll（800+ 数据领袖）称仅 **5%** 确认 100% 可追溯、**92%** CIO 曾被要求为无法解释的决策辩护；Stanford Digital Economy Lab 称高绩效企业 **65%**（vs 普通企业 **23%**）有明确 HITL 与异常升级机制；埃森哲口径称变更管理与技术预算比宜达 **9:1**（24–48 个月）。*(注：MyCity 与 DPD 仍来自《Six agentic AI failure cases》综述，属公开媒体已知案例二次梳理。)*

### 4. 对「缺口 3」的最终判定

- **`P2-01` 机制图谱已补齐，但一手实证仍欠火候**：本轮首次拼出了「责任稀释 + 司法问责倒逼 + 中层虚假合规 + 40% IT/业务目标割裂」的组织政治阻尼链条，但主要停留在**调研与机制分析**层级，缺少单企业多周期预算与工时对账本。
- **缺口 3（跨部门共享规则/记忆集体学错后的组织级强制撤回 rollback 一手复盘）**：**依然明确为空**。本轮未提供任何企业把学歪的跨部门共享规则/知识库强行撤回（rollback）的完整一线过程复盘。
