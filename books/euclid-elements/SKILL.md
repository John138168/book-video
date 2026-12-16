---
name: euclid-elements
description: |
  当用户问《几何原本》这本书本身，或要把一段论证拆成严格步骤、用反证/构造/分类讨论等方法处理一个论证问题时调用：每步落到明确依据、假设否定推矛盾、作辅助对象化归、穷举情形防遗漏、跨域迁移先验前提。不适用于：纯几何解题答疑、把演绎当创造（本书不教如何发现）、需要现代非欧几何知识的问题。Triggers: 几何原本/欧几里得/Euclid/Elements/公理/公设/命题/演绎/证明/反证/归谬/构造法/分类讨论
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.euclid-elements
  cangjie.capability-count: 7
  cangjie.entrypoint-count: 1
---
# 几何原本（The Elements of Euclid, Casey 编订版） — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 把演绎能力当创造能力——本书只给成品证明，不教如何发现猜想（未见于原书）。
- 把某套公理当永恒真理——非欧几何证明公理只是约定前提，此点未见于原书。
- 具体几何解题、现代高等几何、需要非欧几何的场合。
- 本版是删节错页版：勾股定理等 Book I 命题正文缺失，只可引 Casey 转述，不冒充原文。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 知识分层：定义（对象）→公设（允许操作）→公理（不可证前提）→命题（推出的结论），层次不能混。
2. 每一步必须落到明确依据（定义/公设/公理/已证命题），不许"显然"或"看着对"。
3. 反证：要证 A 先假设非 A，推出矛盾。
4. 构造：卡住时作辅助对象（辅助线/中间量），把未知化归已知。
5. 分类讨论要穷举所有情形，漏一种即无效；唯一性证法=假设另有一者再驳倒。
6. 没法直接同尺度比较的两量，不比数值，比"任意放大后的大小方向是否同步"（Eudoxus 倍量法）。
7. 跨领域迁移结论前先验证两边结构相同，否则会翻车。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 把一段推理拆成严格步骤；检查论证有没有跳步；训练每步落到依据的思维 | references/capabilities/deduction-chain.md | references/capabilities/reductio.md、references/capabilities/axiom-layering.md |
| 用反证法证明一个结论；证明某物唯一；处理否定型命题 | references/capabilities/reductio.md | references/capabilities/deduction-chain.md |
| 遇到解不动的问题找破题办法；通过引入中间对象化归问题；构造辅助线/中间量 | references/capabilities/construction.md | references/capabilities/deduction-chain.md、references/capabilities/case-analysis.md |
| 结论依赖多种情况时如何验证；检查论证有没有漏情形；避免以偏概全 | references/capabilities/case-analysis.md | references/capabilities/deduction-chain.md、references/capabilities/analogy-transfer.md |
| 判断一个类比能不能推；把某领域结论迁移到另一领域；识别不当类比 | references/capabilities/analogy-transfer.md | references/capabilities/case-analysis.md |
| 给一套主张分清前提与结论；识别哪些是不可证地基；检查有没有把结论当地基 | references/capabilities/axiom-layering.md | references/capabilities/deduction-chain.md |
| 两个量没法直接同尺度比较时怎么办；处理不可通约量 | references/capabilities/magnitude-comparison.md | references/capabilities/analogy-transfer.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 用户要书摘/读后感 → 用 overview/DIGEST 回答，不展开能力卡。
- 用户要求"证明某个具体几何命题"且需要作图 → 说明这是数学解题，不是思维方法迁移。
- 涉及勾股定理原命题正文 → 明确告知本版缺失，只给 Casey 转述。
