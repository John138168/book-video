# 可得性偏差诊断流程

## R — 原文 (Reading)

> "We defined the availability heuristic as the process of judging frequency by 'the ease with which instances come to mind.'... You can discover how the heuristic leads to biases by following a simple procedure: list factors other than frequency that make it easy to come up with instances. Each factor in your list will be a potential source of bias."
>
> 自译：我们把可得性启发法定义为用"实例进入脑海的容易程度"来判断频率的过程……要发现这个启发法如何导致偏差，可以照一个简单程序做：列出除频率之外、能让实例容易冒出来的因素。你列出的每一项都是潜在的偏差来源。
>
> — Daniel Kahneman, Part II ch12 The Science of Availability

---

## I — 方法论骨架 (Interpretation)

这张卡处理"我最近总听到，所以它一定很常见"这类判断。

机制是一次替代：用户想估计的是某类事的频率或概率，实际报告的是"例子浮上脑头的顺畅程度"。这两件事不是一回事，但系统 1 不做区分。

作者给的程序非常朴素：把例子容易想起来的非频率原因列成清单——显著性、戏剧性、个人经历、媒体覆盖、近期事件。每列一项，就得到一个偏差的方向和来源。

后期修正更精确：真正起作用的往往不是"想得起很多"，而是"无法解释的不可得性"——被要求列 12 个自己果断的例子却列不满，于是推断自己并不果断；流畅度低于预期本身成了信号。

诊断的产出不是"真实频率是多少"，而是"哪些因素污染了印象"。若拿得到客观统计就用它替换，拿不到就降低置信度，绝不虚构精确数字。

在社会层面，同样的机制会经媒体—公众—再报道—政策重排形成可得性 cascade；那是另一层诊断对象，不是个体能靠清单消除的。

---

## A1 — 应用示例 (Application Example)

### 示例 1: 死因估计与媒体覆盖（书中转述研究）
- **类型与来源**: 转述他人研究（Slovic 等），Part II ch12 The Science of Availability / ch13 Availability, Emotion, and Risk；对应 c12。
- **问题/输入**: 让受试者估计各种死因的频率，媒体对这些死因的报道量差异很大。
- **方法论的使用**: 把"例子容易想起"非频率化——列出媒体报道量、新颖性、凄惨程度、个人接触经验；这些每一项都能让某死因被高估，而与真实死亡率无关。
- **结论**: 频率判断被媒体报道系统性扭曲；世界在脑中的图景不是现实的精确复制。
- **结果**: 原书报告 "estimates of causes of death are warped by media coverage"，且报道本身偏向新颖与凄惨；作者同时说明 Slovic 与 Sunstein 对"该如何应对公众情绪"存在真实分歧（见 B 段）。

### 示例 2: 配偶贡献估计合计超过 100%（书中转述研究）
- **类型与来源**: 转述他人研究，Part II ch12（同一 c12 的第二例）。
- **问题/输入**: 夫妻各自回答"你在保持家里整洁上贡献了百分之多少"，以及倒垃圾、发起社交等同类问题。
- **方法论的使用**: 识别非频率因素——自己的努力比对方的记得更清楚，提取流畅度不同。
- **结论**: 自评贡献合计应超过 100%，是可得性偏差而非自利偏差（连"造成争吵"的贡献也被高估）。
- **结果**: 原书报告自评贡献 "added up to more than 100%"；并指出协作团队中普遍存在" everyone has done more than their share"的感受。

---

## A2 — 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 用户说"最近飞机失事特别频繁"，依据只是近两周看到三条新闻。
2. 某类犯罪、疾病或事故被密集报道后，用户觉得它"到处都是"并据此要求资源倾斜。
3. 团队复盘时每个人都觉得自己贡献最多，或都觉得别人没尽力。
4. 风险沟通中要用"恐怖袭击 vs 交通事故"之类对比说服公众。
5. 用户被要求"列举若干例子"后，对自己的性格或能力做出判断（如列出 12 个不果断的例子后反而觉得自己果断）。

### 语言信号（用户的话里出现这些就应激活）

- "最近老看到……" / "I keep seeing stories about…"
- "感觉到处都是" / "it feels like everyone / it's everywhere"
- "媒体天天在报" / "the media won't stop talking about it"
- "我身边就有好几个" / "it happened to someone I know"
- "到底常不常见" / "how common is it really?"

### 与相邻能力的区分（阶段 2 初稿，阶段 3 回填）

