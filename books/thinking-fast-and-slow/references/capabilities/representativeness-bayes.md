# 代表性判断的贝叶斯纪律（基础率 + 诊断性）

## R — 原文 (Reading)

> "The essential keys to disciplined Bayesian reasoning can be simply summarized: Anchor your judgment of the probability of an outcome on a plausible base rate. Question the diagnosticity of your evidence... When the evidence is weak, one should stick with the base rates."
>
> 自译：受过纪律约束的贝叶斯推理，其要领可以简单概括为：把你对该结果概率的判断锚定在一个合理的基础率上；质疑你的证据到底有多大诊断性……当证据微弱时，就应当守住基础率。
>
> — Daniel Kahneman, Part II ch14 Tom W's Specialty — How to Discipline Intuition

---

## I — 方法论骨架 (Interpretation)

代表性判断是"他像不像这类人"，概率判断是"他属于这类的可能性有多大"。系统 1 把前者直接当成后者，而且做得很自然，连统计训练有素的人也常中招。

纪律只有两问：起点是不是一个合理的基础率？手上的证据相对目标假设与备选假设有多大的诊断性？

作者给的整数示例说明了方向：若某专业只占研究生的 3%，而这段描述对该专业学生的可能性是其他专业的 4 倍，则后验约为 11%；若基础率是 80%，同样的描述把信念推到 94.1%。注意 4 倍不是"相似度"，而是证据在两个假设下的出现比。

第二个要点是证据质量。WYSIATI 会自动把拿到的描述当真；除非当场判定来源不可信（例如认定来自说谎者），否则系统 1 会照单全收。此时唯一可行的纪律是让概率判断紧贴基础率，而作者明说这需要可观的自控努力。

这张卡不输出"相似度"，只输出基础率、诊断性与修正后的概率，并在证据来源可疑时大幅折价。

---

## A1 — 应用示例 (Application Example)

### 示例 1: Tom W 的专业（书中亲历实验，c13）
- **类型与来源**: 卡尼曼与特沃斯基的实验，Part II ch14 Tom W's Specialty；对应 c13。
- **问题/输入**: 先让受试者按九个专业方向的可能性排序（无个人信息）；再给一段刻意写成"反基础率"的人格描述（像计算机科学，而该专业人数少）；最后让心理学研究生（知道基础率，也知道描述来源不可靠）按"可能性"排序。
- **方法论的使用**: 正确执行是先锚定各专业招生比例（基础率），再问这段描述的诊断性——它更像是在匹配刻板印象，而不是可靠证据；来源不可信时应贴近基础率。
- **结论**: 受试者按相似度排序，把小专业计算机科学排到最可能，完全忽略基础率与来源疑点。
- **结果**: 原书报告预测组的"probability 排名与 similarity 排名没有差别"，称 "Substitution was perfect in this case"；连精通统计的 Robyn Dawes 也先脱口而出"computer scientist?"，被提醒基础率后才立刻改正。

### 示例 2: 基础率 3% → 11% 的整数示例（书中例题，ch14）
- **类型与来源**: 书中 How to Discipline Intuition 的例题。
- **问题/输入**: 3% 的研究生在计算机科学；描述对该专业学生的可能性是其他专业的 4 倍。
- **方法论的使用**: 基础率 3%，诊断性倍率 4，组合得后验约 11%；若基础率改为 80%，后验为 94.1%。
- **结论**: 同一份证据在不同基础率下给出截然不同的后验；相似度排序做不到这一点。
- **结果**: 原书给出这两个数作为演算结果，并声明不提供通用公式细节（见 B 段与 E 段注）。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 招聘或筛选中，有人说"这个候选人特别像我们想要的那种人"，要据此给录用概率。
2. 评估创业项目或借款人，行业成功率极低，但商业计划书"看起来不像会失败"。
3. 一份心理画像、简历或简历描述来源可疑，用户却大幅改写判断。
4. 用户问"这个人像不像做这行的"并直接把相似度当成概率。
5. 刻板印象与群体统计冲突，用户不知该信哪个。

### 语言信号（用户的话里出现这些就应激活）

- "他特别适合这个岗位" / "he's a perfect fit for the role"
- "看起来就是干这行的" / "he looks like a typical X"
- "这类人成功率多少" / "what's the base rate for people like this?"
- "这份描述太有说服力了" / "the description is so convincing"
- "像不像不等于可能吧" / "is similar to ≠ likely to be?"

### 与相邻能力的区分（阶段 2 初稿，阶段 3 回填）

