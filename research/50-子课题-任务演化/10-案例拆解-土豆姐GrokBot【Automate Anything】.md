---
title: 案例拆解 C01｜土豆姐（@poteto）：Automate Anything with Grok Bot & pstack
issue_id: Q09-B-C01
parent: Q09-B
source_url: https://x.com/poteto/status/2123159537016533493
author: Lauren Tan (@poteto)
published: 2026-11-18
deep_dive: 2026-12-06
evidence_tier: 一线工程实践与方法论总结（个人/团队场景，非企业级多周期随机试验）
created: 2026-12-06
updated: 2026-12-06
tags: [任务演化, 任务自动化, GrokBot, pstack, 案例拆解, L3]
---

# 案例拆解 C01｜Lauren Tan（`@poteto`）：Automate Anything with Grok Bot & pstack

> **来源与背景**：Lauren Tan（社区称“土豆姐”，React Core / 曾任职 Netflix、Cursor；现 Grok Bot @ SpaceXSI；`pstack` 作者）于 **2026-11-19 05:00（北京时间）** 发布 X 帖与配套长文《Automate Anything with Grok Bot》。
> - 原帖：`https://x.com/poteto/status/2123159537016533493`
> - 深挖补充（同作者一手）：`Coding is Dead, Long Live Engineering`（2026-01-24）、`/correct` skill（2026-11-19）、非结构化文本 liability + 审计 Prompt（2026-12-04）、samwise 代码园丁 Bot（2026-12-06）、开源 `pstack`（cursor/plugins）。

[返回任务演化子课题卡](<00-子课题卡【任务演化：从流程外挂到RL闭环】.md>) · [返回 Q09 母课题卡](<../00-问题卡【材料已归档·因果未解】.md>)

---

## 一、任务怎么被拆开：Goal → 隐性判断 → 反馈 → 触发

长文把自动化拆成 **Goal + Process**，并明确警告：**常见错误是把过程当成目标**（填表、发邮件只是步骤，不是终点）。可操作机制如下：

1. **Goal 优先**：终点要对齐增收或降本等业务结果；允许 Bot 反向采访，一次一问，直到“什么叫成功交付”对齐。
2. **Process 倾倒但不锁死**：语音 Brain Dump（步骤、App、核对方式、信息源、反馈来源）；要求 Bot **先复述、再动手**。
3. **Tacit Judgment 显性化**：冲突时信哪份数据、什么叫真正 Done、哪些情况要留缓冲——用真实正反例教，而不是写抽象原则。
4. **Feedback Signals**：让 Bot 自己读邮件/评价/业务日志，提出流程改进；越“数据化”越好；跨系统用稳定 ID 串联。
5. **Routines**：事件触发或定时；没有 Routine，人仍是瓶颈。
6. **Approvals Queue（隐含）**：低风险可自动，不可逆/高风险才进人工；长文强调“人不再当每一步的中继”。

阶段判定：**L3 目标自治**（个人/小团队端到端）。要进 **L4**，还缺跨人共享 Skill、执行/风控拆权与组织级 KPI。

---

## 二、pstack：把同一哲学焊进工程 Harness

`pstack`（安装：`/add-plugin pstack`，仓库：`https://github.com/cursor/plugins` 下 `pstack/`）不是营销口号，而是一套可执行 skill：

- **`/poteto-mode`**：总路由，带 22 个 playbook（bug fix、hillclimb、babysit、autopilot-full/stack、eval、shipping…）。先匹配 playbook，再调度子 skill。
- **执行证据**：完成声明必须带真实运行/测试证据；对抗 “slop”。
- **`/correct`**：把反复纠正的错误类，按「架构 → 类型 → lint（错误信息点名修复）→ 测试 → 文档最后」固化；每个检查要能在真实历史错误上失败一次才算成立。Skill 原文：`https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md`
- **形式化验证 skill**：`/create-formal-verification-skill` / `/maintain-formal-verification-skill`——在测试够不着的竞态、重试、状态机上建可重跑证明；Will Larson / Imprint 已公开采用（见 C05）。
- **文本→确定性**：2026-12-04 父帖称非结构化 agent 文本多为 **liability**；子帖给出审计 Prompt：可机械执行的规则先变 lint/类型/测试再删散文，并对剩余文本做 **A/B/C 盲测 ablation**（全量 / 领域-only / 最小根指令）。原帖：`https://x.com/poteto/status/2128595523787431957`
- **samwise（2026-12-06）**：Grok Bot 园丁，用 pstack 做常规代码库“除草”——更确定、可验证、对 Agent 更省 token。`https://x.com/poteto/status/2129302748898484386`

`Coding is Dead, Long Live Engineering`（2026-01-24）把岗位改写说透：瓶颈从写语法挪到 **harness / context / skills**；Agent 是“赛博增强克隆”，工厂要长，不能死守镐子。

---

## 三、反直觉结论（可核对）

- **自动化难在“会拆目标”，不在会点 Bot**——原帖开篇即此。
- **越多非结构化 AGENTS.md/skills，未必越好**；应用 eval 证明文本是否赚回上下文，否则可能伤性能。
- **质量门禁优先于吞吐**：pstack 明确反对“二十个 slop 写手”式吞吐；fearless parallelism 的前提是单 agent 可验证。
- Imprint（C05）用 pstack 的 verification 文件后，审阅者主要看 `verifications/{pr}.md`，而不是默认逐行读 diff——说明 **Feedback Signal 产品化** 会改写人的工作。

---

## 四、对 HY「强化学习组织」与现有 Agent 体系的启示

| 现有资产 | 可吸收的机制 |
|---|---|
| 任务管家 / Grok Bot Routines | 严格区分 Goal vs Process；每个常驻任务写清 Feedback Signal 与审批边界 |
| Vault 第二大脑 | 当作盘外 memory（Addy/Casado 也强调）；但要对“过时笔记=context poison”做园丁 Routine（对标 samwise） |
| 剑 / 南添 / 交易员 | 主副仓预算、周报闭环等已有硬常量的，优先补测试/断言，而不是继续在协议里手抄（对齐“文本→确定性”） |
| X 雷达 / Broadcast | 适合做 Feedback Signal 采集层，不适合做无验收的自主执行环 |
| Antigravity / 默认 Agent | 用 L3 目标委派；长跑通用任务受 Casado 清单约束，不可 `LOOP FOREVER` 无轮数上限 |

**边界**：个人 Bot 配方不能直接外推企业跨部门目标冲突；非工程业务的客观 Feedback Signal 仍是子课题 P0 缺口。

---

## 五、一手来源

- Automate Anything：`https://x.com/poteto/status/2123159537016533493`（2026-11-19 05:00 北京时间）
- Coding is Dead：`https://x.com/poteto/status/2014823103239749881`
- /correct：`https://x.com/poteto/status/2123208699309347294` → skill 源码见上
- 文本 liability + 审计 Prompt：`https://x.com/poteto/status/2128593148456898836` / `https://x.com/poteto/status/2128595523787431957`
- samwise：`https://x.com/poteto/status/2129302748898484386`
- pstack：`https://github.com/cursor/plugins`（`pstack/`）
