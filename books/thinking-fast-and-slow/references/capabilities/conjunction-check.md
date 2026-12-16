# 合取谬误的集合逻辑检查（Linda 程序）

## R — 原文 (Reading)

> "Think in terms of Venn diagrams. The set of feminist bank tellers is wholly included in the set of bank tellers... Therefore the probability that Linda is a feminist bank teller must be lower than the probability of her being a bank teller. When you specify a possible event in greater detail you can only lower its probability."
>
> 自译：用维恩图来想。"女权主义银行出纳"这个集合完全包含在"银行出纳"这个集合之中……因此，琳达是女权主义银行出纳的概率必然低于她是银行出纳的概率。当你把一个可能事件描述得更具体时，你只能降低它的概率。
>
> — Daniel Kahneman, Part II ch15 Linda: Less Is More

---

## I — 方法论骨架 (Interpretation)

这张卡只做一件事：把"更像"与"更可能"分开。

当一段描述加上更多细节后，故事会变得更连贯、更好懂，于是人觉得它更可能发生。但概率逻辑恰恰相反：一个事件被限定得越具体，它所属的集合越小，概率只能更低或相等。

执行方法是画集合图。若 A 完全包含在 B 中（每个 A 都是 B），则 P(A) ≤ P(B)，无论描述看起来多贴切。再补一步频数改写：把"哪一个更可能"换成"100 人中有几人"，让包含关系在空间上可见。

作者特别指出，频数格式之所以有效，是因为它让人把人想象成往房间里不同角落分组——"名字以 C 开头的人"显然属于"名字以 A 到 L 开头的人"那一角。

这张卡不计算后验概率（那是 `representativeness-bayes` 的工作），只判包含关系与不等号方向。它也不是在说"具体描述毫无价值"——细节对相似判断有用，对概率判断才是有害的。

阶段 1.6 判定：本卡是代表性判断的特例，降为 router，在 `representativeness-bayes` 语境中调用，不独立成入口。

---

## A1 — 应用示例 (Application Example)

### 示例 1: Linda 女权主义出纳（书中亲历实验，c14）
- **类型与来源**: 卡尼曼与特沃斯基的实验，Part II ch15 Linda: Less Is More；对应 c14。
- **问题/输入**: 给受试者一段描述——Linda 31 岁、单身、坦率、聪明，主修哲学，关心歧视与社会正义，参加过反核示威；再从八个选项中排序，其中包括"银行出纳"与"银行出纳且积极参与女权运动"。
- **方法论的使用**: 画维恩图判定"女权主义银行出纳 ⊂ 银行出纳"；断言 P(前者) ≤ P(后者)；再把问题改写成"100 个像琳达的人里，有几个是银行出纳、几个是女权主义银行出纳"以显化包含关系。
- **结论**: 增加细节只会降低概率；按相似度排序就是在答另一道题。
- **结果**: 原书报告无论按"相似"还是按"可能"排序，受试者都把"女权主义银行出纳"排在"银行出纳"之上，违反逻辑（阶段 0 记约 85%–89%）；另一版本用"100 人中有几人"的频数格式，错误率从 65% 降到 25%。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 用户说"这个选项描述得更具体，所以更可能"，例如在两个假设间做 Choice。
2. 简历、画像或用户故事加了更多修饰语后，被判断为"更像目标客户/更可能成功"。
3. 投资故事越讲越细，团队越觉得靠谱，却没人问集合是否变小。
4. 用户用"更像"回答了"更可能"，或反过来把概率题做成相似度题。
5. 医疗、保险或法律选项中，详略不同的表述让概率判断出现系统反转。

### 语言信号（用户的话里出现这些就应激活）

- "细节越多越可信" / "the more detail, the more likely"
- "可她不只是出纳啊" / "but she's more than just a bank teller"
- "更像 A 还是更像 B" / "which does she resemble more?"
- "这么具体肯定更可能" / "so specific — it must be more probable"
- "把两个条件加起来是不是更可能" / "adding conditions makes it more likely, right?"

### 与相邻能力的区分（阶段 2 初稿，阶段 3 回填）

