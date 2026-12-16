## R — 原文 (Reading)

> "So I calculate the base rate as 1.2/year ... David decided that this changed the situation so significantly that the data from 2010 and earlier years were no longer relevant. So he dropped 2010 from his calculation. That raised the base rate to 1.5 ... I'll only raise it by, say, 1/5, to 1.8 ... There were 69 days left in the forecast period. So David divided 69 by 365. Then he multiplied by 1.8. Result: 0.34."

自译：我算出基准率是每年 1.2 次……David 判断形势变化重大，2010 及更早的数据不再相关，于是把 2010 从计算中剔除，基准率升到 1.5……我只把它上调五分之一，到 1.8……预测期只剩 69 天，69 除以 365，再乘以 1.8，结果是 0.34。

— Philip E. Tetlock & Dan Gardner, *Superforecasting: The Art and Science of Prediction*，第5章 Supersmart? "Dragonfly Forecasting"（L1277 基准率 1.2/年；L1280 剔除旧数据、上调 1/5 至 1.8；L1283 剩余 69 天折算与结果 0.34；L1298 二次估计；L1301 反向措辞；L1310 多视角）。2015 英文初版（uncorrected eBook，引文为原文摘录+自译，未用中译本）。

---

## I — 方法论骨架 (Interpretation)

这张卡给出把"类别基准率"和"个案独有信息"合成一个数字的具体算法，是外部视角与内部视角的接缝处。

步骤是三段：先把基准率按问题剩下的时间窗缩放——年发生 1.2 次，题目只剩 69 天，那就用 69/365 折算；再逐项审视诊断性因素，向上或向下小幅调整基准率——新威胁（ISIS 崛起）让旧数据失效，剔除后上调；反向因素（安保加强）压住上调幅度，最后只调五分之一到 1.8；把折算后的率相乘得到单一概率 0.34。

关键纪律在"小幅"二字：每个诊断因素都应写明方向与大致幅度，且幅度是主观判断而非公式给出，所以宁可保守，不要把每个新消息都当成推翻基准率的理由。得出数字之后还不算完：把推理公开征求反驳、假设自己错了再估一次、把问题反着问一遍，用这些补充视角检查合成是否偏了一边。产出是一条可被别人复算、也容易被别人挑错的推理链——基准率来源、时间窗、每个调整因子及其方向幅度全部写在明处。

---

## A1 — 应用示例 (Application Example)

### 示例 1：David Rogg 的欧洲恐袭概率（个人轶事／GJP 真实预测，第5章 L1268–L1313）
- **输入/问题**：GJP 题目——到 2014 年底前，指定欧洲国家是否发生 Islamist 恐怖袭击？Rogg 面对大量"ISIS 崛起、媒体铺天盖地"的生动信息，没有直接冲进内视。
- **执行**：①查维基清单，过去五年六次，基准率 1.2/年（L1277）；②因 ISIS 崛起剔除 2010 及更早数据，升到 1.5，再综合"ISIS 威胁上调／Charlie Hebdo 后安保加强下调"，只上调 1/5 到 1.8（L1280）；③剩余 69 天，69/365×1.8=0.34（L1283）；④把推理发到 GJP 论坛征求批评，假设自己错了再估一次（L1298），并把问题反向措辞检查确认偏误（L1301）。
- **结论/结果**：给出 34% 的判断。书中未说明该次预测的最终计分结果（"未说明"）；案例展示的是完整合成与复核流程，而非命中证据。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 事件风险定量：某国／某行业未来一段时间发生特定事件的概率，既有历史频率又有当下独特情报。
2. 政策／军事风险评估：需要把"历史上多久一次"与"这次有哪些新因素"合并成一个可汇报的数字。
3. 已拿到基准率，但不知道该怎么用个案信息修正、担心修正幅度全凭感觉。
4. 团队里一派只讲统计、一派只讲"这次不一样"，需要一个把两者摆进同一算式的口径。
5. 给出一个概率后要经得起追问："你这个 34% 是怎么算出来的？"