- 与 `cognitive-ease-audit`（f02）的区别：f02 审计"这个说法是不是被流畅感抬高了可信度"（真值/好感）；本卡诊断"这类事有多常见"（频率）。
- 与 `small-numbers-check`（p07）的区别：p07 看的是样本量结构导致的极端结果；本卡看的是实例提取的难易。两者可叠加，但产出不同。
- 与 `system1-speedbump`（f01）的区别：f01 是"要不要减速"的元判断；WYSIATI 是共同机制，本卡是其"缺失证据追问"的具体落点。
- 与 `base-rate-causal`（x10）的区别：x10 判基础率是统计的还是因果的；本卡判印象是否被显著性污染。

---

## E — 可执行步骤 (Execution)

**必需输入**: 用户的频率/概率主张；主张的依据（个人经历、新闻、身边例子等）；能否取得客观统计。缺"依据来源"时先询问，不把"我觉得"当作输入数据。
**交付物与完成标准**: 非频率因素清单（显著性 / 戏剧性 / 个人经历 / 媒体覆盖 / 近期事件）；一个替换后的客观频率，或一条"降低置信度、不给精确数"的结论。

1. **把印象写成频率陈述**：明确"用户认为 X 有多常见/多可能"。
   - 完成标准: 陈述含对象与大致频率量级。
2. **列非频率因素**：逐项标注五项来源是否让例子更容易冒出来。
   - 完成标准: 五项各有判断；至少写出一项具体证据（如"近两周三条新闻"）。
3. **尝试取客观频率**：查官方统计、行业数据或可核验样本。
   - 完成标准: 取到则记录来源与口径；取不到则明确写"未取到"。
   - 判停条件: 取到客观数据 → 跳到步骤 5，用其替换印象。
4. **降级而非编数**：取不到时写"印象不可作频率，需查官方统计"，并降低置信度。
   - 完成标准: 结论中无任何虚构的概率数值。
5. **输出清单 + 结论 + 边界声明**："列出偏差来源 ≠ 消除可得性"。
   - 完成标准: 清单、结论、声明三项齐备。

---

## B — 边界 (Boundary) ★

### 硬边界：知道偏差 ≠ 能避免（不可省略）

依据 verified.md 全局边界总则：ch1 "you cannot decide to see the lines as equal, although you know they are"；ch17 "teaching psychology is mostly a waste of time"，学生 "quietly exempt themselves"；ch24 "I am not optimistic"；结语 "System 1 is not readily educable"。本卡能列出"哪些因素让例子容易想起"，但不能让人不再被显著性牵动。作者自述在公交车旁仍会因恐怖意象加速离开："System 1 cannot be turned off"（ch30），并承认 "it is difficult to reason oneself into a state of complete calm"（ch12）。任何"诊断过就不会高估"的表述都不成立。

### 不要在以下情况使用此 skill

- 已经有可靠客观频率且用户只是查询数据（直接给数据，不必诊断偏差）。
- 用户要做的是概率的后验计算（转 `representativeness-bayes`）或样本量检查（转 `small-numbers-check`）。
- 纯粹的个人偏好与审美表达，其中"容易想到"本身就是价值来源。

### 作者在书中警告的失败模式

- x07：可得性 cascade——媒体—公众情绪—再报道—政策资源重排；"availability entrepreneurs" 刻意维持担忧流。社会层机制不能靠个体清单消除。
- 情感启发法：好恶同时污染收益与风险的信念；ch13 中 Slovic 与 Sunstein 的分歧，作者说 "Both are eminently sensible, and I agree with both"——情绪并不全是错误。
- "无法解释的不可得性"：被要求列 12 个例子却列不满，流畅度下降本身会制造反向偏差（Schwarz 实验）。

### 作者的盲点 / 时代局限（阶段 0 批判节）

- **WEIRD 样本**：全书未见对西方受教育样本过度代表的反思；死因估计、配偶贡献等研究的可推广性书中未讨论。
- **2011 年前证据**：可得性 cascade 的政策案例（Love Canal / Alar）在书中带有政策热潮期立场，长期效果与伦理争议未被检验。
- 作者对社会层情绪的态度并不中立（既受 nudge 乐观影响，又承认民主决策 inevitably messy），清单不应被包装成"专家说了算"的工具。

### 容易混淆的邻近方法论

- `cognitive-ease-audit`（f02）：加工流畅 → 真值/好感；本卡 → 频率。
- `small-numbers-check`（p07）：抽样波动 → 极端结果；本卡 → 提取流畅。
- `representativeness-bayes`（f05）：相似度 → 概率；本卡不计算后验。
- `conjunction-check`（f06）：集合包含关系；与例子是否容易想起无关。
