# 外部视角与参考类预测

## R — 原文 (Reading)

> "Planners should therefore make every effort to frame the forecasting problem so as to facilitate utilizing all the distributional information that is available... Using such distributional information from other ventures similar to that being forecasted is called taking an 'outside view' and is the cure to the planning fallacy."
>
> 自译：因此，计划者应当尽一切努力去构造预测问题，使所有可得的分布信息都能被用上……使用来自与被预测项目相似的其它项目的分布信息，就叫作采取"外部视角"，它是计划谬误的解药。
>
> — Daniel Kahneman, Part III ch23 The Outside View / Mitigating the Planning Fallacy

---

## I — 方法论骨架 (Interpretation)

内部视角是盯着自己手上的计划：看步骤、看当前进展、看这支团队多能干，然后把当前趋势外推。它总是给出接近最好情形的答案。

外部视角反过来：暂时忘掉自己这个案例，先问"这类事情一般怎么样"。找到参考类，取同类案例的工期/成本/成败分布，用分布生成基线预测；只有在有具体、可写下的理由时，才用本案信息调整基线。

作者强调参考类选得对，外部视角至少能给出"球场在哪里"——哪怕它不能精确预测本案。而内部视角常常偏离球场很远。

第三步容易被漏掉：把"停止"列为真实选项。作者在课程项目上最大的教训不是估错时间，而是前提已被推翻仍不放弃——他称之为"非理性坚持"。

这套方法的执行主体更可能是组织而非个人：个人几乎没有同类项目的统计数据库，组织可以强制要求参考类对照。若拿不到数据，就诚实说明无法给出可靠的外部视角，而不是用内部视角冒充。

---

## A1 — 应用示例 (Application Example)

### 示例 1: 教育部课程项目（作者亲历，c23）
- **类型与来源**: 作者亲历，Part III ch23 The Outside View / The Planning Fallacy；对应 c23。
- **问题/输入**: 作者团队要给以色列教育部设计并试用一套课程，自己估计约两年完成；同事 Seymour 问"其它做类似课程的团队用了多久、成功率多少"。
- **方法论的使用**: 内部视角关注"我们进展顺利"；外部视角要求定参考类（其他课程开发团队）、取分布（约 40% 失败、成功者需 7–10 年）、以分布为基线，再问本案有无具体理由偏离。数年后回看，应把"停止"列为真实选项（第三 lessons：非理性坚持）。
- **结论**: 基线已经严峻，而团队的内部估计连球场都没挨着；统计信息被"注意到然后立刻搁置"。
- **结果**: 原书报告预测约 2 年，实际约 8 年，且约 40% 的类似团队失败；作者复盘："那天就该退出"，并把教训命名为 planning fallacy 与 irrational perseverance。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 用户问"这个项目要多久/要花多少钱"，给出的估计明显接近最好情形。
2. 团队说"我们和别人不一样 / 这次不一样"，却拿不出同类案例对照。
3. 预算或工期评审中，所有人都盯着当前计划，没人问历史分布。
4. 项目已经超支或延期，但没人把"停止"列为选项。
5. 用户手上有同类项目的历史数据，却仍凭本案细节拍板。

### 语言信号（用户的话里出现这些就应激活）

- "我们这次不一样" / "this time is different / we're different"
- "两个月肯定能做完" / "we can finish it in two months"
- "历史上这类项目都怎么样" / "what do similar projects usually look like?"
- "要不要继续投" / "should we keep going?"
- "先做个计划就行" / "let's just make a plan and start"

### 与相邻能力的区分（阶段 2 初稿，阶段 3 回填）

- 与 `anchoring-counter`（f03）的区别：f03 处理桌面上那个具体开价/数字；本卡处理同类案例的统计分布，不是单一锚。
- 与 `premortem`（f12）的区别：f12 在承诺前用"一年后彻底失败"的简史找威胁；本卡给的是基线数值，两法互补而非替代。
- 与 `regression-correction`（f07）的区别：f07 校正单个连续量的极端预测；本卡给整个项目一个参考类分布。
- 与 `formula-over-intuition`（f09）的区别：f09 用少变量评分公式筛选个体；本卡用群体分布做项目基线。

---