**语言信号（中英双写）：**
- "历史上多久发生一次 / 基准率" / "how often does it happen / base rate"
- "但这次有 X 因素 / 情况变了" / "but this time there's X / things have changed"
- "把两者合起来怎么算" / "how do I combine base rate and this evidence"
- "还剩多少天 / 时间窗" / "time left / remaining window"
- "上调多少合适 / 拍个概率" / "how much should I adjust / give me a percentage"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `outside-view-first`（v10）不同：v10 只负责"从哪起步"（基准率／收窄／夹逼）；本卡负责起步之后的时间窗折算与诊断因素调整，直到单一概率。
- 与 `small-updates-scylla-charybdis`（v17）不同：v17 处理的是初始判断之后随新证据到来的连续小幅更新；本卡处理的是从基准率到首次综合判断的合成，二者在时间线上前后相接。
- 与 `hypothesis-pathways-tree`（v11）不同：v11 组织个案证据（路径×条件）；本卡给这些证据一个可计算的落点（上调多少）。
- 与 `dragonfly-eye-multi-perspective`（v13）不同：v13 是把多组对立视角并存再综合；本卡是一条单一算式的合成路径，v13 可作为其复核步骤。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①基准率数值、来源与统计窗口；②问题的剩余时间窗（起止日期）；③诊断因素清单，每项须标方向与（粗）幅度；④判定口径（事件定义）。基准率来源不可得时先回 `outside-view-first`（v10）夹逼；时间窗缺失不得默认"一年"。

**交付物与完成标准**：一条可复算的推理链——基准率 ×（剩余天数／基准窗口天数）× 各诊断因子 → 概率；附每个因子的调整理由与幅度、一次反向复核结论。概率用数字与补集同时表达（见 `numerical-shades-of-maybe` v15）。

1. **立基准率**：写明"每年／每次窗口发生 X 次"，标注来源与统计期。完成标准：数值带出处，不用记忆中的印象数。
2. **按时间窗折算**：剩余天数 ÷ 基准窗口天数，乘上基准率。完成标准：算式写明分子分母，单位一致。
3. **逐诊断因素调整**：每个因素单独记账——哪些让旧数据失效（剔除／换样本）、哪些上调、哪些下调，各自给一个粗略幅度。完成标准：上调与下调同时列出，幅度注明是主观判断。
   - **判停点**：若某因素缺乏诊断性（只是"感觉这次不同"），不得调整；若所有调整都指向同一方向且无反方因素，转 `dragonfly-eye-multi-perspective`（v13）强制找反向视角后再合成。
4. **出概率并复核**：相乘得数，写补集；公开推理求反驳、假设自己错了再估、反向措辞复问（L1298、L1301）。完成标准：输出含算式、幅度理由、复核后是否改数三项。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①没有可用基准率、也没有可辩护的夹逼区间——本卡无输入，回 `outside-view-first`（v10）；②有经验证的算法可直接给概率——用算法（L221），本卡是人工合成术；③事件定义模糊、无法判定是／非——先做 `define-scoreable-question`（v04）。

**作者在书中警告的失败模式**：
- 调整幅度是主观的（L1280）："I'll only raise it by, say, 1/5"——1/5 是 Rogg 的判断不是公式，作者未给出通用幅度表；使用者须把幅度写明并接受被质疑。
- 综合无按部就班规则（L3089）："There are no paint-by-number rules here. Synthesis is an art"——本卡算式给出骨架，不承诺机械操作即可复现准确度。
- 规则不是万能钥匙（L1889、L1901）："it is not a skeleton key that opens all locks"／"no magical formula, just broad principles with lots of caveats"——遇到依据本身失效时应按 `bayesian-spirit-break-rule`（v18）重起算，而非继续微调。
- 确认偏误（L1301）：只找支持签证／袭击会发生的证据会把合成推向一侧；反向措辞是必要校正而非装饰。
- 校准迁移差（L2036）："judgment calibrated in one context transfers poorly, if at all, to another"——在某类题上调 1/5 的手感不自动迁移到别类题。

**时代局限（2015 口径／外部效度）**：全部证据来自 2011–2014 IARPA／GJP——英美地缘政治短期题、自我选择志愿者（"far from a randomly selected sample"，L1040）、礼品券与声望奖励、无真金赌注；Rogg 恐袭题是这类短窗口题。把"基准率×时间窗×诊断因子"的算式外推到新问题域，须重新验证基准率与因子方向。2015 后大模型可自动汇总维基清单与新闻、改变基准率时效性，算法回音室对诊断因子的侵蚀未见于原书，仅作使用者谨慎边界。版本为 2015 uncorrected eBook，正式引用前须与定稿核对。

**容易混淆的邻近方法论**：`outside-view-first`（v10）只到外锚；`small-updates-scylla-charybdis`（v17）处理后续证据流；`hypothesis-pathways-tree`（v11）组织定性的个案证据；`dragonfly-eye-multi-perspective`（v13）做多视角复核。
