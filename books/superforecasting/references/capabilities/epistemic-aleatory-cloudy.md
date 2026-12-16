## R — 原文 (Reading)

> "Epistemic uncertainty is something you don't know but is, at least in theory, knowable... Aleatory uncertainty is something you not only don't know; it is unknowable... When they sense that a question is loaded with irreducible uncertainty—say, a currency-market question—they have learned to be cautious, keeping their initial estimates inside the shades-of-maybe zone between 35% and 65% and moving out tentatively."

自译：认知型不确定性是你还不知道、但至少在理论上可以知道的东西……偶然型不确定性是你不仅不知道、而且根本不可知道的……当超级预测者感到一个问题充满不可约的不确定性——比如汇率问题——他们学会了谨慎：把初始估计留在"也许"的灰色区间 35% 到 65% 之内，再试探性地向外移动。

— Philip E. Tetlock & Dan Gardner, *Superforecasting*，Ch6「Superquants?」L1550；另参 Ch11 L2672。2015 初版英文原版。

---

## I — 方法论骨架 (Interpretation)

"我不知道"有两种，payoff 完全不同。一种是没有答案但答案存在：再拆机制、再找数据，原则上能缩小——作者叫 epistemic（认知型），对应钟表端。另一种是没有答案而且答案本来就不存在：世界本身在这件事上就是随机的，再多专家也只能给出季节平均——作者叫 aleatory（偶然型），对应云状端。

分类不是哲学消遣，它直接决定两件事。第一，决定你把精力花在哪：epistemic 主导的问题值得继续侦查（走假设树、基准率），aleatory 主导的问题再多的阅读也压不窄，硬压只会得到伪精确。第二，决定初始概率放在哪：当问题充满不可约不确定性，先把初始估计关在 35%–65% 的灰色带，只有出现真正有诊断性的信息才谨慎外移。

这张卡因此是一个**开局约束**，不是永久封顶，也不是遇到难题就摊手。作者明说这类边界"很难测量"（tricky to measure），实际判断常是混合型；而且带注意事项的原则不能当铁律用。

---

## A1 — 应用示例 (Application Example)

### 示例 1：神秘机器 vs 一年后的费城天气（个人轶事／类比，Ch6 L1550）
- **输入/问题**：两个都叫"我不知道"的情形——预测一台神秘机器怎么运转；预测费城一年后的今天是否下雨。
- **执行**：问"理论上能不能把机制拆开、把不确定性压掉"。机器：工程师可以撬开研究明白，是钟表式挑战；天气：无论多少优秀气象学家、无论多想赢，都超不过季节平均值。
- **结论/结果**：前者是 epistemic（可知），后者是 aleatory（不可知）；"aleatory 确保生活永远有惊喜，无论计划多仔细"。原文的机器例子没有给出实际拆解结果。

### 示例 2：汇率题的灰色带（个人轶事，Ch6 L1550）
- **输入/问题**：作者举"currency-market question"作为"充满不可约不确定性"的典型。
- **执行**：超级预测者识别到云的密度后，不试图给出 90% 或 5% 的精确断言，而把初始估计留在 35%–65% 之间，随后只在有诊断性信息时试探性外移。
- **结论/结果**：越"云"的前景，越难打败扔飞镖的黑猩猩。**具体题目与最终概率原文未说明**——这是作者对做法的概述，不是一场可复算的例题。

### 示例 3：黑天鹅识别能力的诚实回答（个人轶事／作者自承，Ch11 L2672）
- **输入/问题**：第一届 IARPA 锦标赛是否告诉我们超级预测者擅长识别灰天鹅／黑天鹅？
- **执行**：作者拒绝把"没测到"当成"测出不行"或"测出很强"。
- **结论/结果**："They may be as clueless as anyone else—or astonishingly adept. We don't know."——承认这是无法从现有赛制判定的一类不确定性，而不是硬给一个结论。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 别人逼你对汇率、单次随机事件或纯运气成分很重的判断给出"精确"概率。
2. 团队把"现在没数据"当成"以后也算不出"，投入大量调研去压一个本质上不可压的不确定性。
3. 风险评估里一个明显充满偶然性的判断被某个人报成 95%，你要判断这是否伪精确。
4. 争论"这件事到底能不能预测"——典型的钟表／云二分陷阱，需要改问不确定性来自哪里。
5. 你想用"这只是运气"一句话否定全部分析，或反过来用详尽分析否认运气。

