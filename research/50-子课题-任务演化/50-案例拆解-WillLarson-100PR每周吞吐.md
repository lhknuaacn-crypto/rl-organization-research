---
title: 案例拆解 C05｜Will Larson：一周 100+ 生产 PR 与吞吐瓶颈模型
issue_id: Q09-B-C05
parent: Q09-B
source_url: https://x.com/Lethain/status/2124590238031094043
author: Will Larson (@Lethain)
published: 2026-11-22
deep_dive: 2026-12-06
evidence_tier: 金融科技公司工程负责人多月改造的一手吞吐复盘（有具体数字与瓶颈序列；非跨公司随机对照）
created: 2026-12-06
updated: 2026-12-06
tags: [任务演化, Harness, 吞吐, Verification, 案例拆解, L4]
---

# 案例拆解 C05｜Will Larson（Imprint）：100+ PR/周

> **来源**：Will Larson（Imprint CTO；《An Elegant Puzzle》等作者）。
> - X 帖（**2026-11-23 03:46 北京时间**）：`https://x.com/Lethain/status/2124590238031094043`
> - 长文：`https://lethain.com/passing-100-prs-in-a-week/`（Published 2026-11-22）
> - 验证模式：`https://lethain.com/adopting-verification-pattern/`（2026-10-30）
> - small-change：`https://lethain.com/small-changes/`

[返回任务演化子课题卡](<00-子课题卡【任务演化：从流程外挂到RL闭环】.md>)

---

## 一、任务/系统怎么被拆开：逐个打通吞吐模型

**可核实指标**（长文原述）：

- 日历周约 **115** 个合入生产的 PR（~50% 开发时间，但工时不短）。
- 任选最高 7 日窗口峰值 **170** 合入；其中 **17** 个偏 UX/精细的在笔记本 harness，**153** 个在内部云 harness **`fleet`**；约 150 个真生产持续部署（未必 release），约 20 个是 skills/内部工具。
- 语境：六年历史的金融科技，可靠性/安全/收入关键路径都重；**不是**从零 AI-native 公司。

**心智模型**：仍是经典软件开发环，只是每环有了新优化手段。从 5–10 → 20 → 40 → 80–100 PR/周，每次卡在模型的不同位置。

**瓶颈序列（2026 全年）**：

1. CI/CD 与 feature flag 现代化（部署/发布解耦）
2. 知识库 **context poison** 清理；能进仓的配置尽量进仓（如 terraform）；Notion 去错误文档；后来还有 loop 按代码变更更新过期文档
3. 全公司迁 **Linear**，统一结构化 issue（含 UX/Slack/agents 入口）
4. 笔记本本地多 agent 不够 → 云 harness **`fleet`**（关盖仍跑、事件触发、默认 MCP、并发）
5. 内部统一 MCP：agent 可提案，**按角色人工批准**，降低 IT 负担与权限烟囱
6. 审批变慢 → `small-change` + 云 harness 单人审批；约一半变更走快速路径——但发现真瓶颈常是 **PR 质量不够可批**
7. 采用 **poteto pstack 验证模式**：每 PR 必须有 `verifications/{pr}.md`（做了什么、**没法验证什么**）；draft→ready 门禁；日常 `/maintain-verification-skill`；后来还上形式化验证。作者称自己主要审验证文件再决定是否深读 diff
8. 简单活耗尽 → 用 loops / software-factory / 安全扫描与错误日志 / harness `distress` 工具持续产生活
9. 编排过载 → 每日 1–2 次 `/my-open-work` skill 分诊
10. 下一前沿：加速 **hard work**、提高验证覆盖、减少编排中的人工

明确反对口号：**CI/CD 已死 / Code review 已死**——在他们这类高正确性软件上证据不足。并强调 **merged PR/周不是答案，只是提问的数字**。

验证模式文补充：验证文件 ≈ 引导 harness 的 chain-of-thought；同时产出“哪里验不动”的路线图。各主域每天醒来常有 **4–6** 个待审 PR 来自该环。Explore（抬天花板）vs Exploit（抬地板）张力仍在；他把错误重复指引叫 **context poison**。

---

## 二、反直觉结论

- **银弹不存在**：一年是十个瓶颈串烧；云 harness 只是其中一环。
- **“审批慢”常是误诊**：先把 PR 变成可验证、可批的工件。
- **个人 loop 烟囱有上限**：必须上事件驱动的云编排，才接近组织闭环。
- **与 poteto 互证**：验证文件与形式化验证从个人 skill 长成公司地板（L3→L4 蒸馏样本）。

阶段：**L4**（云 harness、内部 MCP 审批角色、验证门禁、文档园丁 loop、结构化 issue 连成系统）。

---

## 三、对 HY 体系启示

- **不要用 PR 数当人生 KPI**；可借模型盘自己的瓶颈：Vault 毒上下文？issue 是否结构化？执行是否只能开盖电脑？有无验证工件？
- **南添/剑/13F**：优先做“验证文件”文化——每次 Agent 交付附带「已验证 / 未能验证」清单，再决定是否深读。
- **fleet 对照**：Antigravity/本地长任务受额度与关盖限制；真正 L4 需要事件触发的云侧或至少盘外状态机（对接 Addy long-running）。
- **context poison**：与 Casado memory 问题、poteto 文本 liability 同一家族——园丁 Routine 是组织学习的维护成本，不是可选项。
- **边界**：金融级正确性约束下，他们拒绝废除 CI/评审；HY 的交易与对外发布同理。

---

## 四、一手来源

- X：`https://x.com/Lethain/status/2124590238031094043`
- 长文：`https://lethain.com/passing-100-prs-in-a-week/`
- 验证模式：`https://lethain.com/adopting-verification-pattern/`
- small-change：`https://lethain.com/small-changes/`
