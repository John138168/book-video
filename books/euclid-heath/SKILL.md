---
name: euclid-heath
description: |
  当用户问《几何原本》Heath 译本，或要把论证拆成严格步骤、用递归降维/构造-二分-反证/极小性反证/树状分类/任意精度逼近/高维降维/跨域迁移等方法处理问题时调用。不适用于：纯几何解题、把演绎当创造、需要 Heath Vol.I（Book I–IV 与五公设表，本文件缺）的内容。Triggers: 几何原本/欧几里得/Euclid/Elements/演绎/证明/反证/归谬/递归/分类/穷竭/逼近/迁移
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.euclid-heath
  cangjie.capability-count: 12
  cangjie.entrypoint-count: 1
---
# 几何原本（The Thirteen Books of Euclid’s Elements, Heath 译本 Vol.II） — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 把演绎能力当创造能力——本书只给成品证明，不教猜想怎么来（原书未给分析）。
- 把公理当永恒真理——公理只是约定前提，第五公设是瑕疵（Heath 已指出）。
- 具体几何解题、现代高等几何、近代极限/实数完备性。
- 本文件是 Heath 第二卷（Book V–XIII），缺 Book I–IV 正文与五公设表（在 Vol.I），不得假装包含。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 定义写成可检验的操作判据，不是形容词。
2. 严格演绎链：每步落到明确依据，不许"由图可见"。
3. 递归降维：化为更小同类问题、明确终止、反向代入、封顶反证。
4. 构造—二分—反证：证集合外还有新元素。
5. 无限对象用相对判据树状分类成有限格，并证表示唯一。
6. 连续量相等可用任意小余量逼近反证，两侧都要排。
7. 跨领域迁移前登记哪些前提变了；数有良序、量无最小元，故不能照搬。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 把一段推理拆成严格步骤；检查论证有没有跳步；训练每步落到依据的思维 | references/capabilities/deduction-chain.md | references/capabilities/construct-dichotomy-reductio.md、references/capabilities/hidden-assumption-audit.md |
| 求最大/最优；解复杂比较；设计有终止条件的流程 | references/capabilities/recursive-reduce.md | references/capabilities/extremal-reductio.md |
| 证不止这些；证无穷多；突破封闭名单 | references/capabilities/construct-dichotomy-reductio.md | references/capabilities/extremal-reductio.md、references/capabilities/deduction-chain.md |
| 证唯一性；证不可能性；无穷递降 | references/capabilities/extremal-reductio.md | references/capabilities/recursive-reduce.md |
| 面对无穷多情形要建立分类；建立可枚举分类学 | references/capabilities/taxonomy-tree.md | references/capabilities/exhaustive-closure.md |
| 证连续量相等；证比值相等；误差可任意小 | references/capabilities/exhaustion-epsilon.md | references/capabilities/recursive-reduce.md |
| 处理立体/多维对象；复杂结构量关系 | references/capabilities/dimension-reduce.md | references/capabilities/taxonomy-tree.md |
| 把方法搬到另一领域；评估类比是否成立 | references/capabilities/cross-domain-preconditions.md | references/capabilities/deduction-chain.md |
| 概念模糊；定义争议；算不算 | references/capabilities/operational-definition.md | references/capabilities/hidden-assumption-audit.md |
| 证明分类完整；候选仅某几种；不存在其他可能 | references/capabilities/exhaustive-closure.md | references/capabilities/taxonomy-tree.md |
| 论证可疑要审计；形式化审计 | references/capabilities/hidden-assumption-audit.md | references/capabilities/deduction-chain.md |
| 教别人；写教程；保留可复用方法 | references/capabilities/proof-over-shortcut.md | references/capabilities/deduction-chain.md |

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
- 用户要求证明具体几何命题且需作图 → 说明这是数学解题，不是思维方法迁移。
- 涉及 Book I–IV 正文或五公设表 → 明确告知本文件缺失，在 Heath Vol.I，不编造。
