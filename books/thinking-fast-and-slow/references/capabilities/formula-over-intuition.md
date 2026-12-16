# 用简单公式替代直觉预测（含断腿例外）

## R — 原文 (Reading)

> "About 60% of the studies have shown significantly better accuracy for the algorithms. The other comparisons scored a draw in accuracy, but a tie is tantamount to a win for the statistical rules, which are normally much less expensive to use than expert judgment. No exception has been convincingly documented."
>
> "It is proper to disregard the formula if information is received that the individual broke a leg today."
>
> 自译：约 60% 的研究显示算法明显更准确；其余比较在准确率上打平，但平手等于统计规则获胜，因为后者的使用成本通常远低于专家判断。没有任何例外被确凿记录过。如果得知某人今天摔断了腿，那就应当不理会公式。
>
> — Daniel Kahneman, Part III ch21 Intuitions vs. Formulas（断腿规则同章）

---

## I — 方法论骨架 (Interpretation)

在低效度环境里，专家的整体直觉一致地输给简单公式，这不是因为专家笨，而是因为公式稳定地使用那些弱有效的线索，而人会不一致、会被额外信息打动。

做法刻意保守：只选少量有预测力且可核实的变量；把分数标准化或等权；按总分排序；然后承诺执行这个排序。Dawes 的发现更省事——等权公式常常不比多元回归差，甚至更好，因为它不受样本偶然性影响。

关键纪律在最后一步：人拿到公式建议分后仍想推翻它，理由是"我还有额外信息"。作者说这多数时候是错的。唯一正当的推翻是"断腿规则"：信息必须罕见且对结果决定性——就像一个人今晚本来要去看电影，但今天摔断了腿。

所以本卡既反整体直觉，也反"随便虚构断腿"。例外要写下来并接受检验，不能因为"我更喜欢另一位"就放行。

公式不是万能：它只在变量与结果有历史可校准关系时成立；在环境规律、练习充分、反馈快速的专业直觉面前，公式未必占优（见 `expert-intuition-gate`）。

---

## A1 — 应用示例 (Application Example)

### 示例 1: Meehl 的咨询师 vs 公式（书中转述研究，c20）
- **类型与来源**: 转述他人研究（Paul Meehl, Clinical vs. Statistical Prediction），Part III ch21 Intuitions vs. Formulas；对应 c20。
- **问题/输入**: 咨询师面谈每位学生 45 分钟，另有高中成绩、若干 aptitude 测验和四页自述；公式只用了高中成绩和一项测验。
- **方法论的使用**: 选少量有预测力的变量 → 标准化/等权 → 按总分排序并承诺执行；若有人提出"我还知道别的"，检查是否满足罕见且决定性（断腿），否则不采纳。
- **结论**: 更多信息与更长的面谈并未转化为更准的预测；复杂性通常降低效度。
- **结果**: 原书报告公式比 14 位咨询师中的 11 位更准确；后续约 200 项研究中约 60% 算法显著更优，其余打平，且 "No exception has been convincingly documented."

### 示例 2: Apgar 评分（书中转述，c20）
- **类型与来源**: 转述他人研究，Part III ch21（Do It Yourself / 简单算法的应用）。
- **问题/输入**: 产房需快速一致地判断哪些新生儿有危险。
- **方法论的使用**: 把若干可观察指标合成一个简单等权评分，统一执行，不依赖个别医护的整体印象。
- **结论**: 一致性本身带来预测价值。
- **结果**: 原书报告该公式被认为对降低婴儿死亡率有重要贡献，至今仍在产房每日使用。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 面试结束后要决定录用谁，面试官有强烈整体印象，但岗位有历史结果数据和可核实变量。
2. 已有 3–5 个可评分变量，团队却想"综合考虑"再拍板。
3. 有人用"我更喜欢另一位"推翻按分数排出的结果。
4. 信贷、风控、医疗分诊等需要一致标准的重复决策。
5. 团队争论要不要加入更多复杂变量或交互项。

### 语言信号（用户的话里出现这些就应激活）

- "我面试感觉他更好" / "my gut says hire him"
- "再综合考虑一下" / "let's weigh everything holistically"
- "数据有了，但还是想凭感觉" / "I know the score, but still…"
- "他有个特殊情况" / "there's a special reason" → 检查是否断腿
- "要不要加更多变量" / "should we add more factors?"

### 与相邻能力的区分（阶段 2 初稿，阶段 3 回填）