- 与 `representativeness-bayes`（f05）的区别：本卡只判集合包含与不等号；f05 用基础率与诊断性算后验数值。本卡阶段 1.6 已降为 router，在 f05 语境中调用。
- 与 `cognitive-ease-audit`（f02）的区别：f02 审"顺不顺"的来源；本卡不碰流畅感，只看逻辑。
- 与 `availability-check`（f04）的区别：f04 判频率印象是否被显著性污染；本卡判包含关系。
- 与 `outside-view`（f08）的区别：f08 用同类案例分布做基线；本卡完全不引用外部数据。

---

## E — 可执行步骤 (Execution)

**必需输入**: 两个待比较的事件/描述；明确它们是否互斥、是否存在包含关系；用户是在回答"更像"还是"更可能"。缺包含关系说明时先询问。
**交付物与完成标准**: 一张集合关系图（文字版即可）；一个概率不等式；一版频数格式改写；必要时一条"任务含义澄清"说明。

1. **判关系**：写出 A 与 B 的集合关系——A ⊂ B、B ⊂ A、互斥，或无法判定。
   - 完成标准: 四选一，并给出一句理由（如"每个女权主义银行出纳都是银行出纳"）。
   - 判停条件: 若互斥或无法判定，跳到步骤 5，不做不等式断言。
2. **写不等式**：若 A ⊂ B，断言 P(A) ≤ P(B)。
   - 完成标准: 不等式方向正确，未用"更像"替换"更可能"。
3. **频数改写**：用"100 人中有几人"重述两事件。
   - 完成标准: 两个频数都给出，且明显体现包含关系。
4. **澄清任务含义**：若用户按"更像"排序，先问清是要 similarity 还是 probability。
   - 完成标准: 明确记录用户所答的是哪一个；若不确定，标注"任务歧义，不判定对错"。
   - 注: probability/plausibility 歧义是作者自陈的争议点（needs-review NR-6）。
5. **输出 + 边界声明**："识别包含关系 ≠ 免疫细节诱惑"。
   - 完成标准: 关系图、不等式、频数改写、声明齐备。

---

## B — 边界 (Boundary) ★

### 硬边界：知道偏差 ≠ 能避免（不可省略）

依据 verified.md 全局边界总则：ch1 "you cannot decide to see the lines as equal, although you know they are"；ch17 "teaching psychology is mostly a waste of time"；ch24 "I am not optimistic"；结语 "System 1 is not readily educable"。ch15 中作者与 Amos 曾"so certain"受试者会注意到两个选项的关系，结果没有；日后即便知道规则，细节带来的连贯感仍会自动推高"更像"的判断。本卡只能给出不等号与频数改写，不能让人停止觉得具体故事更可信（x09：Gould 的 "but she's more than just a teller"）。

### 不要在以下情况使用此 skill

- 用户要的是概率数值而非集合逻辑（转 `representativeness-bayes`）。
- 两个事件互斥、没有包含关系（本卡的不等式不适用）。
- 用户明确请求的是叙事质量、 plausibility 或创意评价——此时"细节更多"是正当目标。
- 用户要判断连续量的极端预测（转 `regression-correction`）。

### 作者在书中警告的失败模式

- x09：合取谬误——明知逻辑挡不住故事；识别 ≠ 免疫。
- 任务歧义：ch16 承认批评者指出受试者可能把 "probability" 理解成 "plausibility"，并称这是 "a small dent in the credibility of our approach among scholars in the field"；本卡不替用户消除该歧义。
- 频数格式有效但不万能：作者说明"how many?"让空间分组可见，"what percentage?"则不然；换格式不是逻辑教育。

### 作者的盲点 / 时代局限（阶段 0 批判节）

- **probability/plausibility 争议未彻底排除**（NR-6）：作者未能在书中证伪"任务理解歧义"这一替代解释。
- **WEIRD 样本**：Linda 的刻板印象依托 1980 年代美国大学生语境；作者在书中自嘲选项已显老旧。
- **2011 年前证据与学术立场**：合取谬误是心理学家与经济学家论战的核心证据之一，作者承认自己站在心理学一侧。

### 容易混淆的邻近方法论

- `representativeness-bayes`（f05）：父能力，算后验；本卡是其 router 特例。
- `cognitive-ease-audit`（f02）：流畅性审计，与集合逻辑无关。
- `small-numbers-check`（p07）：样本量问题。
- `framing-architecture`（f17）：表述改变偏好，不是逻辑包含关系。
