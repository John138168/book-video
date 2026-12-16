## R — 原文 (Reading)

> "The first thing they would do is find out what percentage of American households own a pet."
>
> "So let's say it's at least 20%. But the probability can't be 100% ... So let's say the probability cannot be higher than 80%. That's a big range. The midpoint is 50%. So that outside view can serve as our starting point."

自译：他们要做的第一件事，是查清美国家庭养宠物的比例。／这么说吧，概率至少 20%，但不可能到 100%……那就设定不超过 80%。区间很大，中点是 50%。这个外部视角就可以当作起点。

— Philip E. Tetlock & Dan Gardner, *Superforecasting: The Art and Science of Prediction*，第5章 Supersmart?（L1211 先查基准率；L1223 收窄到独栋住宅 73%；L1229 无数据上下界夹逼取中点；L1235 有意义之锚）。附录戒律3（L3062 "Nothing is 100% 'unique'"）。2015 英文初版（uncorrected eBook，引文为原文摘录+自译，未用中译本）。

---

## I — 方法论骨架 (Interpretation)

这张卡给"判断一个具体个案"立了一条硬顺序：先看它所属的类别通常如何，再回头看它自己，而不是一上来就钻进个案细节。

人天然被生动细节吸引，从个案起步会让一个可能毫无意义的数字成为锚，而人又系统性调整不足——坏锚决定坏估计。外部视角反过来：先问"这类事在这种情形下多久发生一次"，找到基准率（美国家庭养宠物 62%），再收窄到最相似的子类（独栋住宅 73%）作为更贴切的起点。找不到任何数据时也不许跳过：给出一个可辩护的下界和上界（至少 20%、不超过 80%），承认"区间很大"，取中点 50% 当粗锚，并明说这是主观夹逼而非查来的数据。

有了这个有意义的外锚，才进入内部视角——用个案独有的信息小幅上调或下调。顺序不可颠倒：先细节后基准率，等于让叙事替你选锚。产出是"基准率／收窄后的子类／夹逼区间中点 → 外锚 → 内视修正"的可追溯链条，而不是一个凭故事强度蹦出来的数。

---

## A1 — 应用示例 (Application Example)

### 示例 1：Renzetti 一家养宠物（个人轶事／示意性例子，第5章 L1193–L1235）
- **输入/问题**：判断"住在 84 Chestnut Avenue 的 Renzetti 一家养宠物吗？"人们会从这家的细节编故事，作者要求超级预测者先不动细节。
- **执行**：①查基准率——美国家庭养宠物约 62%；②收窄——独栋住宅比公寓更适合养宠物，改用独栋住宅的 73% 作起点；③从这里才转入内视，用个案信息修正。
- **结论/结果**：作者称 73% "probably be a better bet as our starting point"——用更贴近的类别做锚，而非宣称最终概率。这是示范性例子，书中未给出这户人家的真实结果。

### 示例 2：无数据时的夹逼（个人轶事／示范，第5章 L1229）
- **输入/问题**：阿拉法特遗体调查题在完全查不到"这类开棺调查多久检出毒物"的基准率时，如何起步？
- **执行**：明说"I don't know and there is no way to find out"，但仍给出可辩护边界：既然法院与法医认为值得开棺，概率"至少 20%"；若证据早已确凿则下葬前就会查出，故"不超过 80%"；区间很大，取中点 50% 作外锚。
- **结论/结果**："So that outside view can serve as our starting point."——这是主观夹逼，不是数据，但好过让随机数字或生动故事当锚。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 估项目工期／预算，团队只谈"我们这次情况特殊"，却没人问同类项目通常花多久。
2. 判断一个看似独一无二的事件概率（某人是否作案、某创业是否成功），直觉被生动细节牵着走。
3. 规划谬误场景：下属报的工期明显乐观，需要一个机械的外部校正起点。
4. 有人从"这次不一样"的叙事出发拒绝比较类，却说不出这类事在其他地方的频率。
5. 完全没有同类数据时，需要在"不知道"和"硬给个数"之间找一个可辩护的粗锚。