**语言信号（中英双写）：**
- "这纯属随机 / 看运气 / 谁说得准" / "it's pure luck / random / nobody can tell"
- "数据不够所以根本算不出" / "we don't have the data so we can't know"
- "到底能不能预测" / "can this be predicted at all"
- "给我一个准数" / "give me an exact number"
- "这么准的模型怎么还会错" / "how can a model this precise be wrong"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `clock-cloud-diagnosis`（v01）不同：v01 问"预测什么、多久、什么条件下"来定位领域可预测性；本卡问"这份不知道是缺信息还是世界本身随机"，并给初始概率边界。
- 与 `numerical-shades-of-maybe`（v15）不同：v15 是表达刻度纪律（永不 100%、写补集、细分），本卡决定这个数字该不该进 35–65 灰区；先 v16 后 v15。
- 与 `fat-tail-resilience`（v26）不同：v26 处理极低概率高后果的尾部与后果链，本卡处理"不确定性来源的类型"；尾部事件可同时是 aleatory 与高后果。
- 与 `define-scoreable-question`（v04）不同：v04 改问题使其可判定，本卡在问题可判定之后判断其不确定性的性质。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①带时限的命题；②"我不知道什么"的逐条清单；③每条不确定性能否通过更多数据／机制拆解消除的初判；④是否已有具诊断性的信息；⑤可查的同类基准率（若有）。若第②③项完全空白，先问清楚再分类，不要默认 epistemic。

**交付物与完成标准**：一行分类结论（epistemic 主导／aleatory 主导／混合并说明比例）＋初始概率区间（aleatory 主导时须落在 35–65）＋一张"外移条件"清单＋一句"类型边界本身模糊"的提示。

1. **列出"我不知道什么"**。逐条写清缺的是什么（数据？机制？还是世界本身没定？）。完成标准：至少一条，且每条是名词性缺口而非情绪判断。
2. **逐条贴标签**。问"理论上能否通过更多数据或拆解消除"：能→epistemic；不能→aleatory。完成标准：每条有标签，允许"不确定／混合"。
3. **判主导类型**。完成标准：明确写出"以 X 为主"。
   - **判停点**：若 epistemic 主导，转 `hypothesis-pathways-tree`（v11）／`outside-view-first`（v10）去缩小不确定性，本卡的灰区约束不适用，结束本流程。若 aleatory 主导或混合，继续步骤 4。
4. **把初始估计放进 35%–65%**。完成标准：写出一个灰区内的数字，并标注"初始／未外移"。
5. **列出外移条件并限制外移**。只有出现诊断性信息（用 v18 的两问判断）才向外移动，记录证据与幅度（用 v17 的小步规则）。完成标准：每条外移附证据来源与 Δ；无证据则明确写"不外移"。
6. **输出**并附一句作者边界："it's a tricky thing to measure"（L1550）；灰区是开局约束，不是永久封顶。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：纯 epistemic 问题（有可查数据、机制可拆，走 v10／v11）；需要的是韧性规划而非概率（走 v07／v26）；已经过多轮更新的成熟判断（灰区只约束"初始"）；把"不可知"当成放弃分析的借口——作者强调存在真实但有限的可预测口袋。

**作者在书中警告过的失败模式**：
- 把 aleatory 当 epistemic 硬压："no matter how many great meteorologists you consult, you can't outguess the seasonal averages"（L1550）——超不过季节平均，再精细也是伪精确。
- 把 epistemic 当 aleatory 逃避侦查：作者把内视定义为"an investigation, not an amble"（L1244），缺数据不等于不可知。
- 把初始灰区当永久封顶：L1550 明说是"initial estimates"且"moving out tentatively"；真正诊断性信号出现时该跳则跳（L1892）。
- 三档旋钮关不掉，知道错觉也关不掉（L1481、L2600）。

**作者自承的边界（回原文行号）**：
- 类型边界本身"a tricky thing to measure"（L1550）；现实问题常是混合型，本卡不给精确分界线。
- 温和黑天鹅定义下："We don't know, and shouldn't fool ourselves that we do."（L2672）。
- 单次概率不可判定："we can't do that, so we can't know."（L542；L544–550 续论）。
- 校准跨情境迁移很差："judgment calibrated in one context transfers poorly, if at all, to another."（L2036）。
- "no magical formula, just broad principles with lots of caveats"（L1901）。
- "Is misery the price of accuracy? I don't know."（L1658）——接受不可约不确定性在心理上并不轻松。

**2015 时代局限与 GJP 外部效度**：区分 epistemic／aleatory 是哲学概念，作者的证据是 IARPA／GJP 短期地缘题上的观察（汇率题仅为举例，未做系统实验）；样本为自我选择志愿者、奖励为礼品券与声望、无真钱赌注，且"far from a randomly selected sample"（L1040–1044）。跨制度、跨时间跨度的不确定性分类是否稳定未验证。2015 后数据可得性变化与 LLM 对"可知／不可知"边界的冲击"未见于原书"。

**容易混淆的邻近方法论**：`clock-cloud-diagnosis`（v01）判领域可预测性；`numerical-shades-of-maybe`（v15）管表达刻度；`fat-tail-resilience`（v26）管尾部后果链；`outside-view-first`（v10）才是压 epistemic 不确定性的正道。
