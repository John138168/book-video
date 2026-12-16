## R — 原文 (Reading)

> "Forecasters should feel the same about under- and overreaction to new information, the Scylla and Charybdis of forecasting. Good updating is all about finding the middle passage."
>
> "There are no dramatic swings of thirty or forty percentage points. The average update was tiny, only 3.5%. That was critical. A few small updates would have put Tim on a heading for underreaction. Many large updates could have tipped him toward overreaction."
>
> "It's between 2% and 9%, then 3% and 7%. Finally you settle on 4%."

自译：预测者对反应不足与反应过度也应抱有同样的警惕——那是预测里的 Scylla 与 Charybdis。好的更新就是找到中间航道。没有三四十个百分点的剧烈摆动；平均每次更新只有 3.5%，这才是关键。少数几次小幅更新会让 Tim 滑向反应不足，许多次大幅更新又会把 Tim 推向反应过度。区间先是从 2% 到 9%，再到 3% 到 7%，最后定在 4%。

— Philip E. Tetlock & Dan Gardner, *Superforecasting*，Ch7「Supernewsjunkies?」L1817、L1844、L1847；另参 L1802–L1808。2015 初版英文原版。

---

## I — 方法论骨架 (Interpretation)

这张卡管"新证据到了以后改多少"，不管"往哪改"（那是 v18 的事）。它的前提是：更新有两个方向相反的失败。反应不足是 Scylla——证据到了概率纹丝不动，或用"早就在意料之中"把新信息判为无关；反应过度是 Charybdis——每条消息都大幅摆动，把噪声当信号，被稀释效应牵着走。

处方是**高频、小步**：频繁更新，但每次只移动几个百分点。Tim Minto 的平均步长是 3.5%，第三季 Brier 0.15；小步累积起来足以跟上现实，又不会被单条噪声甩飞。定步长的方法叫"怀疑单位"：先给调整幅度的上下界（如 1%–10%），再用其他条件逐条收窄（2%–9%、3%–7%），最后取定值（4%）。

关键限定：这是默认规则，不是铁律。证据无诊断性就不该动（权重 0）；依据本身失效时不能继续微调，要弃用重起算（v18）。频繁交易研究（交易最频繁的家庭回报 11.4%，市场 17.9%）说明"频繁"若不带"小幅"和诊断性，反而有害。

---

## A1 — 应用示例 (Application Example)

### 示例 1：Captain Minto 的叙利亚难民流（c20，个人轶事，Ch7 L1820–L1847，关键句 L1844）
- **输入/问题**：Tim Minto 预测 2014 年叙利亚难民流，信息持续到达。
- **执行**：他更新了 34 次，平均每次只移动 3.5%；把证据增量折算成"怀疑单位"，用逐条收窄区间的方法定步长，而不是凭感觉跳变。
- **结论/结果**：该题 Brier 0.07；他第三季整体 Brier 0.15。原文明确："with many small updates, Tim slipped safely between Scylla and Charybdis."

### 示例 2：Nate Silver 的 60% → 64%（个人轶事／演示，Ch7 L1847）
- **输入/问题**：2014 年 9 月，Silver 给共和党赢得参议院多数 60%；次日一条民调显示科罗拉多州共和党支持率从 45% 升到 55%。该升多少？
- **执行**：先承认"必须大于零"；再想赢得参议院还需拿下多少州，因此设上限 10%（区间 1%–10%）；然后逐条问还有多少州可赢、那些州的民调趋势、科罗拉多的因素是否适用、离选举多远、这么早的民调有多准——区间收窄到 2%–9%、3%–7%，最后取 4%。
- **结论/结果**：从 60% 上调到 64%。这是原书示范的"怀疑单位"算法，可逐项复算。

### 示例 3：频繁交易的反向证据（c14-counter，实验综述，Ch7 L1808）
- **输入/问题**：频繁更新是否总是有益？Malkiel 引述的 6.6 万户美国家庭五年研究。
- **执行**：比较交易频率与年回报。
- **结论/结果**：市场年回报 17.9%，交易最频繁的家庭只有 11.4%。差别在于：超预测者的频繁更新每次只移小幅且依据诊断性证据；频繁交易的每次调整剧烈且常被噪声驱动。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 一条新消息出来，团队立刻把判断从 55% 改到 95%，你要判断是否反应过度。
2. 重大新闻之后你发现自己的概率纹丝不动，并用"这早就在意料之中"解释。
3. 舆情、风险或情报监控里每天都有新信息，你在"天天大改"和"干脆不理"之间摇摆。
4. 投资／项目组合因为一条背景细节就整体重排。
5. 复盘时发现每次概率调整都说不清依据，只剩下"感觉该调了"。

