## R — 原文 (Reading)

> "your new belief should depend on two things—your prior belief... multiplied by the 'diagnostic value' of the new information."
>
> "Bayes' theorem requires us to estimate two things: 1) how likely are we to see a poor Senate performance when the nominee is destined to fail and 2) how likely are we to see a poor performance when the nominee is bound for approval?"
>
> "But it is not a skeleton key that opens all locks."
>
> "'The only reason I'm at 95% is a report that is clearly failing, so I should ditch the report and make a new forecast.'"

自译：你的新信念应取决于两件事——你的先验信念，乘以新信息的"诊断价值"。贝叶斯定理要求我们估计两件事：1）当被提名人注定失败时，我们看到糟糕的参议院听证表现的概率有多大；2）当被提名人注定会通过时，看到糟糕表现的概率有多大。但它不是一把能开所有锁的万能钥匙。"我之所以在 95%，只因为一份明显正在失效的报告，所以我应该丢掉这份报告，重新做一次预测。"

— Philip E. Tetlock & Dan Gardner, *Superforecasting*，Ch7「Supernewsjunkies?」L1871、L1877、L1889、L1892；另参 L1901。2015 初版英文原版。

---

## I — 方法论骨架 (Interpretation)

这张卡回答"这条新证据该把概率往哪推、推多少"，以及"什么时候不该继续推"。它用贝叶斯的精神，但明说不必真算公式。

第一步是保住先验：你现在相信什么，它是基于什么依据。第二步是估新证据的诊断价值——用两问完成：假设 H 为真时看到这条证据的概率，和 H 为假时看到它的概率。两者相等，证据什么也没告诉你；差得越远，越该推动你。拿不到这两个数字时，先给现状最有利的假设值做压力测试：如果连最有利的假设都撑不住，就该改口。

第三步是破例。小幅更新的默认规则有个前提：赖以更新的依据还在正常工作。当报告本身的预测与现实差距持续扩大，继续在上面微调是错的——要弃用该报告，回到没有它时的起点，重新起算。这一步极易被滥用为"我不喜欢这个结论所以大改"，因此必须先证明依据失效。

产出是更新方向＋幅度＋两问记录；若破例，还要写出"弃用了什么、回到哪里、新起点是多少"。

---

## A1 — 应用示例 (Application Example)

### 示例 1：Jay Ulfelder 与 Hagel 听证（个人轶事，Ch7 L1871–L1883，关键句 L1877）
- **输入/问题**：Chuck Hagel 被提名为国防部长；评论员 Ricks 估他只有 4% 通过机会（即 96% 失败）；随后 Hagel 听证表现糟糕。这条坏表现该让通过概率降多少？
- **执行**：Ulfelder 提出两问：注定失败者听证表现差的概率 vs 注定通过者表现差的概率。两个数字都没有，于是先给 Ricks 最有利的假设："成功者中只有 1/5 表现差，失败者中 19/20 表现差"，代入公式。
- **结论/结果**：即便用对 Ricks 最有利的数字，预测仍从 96% 掉到 83%；Ulfelder 判定 Ricks 估错，Hagel 仍极可能通过。两周后 Hagel 确实获通过。

### 示例 2：Doug Lorch 与失效的北极海冰报告（c21，个人轶事，Ch7 L1889–L1898，关键句 L1892）
- **输入/问题**：Lorch 因一份北极海冰报告把该题推到 95% 是；几天后他对照最近数据及过去十二年数据，发现报告预测与现实之间的差距持续扩大。
- **执行**：他没有按"小幅更新"逐步下调，而是判定依据本身失效："我之所以在 95%，只因为一份明显正在失效的报告。"于是弃用报告，回到初始 55%。
- **结论/结果**：先回到 55%，再降到 15%，之后恢复他惯常的"小幅更新"。原书用此例说明"many small updates" guideline 有时恰是错的选择。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 一条看似重要、但你说不清诊断价值的新证据出现，团队要立刻改判断。
2. 两位专家对同一条证据给出相反的更新方向，你要分辨谁在用证据、谁在用立场。
3. 发现一直依赖的数据源／报告／模型开始持续失准。
4. 有人死守"小幅更新"规则不肯大改，即使依据已经崩了。
5. 你想用贝叶斯但觉得公式太难，或有人用公式和术语装权威。

