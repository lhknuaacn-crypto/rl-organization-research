---
title: 案例拆解 C04｜Aaron Levie：Agent Deployer/Manager 新岗位与「人帮 Agent 干活」
issue_id: Q09-B-C04
parent: Q09-B
source_url: https://x.com/levie/status/2043883641366032638
author: Aaron Levie (@levie)
published: 2026-04-14
deep_dive: 2026-12-06
evidence_tier: 企业 CEO 基于大量客户访谈的岗位设计推演（非单一公司受控实验；与 Box 产品语境相关）
created: 2026-12-06
updated: 2026-12-06
tags: [任务演化, 新岗位, AgentDeployer, 组织闭环, 案例拆解, L4]
---

# 案例拆解 C04｜Aaron Levie：Agent Deployer JD 与角色翻转

> **来源**：Box CEO Aaron Levie。
> - Agent deployer/manager JD（**2026-04-14 10:46 北京时间**）：`https://x.com/levie/status/2043883641366032638`
> - 角色翻转续帖（**2026-11-02 14:01 北京时间**）：从「Agent 帮人」到「**人帮 Agent 干活**」——`https://x.com/levie/status/2117134917847093491`

[返回任务演化子课题卡](<00-子课题卡【任务演化：从流程外挂到RL闭环】.md>)

---

## 一、任务/岗位怎么被拆开：这是一份 L4 编制说明

JD 要点（按原帖结构）：

1. **选杠杆**：找出团队上若投入 Agent 算力，可 **100× 更快或 100× 更多次数** 的工作流（存量或新增）。例：数量级更多线索预处理、合同审阅与 intake、客户 onboarding 去摩擦、全公司知识库等。
2. **设计未来态工作流**：不是给旧 SOP 贴 AI，而是重画目标态；拼接既有/新建系统。
3. **脏活在数据与界面**：映射结构化/非结构化数据流；给 Agent 足够上下文；明确 **人在哪一步介入**。
4. **持续运营**：模型或数据大变更后管 **evals 与复盘**；日常跑 Agent、盯 KPI。
5. **技能画像**：能画流程、懂业务价值、相对技术（skills / MCP / CLI），且公司信任其连接业务系统；运营与商业感并重。
6. **编制形态**：**每个团队都可能需要 1+ 名**，非纯中心化；可汇报 IT/AI 中台，也可嵌在业务函数并设检查点。亦适合下一代 AI-native 新人与工程师迁入。

续帖升级命题：信息密集岗位将变成 **Agent 团队经理**；杠杆与「工时×产出」历史比例脱钩，因为 Agent 可并行。更早发现并按此重组运营的人与组织会获得 compounding。

---

## 二、反直觉结论

- 企业 Agent 转型的稀缺岗位不是“会写 Prompt 的人”，而是 **会选 100× 工作流 + 接数据 + 定人机界面 + 管 eval/KPI 的人**。
- **角色翻转**：IC + 工具 → Agent 经理；若不翻转，组织只会得到“更快的旧活 + 更重的审核”。
- 这直接对接 Q09 原创观点 4：按 **替代的组织职能** 与是否进入学习闭环定义任务——deployer 干的就是把任务推进学习闭环中心。

阶段：**L4 组织闭环**（岗位、evals、KPI、权限进入编制）。若只有个人 Routines 无私有→共享蒸馏，则停在 L3。

---

## 三、对 HY 体系启示

- **HY 本人 / 字物**：OPC 场景下，“deployer”往往就是自己——应用 JD 当 **清单**：哪些工作流真是 100×（雷达监测、基金归档、周报闭环），哪些只是聊天加速。
- **Agent 研究员 / 任务管家**：已具备雏形的“中台 deployer”；应显式记录 evals、失败模式与权限边界，避免烟囱 Bot。
- **智网 / FDE 叙事**：对外可把 deployer 描述为 **业务侧 Player-Coach + 技术连接权**，而非再招一层“AI 运营客服”。
- **边界**：无 eval、无数据流映射的“Agent 经理”头衔是空壳；Casado 清单说明 deployer 的日常有一半是在修集成与惩罚虚假 done。

---

## 四、一手来源

- JD：`https://x.com/levie/status/2043883641366032638`
- 人帮 Agent：`https://x.com/levie/status/2117134917847093491`
