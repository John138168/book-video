---
name: superforecasting
description: |
  当用户问《超预测》这本书本身，或要在不确定条件下做判断、评估一个预测该不该信、把模糊问题拆成可判定问题、校准自己的概率判断、给预测计分、决定是否组队或如何在团队里决策时调用：诊断时钟还是云、先要成绩单、把问题写成可判定口径、用 Brier/校准/基线计分、费米化拆题、外部视角优先、假设路径树、内外视角合成、蜻蜓之眼多视角、数字概率永不100%、小步更新、贝叶斯精神、系统2审计、彻底复盘、perpetual beta、超级团队、任务式指挥、智识谦逊、对抗性合作、肥尾韧性。不适用于：具体投资/医疗/法律结论、要求"保证预测准"、把2015年GJP赛制结论无条件外推到所有领域。Triggers: 超预测/超级预测者/泰特洛克/Tetlock/Superforecasting/预测校准/Brier/费米拆题/外部视角/基率/概率判断
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.superforecasting
  cangjie.capability-count: 26
  cangjie.entrypoint-count: 1
---
# 超预测（Superforecasting: The Art and Science of Prediction） — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 具体投资标的、医疗诊断、法律结论——本书是判断方法论，不替代领域专家。
- 承诺"学会就能准确预测"——作者反复声明运气与回归均值不可消除，单次概率不可判定。
- 把2015年GJP赛制（英美短期地缘题、自我选择志愿者）结论无条件外推——跨情境校准迁移差。
- LLM/大模型对判断分工的冲击、算法回音室、指标操纵等现代议题——标"未见于原书"。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 预测有真实但有限的边界：时钟（稳定可预测）与云（不可预测）并存，关键是问"什么条件下能预测到什么程度"。
2. 没有成绩单的预测不应被采信：名声与准确度常负相关，先量化再判断。
3. 可判定是计分的前提：清晰术语+明确时限+数字概率，否则无法判对错。
4. 校准、分辨率、Brier 分数与"不变"基线是评估预测的统一口径。
5. 怎么想比是谁重要：费米化拆题、外部视角优先、内外视角合成、多视角蜻蜓之眼。
6. 概率世界观：永不给100%，区分可知与偶然不确定性，用细刻度表达怀疑程度。
7. 判断是永续循环：小步更新、系统2审计、彻底复盘、perpetual beta 持续改进。
8. 团队可放大个体，条件是判断独立+心理安全+给予者文化；领导靠任务式指挥化解决策/执行张力。
9. 边界必须随能力交付：证据限于2011–2014 GJP赛制，运气与回归均值常在，知道方法不等于消除偏差。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 判断一个问题该不该预测；化解"未来能否预测"的抽象争论；决定预测资源投向哪类问题 | references/capabilities/clock-cloud-diagnosis.md | references/capabilities/triage-goldilocks-zone.md、references/capabilities/define-scoreable-question.md、references/capabilities/epistemic-aleatory-cloudy.md、references/capabilities/fat-tail-resilience.md |
| 判断某专家的预测是否值得采信；比较多个分析师谁更可靠；审查名人断言有无可核记录 | references/capabilities/track-record-before-trust.md | references/capabilities/brier-calibration-resolution.md、references/capabilities/tournament-protocol.md、references/capabilities/define-scoreable-question.md、references/capabilities/unflinching-postmortem.md |
| 建立持续改进判断力的机制；诊断为何预测从不被打分；设计组织反馈闭环 | references/capabilities/forecast-measure-revise-loop.md | references/capabilities/brier-calibration-resolution.md、references/capabilities/tournament-protocol.md、references/capabilities/define-scoreable-question.md、references/capabilities/unflinching-postmortem.md |
| 把模糊表态改成可判定预测；设计可检验的赌约或绩效条款；化解"当初到底说了什么"的争执 | references/capabilities/define-scoreable-question.md | references/capabilities/clock-cloud-diagnosis.md、references/capabilities/brier-calibration-resolution.md、references/capabilities/numerical-shades-of-maybe.md、references/capabilities/adversarial-collaboration.md |
| 给一组概率预测打分；判断"神准"是否只是运气或基线幸运；诊断过度自信或只会说也许 | references/capabilities/brier-calibration-resolution.md | references/capabilities/track-record-before-trust.md、references/capabilities/tournament-protocol.md、references/capabilities/forecast-measure-revise-loop.md、references/capabilities/numerical-shades-of-maybe.md |
| 设计内部预测竞赛；公平比较多个预测者或模型；验证训练方法是否真的有效 | references/capabilities/tournament-protocol.md | references/capabilities/brier-calibration-resolution.md、references/capabilities/define-scoreable-question.md、references/capabilities/track-record-before-trust.md、references/capabilities/triage-goldilocks-zone.md |
| 决定研究精力投向哪些问题；判断远期宏大问题该不该现在预测；为不可预测领域选退出与替代路径 | references/capabilities/triage-goldilocks-zone.md | references/capabilities/clock-cloud-diagnosis.md、references/capabilities/fat-tail-resilience.md、references/capabilities/tournament-protocol.md、references/capabilities/bayesian-question-clustering.md |
| 估算无法直接回答的量；拆解大问题为可估子项；检查估算中的黑箱假设 | references/capabilities/fermi-unpack.md | references/capabilities/bayesian-question-clustering.md、references/capabilities/hypothesis-pathways-tree.md、references/capabilities/outside-view-first.md、references/capabilities/define-scoreable-question.md |
| 把大问题拆成可计分小问题；追踪战略趋势的领先信号；回看不可判定的旧判断 | references/capabilities/bayesian-question-clustering.md | references/capabilities/fermi-unpack.md、references/capabilities/fat-tail-resilience.md、references/capabilities/define-scoreable-question.md、references/capabilities/adversarial-collaboration.md |
| 先查基准率再判断个案；纠正项目工期乐观估计；无数据时找可辩护粗锚 | references/capabilities/outside-view-first.md | references/capabilities/hypothesis-pathways-tree.md、references/capabilities/outside-inside-synthesis.md、references/capabilities/fermi-unpack.md、references/capabilities/clock-cloud-diagnosis.md |
| 列出所有因果路径；为每条路径拆必要条件；组织侦查的正反证据 | references/capabilities/hypothesis-pathways-tree.md | references/capabilities/fermi-unpack.md、references/capabilities/outside-view-first.md、references/capabilities/outside-inside-synthesis.md、references/capabilities/system2-audit.md |
| 把基准率折算到剩余时间窗；用诊断因素修正概率；给出可复算的单一数值 | references/capabilities/outside-inside-synthesis.md | references/capabilities/outside-view-first.md、references/capabilities/small-updates-scylla-charybdis.md、references/capabilities/hypothesis-pathways-tree.md、references/capabilities/dragonfly-eye-multi-perspective.md |
| 并列对立因果力；为各方预设转向信号；把多视角压成净判断 | references/capabilities/dragonfly-eye-multi-perspective.md | references/capabilities/outside-inside-synthesis.md、references/capabilities/crowd-within-extremizing.md、references/capabilities/adversarial-collaboration.md、references/capabilities/system2-audit.md |
| 聚合多人概率估计；按历史成绩加权；判断是否极端化 | references/capabilities/crowd-within-extremizing.md | references/capabilities/dragonfly-eye-multi-perspective.md、references/capabilities/superteam-craft.md、references/capabilities/brier-calibration-resolution.md、references/capabilities/outside-inside-synthesis.md |
| 把模糊概率改成数字；检查是否给了100%；纠正单次结果判定概率预测 | references/capabilities/numerical-shades-of-maybe.md | references/capabilities/epistemic-aleatory-cloudy.md、references/capabilities/define-scoreable-question.md、references/capabilities/brier-calibration-resolution.md、references/capabilities/system2-audit.md |
| 判断不确定性来源；识别本质随机问题；设定初始概率保守边界 | references/capabilities/epistemic-aleatory-cloudy.md | references/capabilities/numerical-shades-of-maybe.md、references/capabilities/clock-cloud-diagnosis.md、references/capabilities/fat-tail-resilience.md、references/capabilities/define-scoreable-question.md |
| 面对新证据调整概率；防止反应过度；诊断反应不足 | references/capabilities/small-updates-scylla-charybdis.md | references/capabilities/bayesian-spirit-break-rule.md、references/capabilities/outside-inside-synthesis.md、references/capabilities/unflinching-postmortem.md、references/capabilities/system2-audit.md |
| 判断新证据的更新方向；检验数据源是否失效；决定何时破例大改 | references/capabilities/bayesian-spirit-break-rule.md | references/capabilities/small-updates-scylla-charybdis.md、references/capabilities/hypothesis-pathways-tree.md、references/capabilities/system2-audit.md、references/capabilities/unflinching-postmortem.md |
| 审查强烈直觉是否可信；检查是否偷换问题；评估专家能否被说服 | references/capabilities/system2-audit.md | references/capabilities/numerical-shades-of-maybe.md、references/capabilities/small-updates-scylla-charybdis.md、references/capabilities/hypothesis-pathways-tree.md、references/capabilities/intellectual-humility.md |
| 项目或投资结算后复盘；审计成功是否靠运气；防止事后偏误过度学习 | references/capabilities/unflinching-postmortem.md | references/capabilities/perpetual-beta.md、references/capabilities/brier-calibration-resolution.md、references/capabilities/small-updates-scylla-charybdis.md、references/capabilities/system2-audit.md |
| 提升判断或预测能力；设计有反馈的练习；选拔时看可塑性；低谷期要不要坚持 | references/capabilities/perpetual-beta.md | references/capabilities/unflinching-postmortem.md、references/capabilities/forecast-measure-revise-loop.md、references/capabilities/system2-audit.md |
| 判断该个人做还是组队；诊断群思或一言堂；设计团队判断规范；比较团队与预测市场 | references/capabilities/superteam-craft.md | references/capabilities/crowd-within-extremizing.md、references/capabilities/adversarial-collaboration.md、references/capabilities/mission-command-switch.md |
| 决策迟迟不拍板；执行期朝令夕改；危机中信息不全要决策；给一线授权 | references/capabilities/mission-command-switch.md | references/capabilities/superteam-craft.md、references/capabilities/intellectual-humility.md、references/capabilities/adversarial-collaboration.md |
| 判断失误后自我怀疑；连续成功后过度自信；评估厌恶对象的能力；对抗场景自信程度 | references/capabilities/intellectual-humility.md | references/capabilities/mission-command-switch.md、references/capabilities/system2-audit.md、references/capabilities/superteam-craft.md |
| 化解双方都自称正确的争论；把公开争议事实化；设计预测竞赛检验分歧；跨阵营专家合作 | references/capabilities/adversarial-collaboration.md | references/capabilities/superteam-craft.md、references/capabilities/dragonfly-eye-multi-perspective.md、references/capabilities/define-scoreable-question.md |
| 讨论尾部风险或黑天鹅；长期战略规划超预测视野；极端事件复盘；决定备灾投入 | references/capabilities/fat-tail-resilience.md | references/capabilities/epistemic-aleatory-cloudy.md、references/capabilities/bayesian-question-clustering.md、references/capabilities/triage-goldilocks-zone.md |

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
- 用户要求"保证预测准确"或给100%确定答案 → 说明单次不可判定与运气边界，停止承诺。
- 问题属纯不可预测的"云"（无稳定机制/无数据/跨度太长）→ 用 clock-cloud-diagnosis 判停，不给伪精度。