- 与 `structured-selection`（f10）的区别：f10 要求约 6 个尽量独立的特质、事实性问题与逐项打分，主要压制光环效应；本卡侧重"用公式约束或替代整体判断"以及断腿例外。两者可组合，但本卡不代替 f10 的独立性要求。
- 与 `regression-correction`（f07）的区别：f07 校正单个极端预测（基线 + r×距离），保留一个直觉值；本卡用多变量评分整体替代直觉。
- 与 `outside-view`（f08）的区别：f08 给项目一个参考类分布基线；本卡给个体一个可复核的评分排序。
- 与 `expert-intuition-gate`（f11）的区别：f11 判断某专业直觉能否采信；本卡在已经决定用公式时执行，并把真实技能例外留给 f11。

---

## E — 可执行步骤 (Execution)

**必需输入**: 历史结果数据（用于校准变量）；少量可核实变量（建议 3–6 个）；每个变量的评分口径；是否存在罕见且决定性的信息（断腿候选）。缺历史数据时先询问，不得声称公式已校准。
**交付物与完成标准**: 评分公式（少变量、标准化或等权）；按总分排序的名单；逐条记录的断腿例外；承诺按总分执行的说明。

1. **选变量**：只保留少量有预测力且可核实、彼此不过度重复的变量。
   - 完成标准: 变量数与口径写明；无法核实者剔除。
2. **标准化或等权**：统一量纲后等权相加（作者指出等权常优于复杂回归）。
   - 完成标准: 计算公式可见，可复算。
3. **按总分排序并承诺执行**：先写下排序，再允许提出异议。
   - 完成标准: 排序先于任何"我更喜欢"的陈述被记录。
4. **处理断腿例外**：若有人推翻公式，检验该信息是否"罕见且决定性"。
   - 完成标准: 每条例外单独记录并给出检验结论；"更喜欢另一位"标为非断腿、不采纳。
5. **输出 + 边界声明**："用公式约束直觉 ≠ 保证预测正确"。
   - 完成标准: 公式、排序、例外记录、声明齐备。

---

## B — 边界 (Boundary) ★

### 硬边界：知道偏差 ≠ 能避免（不可省略）

依据 verified.md 全局边界总则：ch1 "you cannot decide to see the lines as equal, although you know they are"；ch17 "teaching psychology is mostly a waste of time"；ch24 "I am not optimistic"；结语 "System 1 is not readily educable"。ch21 更具体：受试者即使 "given the score suggested by the formula"，仍觉得自己能推翻它，而且 "they are wrong more often than not"。本卡能约束决策流程，不能消除"我还有额外信息"的冲动；任何"用了公式就不会再凭感觉"的表述都违背原书。

### 不要在以下情况使用此 skill

- 没有历史结果数据可校准变量，或变量与结果缺乏已知关系。
- 环境足够规律、练习充分、反馈快速明确的真实专家直觉（转 `expert-intuition-gate`；消防指挥员的 RPD 是真实技能例外）。
- 单次、高代价、且存在罕见决定性信息的判断，需要逐案裁量——但仍须写清断腿理由。
- 用户要的是项目工期基线（转 `outside-view`）或单个极端预测校正（转 `regression-correction`）。

### 作者在书中警告的失败模式

- x15：专家输公式 / 断腿被滥用——"Complexity may work in the odd case, but more often than not it reduces validity."；断腿规则被当作任意推翻公式的借口。
- x18：理论诱发的盲视——接受某理论后极难看到其漏洞；作者用同一把刀解剖前景理论，因此公式叙事也不应被免检。
- ch21：面试官因过度自信给个人印象过高权重、贬低其他来源，反而降低选拔效度。

### 作者的盲点 / 时代局限（阶段 0 批判节）

- 作者承认自己 "find more pleasure than Klein does in the come-uppance of arrogant experts"（ch23）——这种情绪会放大"公式胜专家"的叙事；本卡不把对专家的不信任当作默认结论。
- 结论建立在 2011 年前的约 200 项研究上；复制危机与 WEIRD 样本问题书中未系统处理（NR-8）。
- "低效度环境"是公式优势的前提条件，但书中没有给出何时环境足够规律的通用边界模型；本卡不虚构该边界。

### 容易混淆的邻近方法论

- `structured-selection`（f10）：独立性清单与逐项打分，压制光环效应。
- `expert-intuition-gate`（f11）：判断真实技能是否存在。
- `regression-correction`（f07）：单值预测打折。
- `outside-view`（f08）：参考类分布基线。