**语言信号（中英双写）：**
- "这条证据到底说明什么" / "what does this evidence actually mean"
- "要不要推翻之前的判断" / "should we scrap the earlier estimate"
- "这个数据源已经不准了" / "this source is clearly failing"
- "贝叶斯该怎么算" / "how do I actually do the Bayes math"
- "95% 还成立吗" / "is 95% still right"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `small-updates-scylla-charybdis`（v17）不同：v17 管步长与频率（在方向已定时），本卡管方向与依据是否失效；本卡的破例结果覆盖 v17 的小步默认值。
- 与 `hypothesis-pathways-tree`（v11）不同：v11 列通向结论的所有路径与必要条件，本卡估"已到手的这条证据"的诊断强度。
- 与 `system2-audit`（v19）不同：v19 审直觉／偷换问题，本卡对新证据做似然比式评估。
- 与 `unflinching-postmortem`（v20）不同：v20 是结果揭晓后的归因，本卡是信息流中的即时纠错。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①当前先验 p(H) 及其依据清单（每条标来源）；②新证据 E 的具体内容、日期与来源；③对 P(E|H 真) 与 P(E|H 假) 的估计（若不可得，明确标"不可得"并准备最有利假设）；④该先验依据的近期表现核验（有无预测与现实对照）。缺①或②时先问，不要凭空造先验。

**交付物与完成标准**：更新方向（上调／下调／不动）＋新概率或幅度＋两问的数字（或"压力测试假设"标注）＋若破例则写出"弃用 X／回到 Y／新起点 Z"。

1. **写出先验与依据**。完成标准：依据逐条列出，含可核查来源。
2. **两问估诊断价值**。给出 P(E|H 真)、P(E|H 假)。完成标准：两数都有；若不可得，给对原判断最有利的假设值，并标明"压力测试假设，非数据"。
3. **定方向与幅度**。两数相等→诊断价值≈0，不更新（转步骤 5 的记日志）；差异大→按方向更新。完成标准：写出方向与幅度理由。
   - **判停点**：若两数都拿不到且给最有利假设后仍无法翻转原判断，保持原判断并记"未决"，不制造假精确。
4. **核验依据是否失效**。把依赖的报告预测与最近 N 期现实对照。完成标准：明确"差距是否持续扩大"。若明显失效→走步骤 5（破例），不再走小步微调。
5. **破例或交棒**。失效时：弃用该依据，回到无它时的初始概率（Lorch 的 55%），重新起算，并附"这是例外不是常规"的声明（L1889、L1901）；未失效时：交 `small-updates-scylla-charybdis`（v17）用怀疑单位定小步 Δ。完成标准：两条路径都有可回放记录。
6. **输出**，附一句边界："规则带注意事项，不是万能钥匙。"

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：没有新证据的纯内省；证据无法用"在 H 真／假下出现的概率"表述的价值／审美判断；需要大样本校准而非单次更新（走 v05）；执行阶段要求坚定（v23）；把"破例"当成随意大改的许可证。

**作者在书中警告过的失败模式**：
- "not a skeleton key that opens all locks"（L1889）——小幅更新不是万能钥匙，有时恰是错的选择。
- 破例被滥用：原书给的边界是先证明"依据失效"，而不是"我不喜欢这个结论"；wishful-thinking 复盘（L2564）是典型伪装。
- 公式装权威：作者说你其实不必学代数（"For you, I have good news: no, you don't"，L1871 后）；精细数字可能是 bafflegab（L1559）。
- 以立场带证据：确认偏误（L392）、"什么会让我错"答不出（L386）。

**作者自承的边界（回原文行号）**：
- "there is no magical formula, just broad principles with lots of caveats"（L1901）——破例本身也是带注意事项的原则。
- 两个似然数常不可得，Ulfelder 只能先给对方最有利的假设（L1877）。
- 校准跨情境迁移差："judgment calibrated in one context transfers poorly, if at all, to another."（L2036）。
- 单次概率不可判定："we can't do that, so we can't know."（L542；L544–550 续论——即便重跑出 63%，仍不知"very likely"何意）。
- "Is misery the price of accuracy? I don't know."（L1658）——持续用最有利假设审查自己的代价，作者不否认。

**2015 时代局限与 GJP 外部效度**：Hagel 题与 Lorch 海冰题都出自 IARPA／GJP 短期地缘政治题；Ulfelder 是作者同事、Lorch 是参赛者，证据来自作者自家赛制，缺独立复现（BOOK_OVERVIEW 批判：作者是 GJP 负责人，裁判与教练同体）。样本为自我选择志愿者、礼品券与声望奖励、无真钱赌注；跨领域外推未验证。2015 后算法化贝叶斯更新与 LLM 自动似然估计"未见于原书"。

**容易混淆的邻近方法论**：`small-updates-scylla-charybdis`（v17）管步长；`hypothesis-pathways-tree`（v11）管列路径；`system2-audit`（v19）管审直觉；`falsification-probe` 管"什么会让我错"；`unflinching-postmortem`（v20）管事后。