- 与 `conjunction-check`（f06）的区别：f06 判集合包含关系（合取概率只能更低），是代表性判断的特例；阶段 1.6 已降为 router，合并在本卡语境中调用，不独立成入口。
- 与 `base-rate-causal`（x10）的区别：x10 判基础率是统计的还是因果的（是否被当成个案成因）；本卡在基础率类型已定后计算后验。
- 与 `small-numbers-check`（p07）的区别：p07 看样本量导致的极端；本卡看类别先验与证据诊断性。
- 与 `regression-correction`（f07）的区别：f07 处理连续量的极端预测（基线 + r×距离）；本卡处理离散类别概率。

---

## E — 可执行步骤 (Execution)

**必需输入**: 待判概率的类别归属；该类别的基础率（或明确"未知"）；证据描述；证据来源可信度；对诊断性的估计（目标假设下出现率 ÷ 备选假设下出现率）。缺基础率时先询问，不得用"感觉常见"代替。
**交付物与完成标准**: 基础率、诊断性倍率、修正后的概率（或"贴近基础率"的结论），以及来源折价说明。

1. **写基础率**：先写"若除类别外一无所知，概率是多少"。
   - 完成标准: 有数值与来源；无个体信息时只用基础率，跳到步骤 5。
2. **评诊断性**：问"这个证据在目标组出现的可能性是其他组的几倍"，而不是"像不像"。
   - 完成标准: 给出倍率估计及理由；无法估计则写"诊断性不明"。
3. **组合得后验**：按"基础率 × 诊断性"方向修正（书中示例：3%×4→11%；80%→94.1%）。
   - 完成标准: 输出一个概率数值或区间，并注明来自示例口径而非通用公式。
   - 注: 作者明言数学细节不在书中（needs-review NR-2），本卡不虚构通用公式。
   - 判停条件: 证据来源被判定不可信 → 跳到步骤 4。
4. **来源折价 / 贴近基础率**：若来源可疑且无法立即否定，让概率紧贴基础率。
   - 完成标准: 明确写"证据弱，贴近基础率 X%"，并注明需要自控努力。
5. **输出 + 边界声明**："锚在基础率 ≠ 免疫代表性偏差"。
   - 完成标准: 三项产出与声明齐备。

---

## B — 边界 (Boundary) ★

### 硬边界：知道偏差 ≠ 能避免（不可省略）

依据 verified.md 全局边界总则：ch1 "you cannot decide to see the lines as equal, although you know they are"；ch17 "teaching psychology is mostly a waste of time"，学生 "quietly exempt themselves"；ch24 "I am not optimistic"；结语 "System 1 is not readily educable"。ch14 中连统计训练有素的受试者与精通统计的 Robyn Dawes 都先按相似度作答，说明"知道基础率"与"在个案中用基础率"是两回事。本卡只能提供两问纪律，不能保证用户在下一个生动故事面前不忽略基础率。

### 不要在以下情况使用此 skill

- 类别边界本身不明确或基础率完全不可得（此时先转 `outside-view` 找参考类，或直说无法给概率）。
- 用户要判断的是连续量的极端预测（转 `regression-correction`）。
- 用户只要集合包含关系的逻辑判定（转 `conjunction-check`，其作为 router 附属本卡语境）。
- 证据诊断性无从估计且来源可靠：此时停在基础率，不要硬算。

### 作者在书中警告的失败模式

- x08：代表性压倒基础率——连 "sophisticated participants (including authors of two statistical textbooks)" 也中招。
- WYSIATI：除非立即拒绝证据（判定来自说谎者），否则系统 1 会自动把描述当真；"Don't expect this exercise of discipline to be easy—it requires a significant effort of self-monitoring and self-control."
- 来源不可靠时仍加工：作者明说 "the little evidence you have is not trustworthy, so the base rates should dominate your estimates."

### 作者的盲点 / 时代局限（阶段 0 批判节）

- **数学细节缺口**：作者明说书中不给通用公式，只给整数示例（NR-2）；本卡不得脑补通用 Bayes 公式细节。
- **刻板印象的规范张力**：作者把刻板印象视为中性心理学机制，同时承认反对刻板印象的社会规范值得付出准确性代价；使用本卡时须显式声明这是规范选择，不是 accuracy 承诺。
- **WEIRD 样本**：Tom W 的刻板印象来自特定年代的美国大学生；四十年后作者已承认职业刻板印象变化不大，但这仍是样本依赖的观察。

### 容易混淆的邻近方法论

- `conjunction-check`（f06）：集合逻辑特例，router 归本卡语境。
- `base-rate-causal`（x10）：基础率类型判别，先于本卡。
- `small-numbers-check`（p07）：样本量结构问题。
- `regression-correction`（f07）：连续量预测校正。
