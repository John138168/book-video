# 统计基础率与因果基础率的区分

## R — 原文 (Reading)

> "The cab example illustrates two types of base rates. Statistical base rates are facts about a population to which a case belongs, but they are not relevant to the individual case. Causal base rates change your view of how the individual case came to be."
>
> "Statistical base rates are generally underweighted, and sometimes neglected altogether, when specific information about the case at hand is available. Causal base rates are treated as information about the individual case and are easily combined with other case-specific information."
>
> 自译：出租车例子说明有两种基础率。统计基础率是关于某案例所属总体的事实，与这个具体个案无关；因果基础率则改变你对「这个个案是如何产生的」的看法。当手头有个案信息时，统计基础率一般被低估甚至完全忽略；因果基础率却被当作个案信息，很容易与其他个案证据合并。
>
> — Daniel Kahneman, Part II ch16 Causes Trump Statistics（g11 术语支撑，causal 借自 Ajzen）

---

## I — 方法论骨架 (Interpretation)

同样的数字，换一种说法就从「被忽略的背景」变成「有力的个案证据」。差别不在数字，而在它被编码成哪种基础率。

统计基础率回答「这类个案在总体中占多少」，它不说明眼前这一件是怎么发生的；因果基础率回答「这类原因在总体中造成多少结果」，它改变对个案成因的看法，因此可以合法地并入个案判断。书中用数学等价的出租车两版本演示：15% 蓝车是统计事实，无法与「这辆肇事车为什么撞人」形成故事，于是被忽略；改成「绿车司机鲁莽、酿成 85% 事故」，同一数字变成因果故事，立刻被采用。

操作上输出三个标记：基础率类型（统计/因果）、是否被因果故事或回归误读、是否需要在敏感场景显式声明「把群体统计当统计事实是规范选择」。

与相邻能力分工明确：本卡判类型，`representativeness-bayes`（f05）用基础率 + 诊断性算后验，`regression-correction`（f07）用四步法校正连续量极端预测。三者互不吞并。书里没有给出「何时群体统计可读作因果」的通用判据，这是硬缺口，不伪造公式。

---

## A1 — 应用示例 (Application Example)

### 示例 1: 出租车两版本（x10 主案例，Part II ch16）
- **类型与来源**: 书中转述的贝叶斯问题，Part II ch16 Causes Trump Statistics；x10 的 source_evidence 主案例。
- **问题/输入**: 城中 15% 出租车为蓝车；目击者称肇事车是蓝车，可靠性一般。版本一只给「15% 蓝车」；版本二说「绿车司机酿成 85% 事故」，数学上等价。
- **方法论的使用**: 标版本一为统计基础率（总体事实，不说明本案成因）→ 指出它不能单独推翻目击证词；标版本二为因果基础率（鲁莽是可并入个案的因果事实）→ 输出类型标记与误读提示。
- **结论**: 数字相同、心理处理不同；统计版被忽略，因果版被高估。
- **结果**: 原书报告第一版多数人忽略基础率、第二版判断接近贝叶斯解（41% 蓝车，因绿车基础率略极端于证人可靠性）。

### 示例 2: 肾癌县与小样本极端（转述研究，c09）
- **类型与来源**: 转述他人研究，Part II ch10 The Law of Small Numbers；对应 c09。
- **问题/输入**: 某县肾癌率全国最低，报道归因为特殊饮食；另见小学校与两医院的例子。
- **方法论的使用**: 先查样本量 → 极端值可由抽样波动解释 → 标记「统计基础率被因果故事覆盖」→ 暂缓因果解释。
- **结论**: 小样本极端不是稳定规律，更不是因果证据；有解释不等于有原因。
- **结果**: 原书报告这些极端值被反复「解释」；未给统一波动区间，精确计算需另行核对。

### 示例 3: Nisbett–Borgida 帮助实验（转述研究，c15）
- **类型与来源**: 转述他人研究，Part II ch16 The Social Costs of Hindsight；对应 c15（同时承载 B 段「教学无效」依据）。
- **问题/输入**: 先给受试者群体统计（如多数人未施助），再给一个具体情境与个案描述。
- **方法论的使用**: 观察统计事实是否改变对个案的判断 → 标为「统计基础率被个案故事吞掉」→ 记录教学无法修正的失败模式。
- **结论**: 明确的统计事实很难改变个案判断；这既是 x10 的 A1，也是「知道偏差≠能避免」的证据。
- **结果**: 原书据此引出 ch17 标题式结论 "Can Psychology be Taught?" 与 "teaching psychology is mostly a waste of time"；具体效应量未说明。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 有人用「某群体只占 15%」反驳具体证词或个案证据。
2. 同一统计数字被改述成「某群体造成多少事故/损失」后，团队态度立刻改变。
3. 小样本极端（某县、某校、某医院）被配上因果故事。
4. 刻板印象式论证出现，需要区分「关于总体的事实」与「关于个案成因的断言」。
5. 不确定该用基础率算后验、还是该做回归校正、还是只需标类型。

### 语言信号（用户的话里出现这些就应激活）

- "他们只占 15%，所以不可能是他们" / "only 15% of them—so it can't be one of them"
- "这个群体的人就是鲁莽" / "that group causes most of the accidents"
- "某县发病率最低，肯定是饮食" / "the county with the lowest rate must have a special diet"
- "统计上如此，但这个人不一样" / "statistics aside, this case is different"
- "这是基础率还是因果" / "statistical or causal base rate?"