**语言信号（中英双写）：**
- "刚出了个消息，得马上改判断" / "new info—we need to change the forecast now"
- "这早就在意料之中" / "I already knew that" / "that was priced in"
- "要不要把概率调一下" / "should we adjust the estimate"
- "随风倒 / 大起大落" / "swinging wildly / all over the place"
- "一点影响都没有" / "it doesn't change anything"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `bayesian-spirit-break-rule`（v18）不同：v18 用似然比判更新方向和依据是否失效，本卡在方向确定后管步长与频率；v18 的"破规则"结果会覆盖本卡的小步默认值。
- 与 `outside-inside-synthesis`（v12）不同：v12 合成初始概率（基准率×时间窗×诊断因素），本卡管初始概率之后的连续更新。
- 与 `unflinching-postmortem`（v20）不同：v20 是结果揭晓后的事后复盘，本卡是信息流中的事中调整。
- 与 `system2-audit`（v19）不同：v19 审"这个直觉是否可信／是否被偷换问题"，本卡管"这条已被接受的证据该推动概率多少"。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①当前概率 p0 及其对应命题、截止日；②新证据的具体内容、日期与来源；③上一轮概率及更新理由（用于识别反复摆动）；④可用时给出调整幅度的上下界（缺则先按 v18 的两问粗估，不可静默取 3.5% 当默认）。缺 p0 或证据内容时先问。

**交付物与完成标准**：新概率 p1 = p0 + Δ（Δ 通常为几个百分点）＋一行更新日志（日期／证据／Δ／诊断价值理由）＋一句偏向诊断（反应不足／过度／中间航道）。

1. **判诊断性**。用 v18 的两问：这条证据在 H 为真与为假时出现的概率是否不同？完成标准：一句话写明诊断价值。
   - **判停点**：若诊断价值≈0（无关噪声），记权重 0，**不更新概率**，只记日志，直接输出。
2. **给 Δ 的上下界**。完成标准：写出如"1%–10%"的区间，而非直接给单点。
3. **逐条收窄区间**。用其他必要条件、趋势、适用性与时限把区间收到更窄（2%–9% → 3%–7%）。完成标准：至少两次收窄，每次附一句理由。
4. **取定值并更新**。p1 = p0 + Δ，方向由 v18 决定。完成标准：|Δ| 通常在几个百分点；若 |Δ| > 20 个百分点，必须说明为何这不是反应过度、或声明改走 v18 的大跳／破规则分支。
5. **记录并保留 p0**。完成标准：形成可回放的更新日志（原书赛制里每个时间点的数值都单独计分）。
6. **偏向自检**。若证据有诊断性而 p1 = p0 → 判"反应不足"；若单条普通证据导致 |Δ| > 20 → 判"反应过度"；否则记"中间航道"。完成标准：写明判定。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：一次性判断且无后续证据；依据本身明显失效（走 v18 弃用重起算，不要在坏依据上微调）；问题不可判定（先走 v04）；执行阶段要求坚定不动摇（v23 `mission-command-switch`）；无诊断性的社交／情绪信息。

**作者在书中警告过的失败模式**：
- 反应不足（Scylla）："One is not giving enough weight to new information."（L1730）；表现为重大新闻后概率不动，或偷偷换了问题（如把"安倍会不会去靖国神社"换成"如果我是日本首相会不会去"，L1742）。
- 反应过度（Charybdis）："Such swaying is overreaction, a common and costly mistake."（L1805）；把一个月旧报告当决定性证据从 55% 跳到 95%。
- 稀释效应（L1802）：无关信息也应该忽略却让人随风摆。
- 频繁交易（L1808）：6.6 万户研究中交易最频繁者回报 11.4% vs 市场 17.9%。
- 身份承诺 Jenga（L1769）：信念越靠近自我核心越难拔，越重要的领域反而越难更新。

**作者自承的边界（回原文行号）**：
- 小步更新"not a skeleton key that opens all locks"（L1889）——遇到失效依据必须破例（L1892）。
- "no magical formula, just broad principles with lots of caveats"（L1901）；小幅步长是带注意事项的原则。
- 校准跨情境迁移差："judgment calibrated in one context transfers poorly, if at all, to another."（L2036）——在 GJP 地缘题上练出的 3.5% 不能直接搬到其他领域。
- 单次概率不可判定："we can't do that, so we can't know."（L542；L544–550 续论）。因此更新日志的价值来自累积，而非某一次"改对了"。
- "Is misery the price of accuracy? I don't know."（L1658）——持续高频监控的心理成本未被解决。

**2015 时代局限与 GJP 外部效度**：Minto 的记录与"每次数值都单独计分"来自 IARPA／GJP 短期地缘政治题，参赛者为线上自我选择志愿者，奖励为礼品券与声望、无真钱赌注。赛制本身就鼓励实时更新（L884、L1682），现实组织通常没有这种即时计分与反馈，因此"高频小步"的可行性边界未知；样本"far from a randomly selected sample"（L1040–1044）。2015 后算法自动更新、信息流增速对更新频率的冲击"未见于原书"。

**容易混淆的邻近方法论**：`bayesian-spirit-break-rule`（v18）判方向与破例；`unflinching-postmortem`（v20）事后复盘；`outside-inside-synthesis`（v12）造初始概率；`frequent-trading` 的反例提醒"频繁"必须配"小幅＋诊断性"。