## E — 可执行步骤 (Execution)

**必需输入**: 待预测的项目/计划；可取得的同类案例数据（至少样本量、工期/成本分布或失败率）；本案估计；"停止"是否为真实选项。缺同类数据时先说明"无法给可靠外部视角"，不得静默用内部视角补位。
**交付物与完成标准**: 参考类定义、该类统计分布、基线预测、逐条写明的个案调整理由、停止选项。

1. **定参考类**：暂时放下本案细节，定义"与它同类的案例"及纳入标准。
   - 完成标准: 参考类有明确边界与样本量；无法定义则写"参考类不可得"，跳到步骤 5。
2. **取分布并生成基线**：从同类案例取工期/成本/成败分布，用中位数或典型值作基线。
   - 完成标准: 给出分布摘要与基线数值，附数据来源。
   - 判停条件: 无数据 → 跳到步骤 5，明确承认无法给可靠外部视角。
3. **个案调整**：仅在有具体理由时偏离基线，并逐条写明理由。
   - 完成标准: 每条调整都可被他人复核；"我们更努力"这类理由不视为具体理由。
4. **列停止选项**：把"停止/不启动"作为真实选项写入结论。
   - 完成标准: 停止选项出现，且给出触发停止的前提条件。
5. **输出 + 边界声明**："取外部视角 ≠ 消除计划谬误"。
   - 完成标准: 五项产出齐备，声明未被省略。

---

## B — 边界 (Boundary) ★

### 硬边界：知道偏差 ≠ 能避免（不可省略）

依据 verified.md 全局边界总则：ch1 "you cannot decide to see the lines as equal, although you know they are"；ch17 "teaching psychology is mostly a waste of time"；ch24 "I am not optimistic"；结语 "System 1 is not readily educable"。ch23 中作者团队自己知道同类统计，却仍 "noted and promptly set aside"；作者后来承认 "my request for the outside view surprised all of us, including me!"。本卡只能强制流程，不能让人在听到"我们是特例"时不心动。任何"用了参考类就不会乐观"的表述都违背原书。

### 不要在以下情况使用此 skill

- 真正独一无二、无同类案例可比对的项目（此时直说无法给外部视角）。
- 低赌注、可逆的一次性小任务，取分布的成本高于收益。
- 用户要的是单个数值预测的校正（转 `regression-correction`）或失败路径排查（转 `premortem`）。
- 决策已正式锁定、无法再调整——此时应转 `premortem` 的事后评价判据，而非假装还能改基线。

### 作者在书中警告的失败模式

- x16：计划谬误 / 非理性坚持——40% 失败仍继续八年；"Facing a choice, we gave up rationality rather than give up the enterprise."
- x17：乐观偏差是双刃剑；气质乐观者应 "both happy and wary"，预设止损线（p24 见 references）。
- p22：忘掉自己的案例、去找同类统计；人们 "rarely feel the need to know the statistics of the class"。
- p25：盯目标、锚计划、忽略基础率构成计划谬误机制；p23 的非理性坚持须把"停止"列为选项。
- ch23：律师说"every case is unique"并认为统计问题冒犯——"唯一性"叙事是外部视角的常见阻力。

### 作者的盲点 / 时代局限（阶段 0 批判节）

- **数据可得性**：Flyvbjerg 式参考类数据未必可得（NR-A2）；作者自己的基线也只是同事的非正式调查，"surely not up to scientific standards of evidence"。
- **n=1 课程项目**承担了过多论证重量，不能替代系统证据。
- **组织优于个人**（p44）：作者说组织 "naturally think more slowly and have the power to impose orderly procedures"；这条元原则在书中未给出独立可执行契约，故本卡的落实主体更可能是组织与批评者，而非孤立的个人。
- **2011 年前政策热潮**：对 nudge 与 Nudge Unit 的乐观写在政策热潮期，长期效果与伦理争议未被检验。

### 容易混淆的邻近方法论

- `anchoring-counter`（f03）：单一数字锚，不是分布基线。
- `premortem`（f12）：失败简史，不是基线数值。
- `regression-correction`（f07）：个体连续量预测。
- `sunk-cost-stop`（f19）：止损排查，与外部视角的"停止选项"相接但不相同。