### 与相邻能力的区分（阶段 2 初稿，阶段 3 回填）

- 与 `representativeness-bayes`（f05）的区别：f05 用「基础率 + 证据诊断性」算后验概率；本卡只判基础率类型与误读，不做后验计算。
- 与 `regression-correction`（f07）的区别：f07 用基线均值 + r×距离校正连续量极端预测；本卡处理类别基础率被因果故事覆盖。
- 与 `small-numbers-check`（p07）的区别：p07 先查样本量是否足以支撑解释；本卡查该统计被当成哪种基础率，二者可串联。
- 与 `system1-speedbump`（f01）的区别：f01 判断要不要慢下来；本卡在慢下来之后给出类型标记。

---

## E — 可执行步骤 (Execution)

**必需输入**: 争议中的统计数字及其表述原文；它描述的总体与当前个案；个案证据（证词、测量结果）；场景是否涉及敏感群体属性。缺原文表述时先索取，不得按记忆改写。
**交付物与完成标准**: 基础率类型标记；因果故事/回归误读提示；敏感场景的规范选择声明；转介建议。

1. **登记原文表述**：原样抄录数字与句子，保留「占总体」还是「造成结果」的措辞。
   - 完成标准: 原句在场，且标明来源。
2. **判类型**：问「这句话说明个案属于哪个总体，还是说明个案如何产生」。
   - 完成标准: 输出「统计基础率 / 因果基础率 / 无法判断」三选一，并给理由。
3. **查误读**：检查因果故事是否压过统计事实，或极端值是否被当成因果而非回归。
   - 完成标准: 逐条写出误读线索；无则标「无」。
4. **查样本量**：若极端值来自小样本，先按 `small-numbers-check` 核对波动。
   - 完成标准: 样本量已知或标「缺失，不可解释」。
5. **声明规范选择**：敏感场景显式说明「把群体统计当统计事实」是规范选择，不承诺准确率。
   - 完成标准: 声明出现在结论段。
6. **转介**：需要后验计算转 `representativeness-bayes`；需要连续量预测打折转 `regression-correction`。
   - 完成标准: 给出明确的下一步能力名与分工说明。

---

## B — 边界 (Boundary) ★

### 硬边界：知道偏差 ≠ 能避免（不可省略）

依据 verified.md 全局边界总则：ch1 "you cannot decide to see the lines as equal, although you know they are"；ch17 "teaching psychology is mostly a waste of time"；ch24 "I am not optimistic"；结语 "System 1 is not readily educable"。c15 的 Nisbett–Borgida 研究正是证据：明确的统计事实摆在面前，受试者仍按个案故事判断；作者自己教统计学却说自己 "was not a good intuitive statistician"（ch10）。本卡能标记类型，不能让高明的因果故事失去吸引力；任何「分清两类基础率就不会被带偏」的说法都不成立。

### 硬边界：统计/因果基础率判别无通用判据（NR-B1）

书中只给出两种基础率的定义与两版出租车对照，没有给出「何时群体统计可以合法读作因果」的通用判别式。本卡的第 2 步是限定范围内的标记规则：若语句描述个案所属总体的比例，标统计；若语句改变「本案如何产生」的看法，标因果；无法判断就如实写「无法判断」，绝不脑补公式或阈值。阶段 1.5 已把该缺口记入 NR-B1，并规定本卡与 `representativeness-bayes`（算后验）、`regression-correction`（连续量校正）三方分工，不得互相吞并。敏感场景中「把群体统计当统计事实」本身是规范选择， 带有社会代价，不是在追求更高准确率。

### 不要在以下情况使用此 skill

- 用户需要的是后验概率数值（转 `representativeness-bayes`）或回归校正（转 `regression-correction`）。
- 问题只关乎样本量是否足够（转 `small-numbers-check`）。
- 纯低赌注、没有群体统计与个案证据冲突的判断。
- 用户要求给出「因果基础率的通用判据」——如实回答书中没有，不编造。

### 作者在书中警告的失败模式

- ch16：因果故事压倒统计事实——统计基础率被忽略，因果基础率被轻易并入个案。
- c09：小样本极端被配上因果故事；「有解释但无原因」。
- c15：统计事实难改个案判断，且心理学教学若不制造个案惊讶几乎无效。
- ch14：统计训练有素的受试者在 Tom W 任务中仍按相似度排序，忽略基础率。
- g11：causal 一词借自 Ajzen，术语归属须在 GLOSSARY 保留来源标注（NR-B5）。

### 作者的盲点 / 时代局限（阶段 0 批判节）

- 判别无通用判据（NR-B1）——这是原书的沉默，不是本卡的疏漏；不伪造判据。
- 作者对刻板印象持中性心理学立场，同时承认反对刻板印象的社会规范值得付出准确性代价；本卡在敏感场景显式声明规范选择，不假装中立无痛。
- 2011 年前证据与 WEIRD 样本问题书中未系统处理（NR-8）。
- 作者站心理学一侧论战经济学家（ch25/ch33），「人忽略基础率」的叙述不应被读作「所有群体统计都该被机器采用」。

### 容易混淆的邻近方法论

- `representativeness-bayes`（f05）：基础率 + 诊断性算后验。
- `regression-correction`（f07）：四步回归校正。
- `small-numbers-check`（p07）：样本量检查。
- `system1-speedbump`（f01）：雷区减速。
