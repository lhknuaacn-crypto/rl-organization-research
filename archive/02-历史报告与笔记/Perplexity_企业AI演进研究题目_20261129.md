# 企业 AI 演进：给 Perplexity 的研究题目

准备日期：2026-11-29。以下正文可直接复制到研究工具。请把它作为待检验假说，不要只寻找支持证据。

---

请深度研究：企业级 AI 任务、主子 Agent、AI 基础设施、人的判断负荷与企业组织，将如何共同演进？

## 起点与核心假说

当前，创建订单、查询月结问题等任务可以通过 MCP/API 和工作流完成。更复杂的任务可能需要业务语义、知识图谱、规划和推理。再往后，任务可能从回答问题，发展到关闭业务案例、跨时间管理目标，以及改进完成目标的策略。

待检验的演进链：**明确动作 → 情境解释 → 案例闭环 → 持续目标管理 → 可验证的策略学习 → 组织分工调整。**

请特别挑战这条链：这些能力是否必须依次出现？哪些可以跳过？知识图谱是否必要？多 Agent 是否真的优于单 Agent 与确定性流程？哪些企业不需要自行训练模型？

## 必须回答的七组问题

1. **任务如何改变？** 查找真实上线案例，区分工具调用、预定义工作流、长时 Agent、多 Agent、持续学习系统。写明客户、业务边界、上线时间、实际人工参与、效果定义和证据来源。不要把演示、路线图或供应商宣传当作独立效果证明。
2. **主子 Agent 如何分工？** 以财务月结为贯穿案例，解释主 Agent 如何定义目标、分解依赖、分配权限和预算、维护状态、重规划、验收和升级。说明子 Agent 的委派契约、证据返回、停止条件，以及独立验证为什么不能只是“另一个模型表示同意”。区分已实现机制与架构建议。
3. **基础设施缺什么？** 覆盖业务语义、事件与状态、持久执行、异步等待、幂等、身份和权限、职责分离、审计、失败恢复、正式更正、评测与学习发布。分别说明 MCP、知识图谱、Agent 通信协议能解决什么、不能解决什么。
4. **为什么人可能更累？** 追溯“麦肯锡某 MD 说人被蒸馏，AI 产出太快让人不断判断而疲劳”的人物、原话、日期、采访或文章和上下文。找不到就明确未核实，不要用类似文章冒充出处。审视工作强化、brain fry、监督负荷、判断力培养的研究设计，并寻找 AI 减轻负担、帮助新人学习的反证。
5. **强化学习公司是什么意思？** 查找“未来能存活的公司都是强化学习公司”的可靠原始出处。严格区分组织学习、记忆更新、流程优化、统计或因果学习、监督微调、bandit 与模型强化学习。分析延迟奖励、混杂与归因、选择偏差、奖励投机、仿真偏差、安全探索和经济性。什么情况下不应该用 RL？
6. **企业会变成什么？** 分析决策权、责任、管理跨度、专业部门、端到端结果负责人、专家贡献和新人培养如何变化。讨论 AI 同时降低内部协调与外部交易成本后，企业变大或变小的相反机制，不做单方向断言。
7. **如何检验未来？** 提出最可能、最危险、最乐观三种情景，各列前提、阻碍、领先指标和证伪条件。提出一个有限业务域的试验设计，衡量每个已验证结果的总成本、人的有效判断时间、返工、控制违规和尾部损失，而非 token 或任务产量。

## 研究与交付要求

- 检索截至实际研究日的材料，逐项记录发布日期与访问日期。
- 优先原始论文、规范、官方工程文档、客户披露、原始采访；供应商自述与独立证据分开。
- 关键来源读取全文。无法读取时明确标记，不把搜索摘要包装成已核验全文。
- 重要结论标记：**原文直接支持／跨来源推论／未来假说**。
- 提供至少五条最强反证，标明哪个结论会因此被削弱或推翻。
- 不使用无法追溯的统计，不强行指定两句转述的发言人，不给出无依据的确定时间表。
- 输出：两页执行摘要、任务与基础设施演进矩阵、主子 Agent 分工表、证据表、三种情景、研究缺口与专家访谈问题。

## 优先核查入口

这些是前一轮检索找到的候选来源，不代表已经全文核验，也不是要求只使用这些材料。

- [McKinsey：The judgment bottleneck](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/the-judgment-bottleneck-balancing-ai-and-human-speeds-in-strategy)
- [HBR：AI Doesn’t Reduce Work—It Intensifies It](https://hbr.org/2026/02/ai-doesnt-reduce-work-it-intensifies-it)
- [HBR：When Using AI Leads to “Brain Fry”](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry)
- [QJE：Generative AI at Work](https://academic.oup.com/qje/article/140/2/889/7990658)
- [Anthropic：Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [Anthropic：Multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- [Anthropic：Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [LangGraph：Durable execution](https://langchain-ai.github.io/langgraph/concepts/durable_execution/)
- [SAP：Financial Closing Assistant](https://www.sap.com/use-cases/joule-assistant/financial-closing-ai)
- [Measuring Agents in Production](https://arxiv.org/abs/2512.04123)
- [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296)
- [Silver 与 Sutton：Welcome to the Era of Experience](https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf)
