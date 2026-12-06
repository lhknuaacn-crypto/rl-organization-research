---
title: 案例拆解 C02｜Addy Osmani：Loop Engineering × Agent Harness
issue_id: Q09-B-C02
parent: Q09-B
source_url: https://x.com/addyosmani/status/2064127981161959567
author: Addy Osmani (@addyosmani)
published: 2026-06-08
deep_dive: 2026-12-06
evidence_tier: 一线工程方法论长文（Anthropic Claude Code 侧实践者；非单一企业多周期对照试验）
created: 2026-12-06
updated: 2026-12-06
tags: [任务演化, Loop, Harness, 案例拆解, L3]
---

# 案例拆解 C02｜Addy Osmani：Loop Engineering × Agent Harness

> **来源**：Addy Osmani（Claude Code @ Anthropic）X 长文《Loop Engineering.》（**2026-06-09 07:30 北京时间**）及前序《Agent Harness Engineering》（约 2026-05-10）、后续《Long-running Agents》（约 2026-04-28 博客日期以站点为准）。
> - Loop 原帖：`https://x.com/addyosmani/status/2064127981161959567`
> - Harness 原帖：`https://x.com/addyosmani/status/2053231239721885918`
> - 博客：`https://addyosmani.com/blog/agent-harness-engineering/` · `https://addyosmani.com/blog/long-running-agents/`

[返回任务演化子课题卡](<00-子课题卡【任务演化：从流程外挂到RL闭环】.md>)

---

## 一、任务怎么被拆开：Harness 一层，Loop 再上一层

**定义链**：

- **Agent = Model + Harness**（Viv Trivedy 一句；Addy 全篇沿用）。Harness = prompts/skills、工具与 MCP、沙箱、子代理、hooks、观测与恢复路径——凡不是模型权重的，都是 harness。
- **Loop engineering** 坐在 harness **上一层**：你不再逐轮 prompt，而是设计一个会自己发现工作、分发、验收、记账、再决定下一步的系统。引用 @steipete：「设计会 prompt 你的 agents 的 loops」；@bcherny：「我的工作是写 loops」。

**Loop 的五块积木 + 盘外记忆**：

1. **Automations / 心跳**：定时发现与分诊（Codex Automations；Claude `/loop`、cron、hooks、GitHub Actions）。
2. **Worktrees**：并行 agent 隔离，避免互踩文件。
3. **Skills**：项目知识外置，避免每轮金鱼重学；意图债务（intent debt）用 skill 偿还。
4. **Plugins / Connectors（MCP）**：接到 issue tracker、DB、Slack，使 loop 能真正行动。
5. **Sub-agents**：写作者与检查者拆开；`/goal` 用另一小模型判定是否达成停止条件。
6. **Memory on disk**：markdown / Linear 等会话外状态——「模型会忘，仓库不会忘」。

典型一日形：晨间 automation 扫 CI/issue/commits → 写入状态板 → 每项开 worktree → 实现子代理 + 评审子代理 → connectors 开 PR/改票 → 不能处理的进 triage inbox。

---

## 二、反直觉结论

- **工具争论降级**：Codex 与 Claude Code 能力形状趋同；真正产品是 **loop 设计**，不是选哪家聊天框。
- **Loop 越顺，三种风险越尖**：① 验证仍归你（“done”是主张不是证明）；② **comprehension debt**（理解腐烂）加速；③ **cognitive surrender**（舒服地放弃判断）。同一套 loop，懂行的人用来加速，不懂的人用来逃避理解。
- **Ratchet（棘轮）**：每次失败都固化成规则/hook；好的 AGENTS.md 每条应对应一次历史翻车，而不是风格指南。
- **Token 成本与质量**：长文开篇即警告 usage 模式差异极大；无验证的全自动会螺旋向下。
- **Long-running**：跨会话靠盘外状态与结构化 handoff；人的新稀缺技能是写出“能扛住自治执行一天”的规格。

阶段：**L3**（目标递归闭环）。若团队把 harness/eval/审批编入编制与 KPI，开始触碰 **L4**。

---

## 三、对 HY 体系启示

- **任务管家**：从“一次会话派活”升级为“写 loop”——发现源（雷达/邮件）→ 分诊 → 执行 Agent → 验收信号 → 状态回写 Vault。
- **Vault**：就是 Addy 说的 disk memory；但要有 compaction/园丁，否则变 context poison（对接 Casado / Lethain）。
- **剑·南添**：maker/checker 拆权可直接搬——生成周报/交易建议的 Agent 与评分/风控 Agent 不得共用同一上下文自称“已完成”。
- **Antigravity**：把精力投在 harness（skills、hooks、测试）而非换模型；失败一次就工程化永久修复，对齐 Addy 的 ratchet。
- **边界**：无客观停止条件的 `/goal` 等于空转烧额度；与 Casado「定时任务不耐用、reward hacking」对照阅读。

---

## 四、一手来源

- Loop Engineering：`https://x.com/addyosmani/status/2064127981161959567`
- Agent Harness Engineering：`https://x.com/addyosmani/status/2053231239721885918` · `https://addyosmani.com/blog/agent-harness-engineering/`
- Long-running Agents：`https://addyosmani.com/blog/long-running-agents/`