**语言信号（中英双写）：**
- "这次不一样 / 很特殊" / "this time is different / unique case"
- "这类事一般多久发生" / "how often does this sort of thing happen"
- "先看看别人怎么做 / 行业平均" / "what's the base rate / industry average"
- "没数据怎么给概率" / "no data, just give me a number"
- "至少……最多…… / 拍个区间" / "at least X, no more than Y / bracket it"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `hypothesis-pathways-tree`（v11）不同：本卡先给类别基准作为起点；v11 是拿到起点后对个案做假设驱动的侦查，二者是先后关系。
- 与 `outside-inside-synthesis`（v12）不同：v12 进一步把基准率按时间窗折算、按诊断因素调整到单一概率；本卡只负责"从哪里起步"与收窄／夹逼。
- 与 `bracket` 类叶子估法（见 `fermi-unpack` v08）不同：v08 的区间是某个未知量的 90% 置信区间；本卡的夹逼是给"整类事件频率"找起点，两者步骤相似但对象不同。
- 与 `clock-cloud-diagnosis`（v01）不同：v01 判断该不该预测；本卡在已决定预测后规定起步顺序。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①待判个案的描述与判定口径；②可查的比较类（同类事件的总体）及其数据来源；③能收窄到的最相似子类及其样本量；④若无可查数据，用户能否接受"主观夹逼"这一粗锚。数据缺失时先标"不可查"，不得把个案细节当基准率。

**交付物与完成标准**：一条外视链——基准率（含来源）→ 收窄后的子类（含为何更相似）→ 或无数据时的上下界与中点 → 声明"这是起点不是结论"。外锚必须带来源或带"主观夹逼"标签。

1. **冻结细节，问类别频率**：暂不读个案材料，先写"这类事在这种情形下多久发生一次"。完成标准：给出基准率与出处；查不到则显式标"不可查"进入第 3 步。
2. **收窄到最相似子类**：比较独栋 vs 公寓式地筛出更贴近的类别。完成标准：写出收窄理由与子类数值，并注明样本量／代表性风险；不可过度收窄到只剩个案本身。
3. **无数据则夹逼**：给下界（必然高于多少）与上界（必然低于多少），取中点，明说区间很宽且是主观判断。完成标准：上下界各自有可辩护理由，中点被明确标为粗锚。
   - **判停点**：若连可辩护的上下界都给不出，停止给数字，回到 `clock-cloud-diagnosis`（v01）判为当前不可判，不要硬造锚。
4. **以外锚开局，再转内视**：把外锚写在最前，之后才用个案独有信息小幅修正（交 `outside-inside-synthesis` v12）。完成标准：输出保留"外锚→修正"的先后顺序与每一步数值，不允许直接用细节覆盖外锚。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①手上有充分验证的统计模型可直接用（L221 "when you have a well-validated statistical algorithm, use it"）——算法优先，不必用主观外视覆盖；②问题纯属可查事实（L244–L252），交给检索；③已完成归类且只需按时间窗折算与诊断因素调整（直接用 `outside-inside-synthesis` v12）。

**作者在书中警告的失败模式**：
- 锚定与调整不足（L1235）："we typically underadjust, which means a bad anchor can easily produce a bad estimate"，坏锚极易获得，"even one that is obviously meaningless, like one randomly selected by the spin of a wheel"——所以必须从有意义的外锚开局。
- 忽视基准率的实例（L1217）：Noonan 把总统卸任后支持率回升读成重大意义，却没查"总统卸任后支持率总会回升"这一外部视角，意义是幻觉。
- 收窄的代价（L1223）：73% "would probably be a better bet"，作者只说"probably"——收窄牺牲样本量与代表性，不是越窄越准。
- 夹逼是主观的（L1229）："I don't know and there is no way to find out"；20%–80% 的中点是判断不是数据，不得当作查证结果引用。
- 比较类要主动找（L3062）："Nothing is 100% 'unique'"——看似独一无二的事也要 creative search 找比较类，找不到是搜索失败，不是理由。

**时代局限（2015 口径／外部效度）**：证据来自 2011–2014 IARPA／GJP——英美地缘政治短期题、自我选择志愿者（"far from a randomly selected sample"，L1040）、礼品券与声望奖励、无真金赌注。基准率方法在"同类事件足够多"的题上最有效，推广到无历史数据的全新情境只能靠夹逼，而作者自承校准跨情境迁移很差（L2036）。小样本、无对照的类比题（如养宠物示例）只是教学示意，不是计分证据。2015 后 LLM 可即时检索基准率、数据分布漂移等未见于原书，仅作使用者谨慎边界。版本为 2015 uncorrected eBook，正式引用前须与定稿核对。

**容易混淆的邻近方法论**：`hypothesis-pathways-tree`（v11）是外锚之后的个案侦查；`outside-inside-synthesis`（v12）是外锚＋时间窗＋诊断因素的合成计算；`fermi-unpack`（v08）的区间是未知量估法而非类别频率起点。
