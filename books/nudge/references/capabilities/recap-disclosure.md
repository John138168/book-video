## R — 原文 (Reading)

> "The government would not regulate how much issuers could charge for services, but it would regulate their disclosure practices. The central goal would be to inform customers of every kind of fee that currently exists. ... Lenders would also have to provide a machine-readable detailed RECAP report, one that incorporates all the fees and interest rate provisions ... This information would allow independent third parties to offer much better advice."

自译：政府不去管制发行方能为服务收取多少钱，而是管制其披露做法。核心目标是让客户知悉现存的每一种费用。……贷款方还须提供机器可读的详细 RECAP 报告，涵盖所有费用与利率条款……这些信息能让独立的第三方提供好得多的建议。

— Thaler & Sunstein, *Nudge*，Ch7 "Credit Markets / Mortgages"（L1324–L1332；L1326 房贷两栏披露；L1330 机器可读与第三方比价）；信用卡（L1376–L1382；L1380 费用明细；L1382 最低还款锚定与全额还款默认）；RECAP 定义见 L926–L932。2008 英文初版，引文为原文摘录＋自译。

---

## I — 方法论骨架 (Interpretation)

这张卡处理复杂金融选择的防护：产品条款多、费用隐性、消费者看不懂也懒得比，光"给信息"没用，得把信息变成可比、可机器读取、可第三方复核的形式。

骨架是 RECAP——Record, Evaluate, and Compare Alternative Prices（记录、评估、比较替代价格）。第一步 Record：用统一表格＋公式把所有费用列清、历史用量列清，纸面与电子双份。第二步 Evaluate：给年度费用／用量清单，把隐性费用（换汇费、滞纳金、利息）变成醒目的年度总额——作者称那是"wakeup call"。第三步 Compare：要求机器可读的明细，催生独立第三方比价服务，降低搜索成本。配套两个行为矫正：房贷把费用与利息分两栏汇总、加最坏情形月供，消除零首付带来的"聚焦利率"偏差；信用卡矫正"最低还款"这个锚，并把"全额还款"设为自动还款默认。

关键立场是"不定价、只定披露"——政府不管收费多少，只管披露是否充分、可比。它是监管／披露设计框架，适用于房贷、信用卡、手机、医保账单等隐性费用场景；禁止互利合同不属于此列。

---

## A1 — 应用示例 (Application Example)

### 示例 1：房贷 RECAP（监管提案／基于 Woodward 研究，Ch7 L1324–L1332）
- **输入/问题**：可变利率房贷的 teaser rate（诱导性低息）与各类费用藏在不同条款里，借款人无法比较；Wilkins 提案直接禁止某些合同，作者认为那会禁掉可能互利的安排。
- **执行**：①Record——把费用分"费用／利息"两栏汇总成一个醒目数字（L1326）；②Evaluate——利率披露之外附多年还款计划表（假设利率不变）＋最坏情形月供，让借款人知道 teaser 到期后还多少（L1328）；③Compare——要求机器可读明细（含 teaser、变量挂钩、年度上限），催生第三方比价（L1330）。
- **结论/结果**：作者援引 Woodward 研究——"付零前期费用者拿到远好得多的条款"，因为零费用时比较只需看利率；RECAP 让这一简化可复制，并使线上比价更可行，尤其有利于女性与少数族裔（L1332）。

### 示例 2：信用卡年度对账单（监管提案，Ch7 L1376–L1382）
- **输入/问题**：信用卡靠缩短账单日至还款日的天数、隐藏换汇费与利息抬价；用户只看到最低还款额，被锚定按最低还款，利息最大化。
- **执行**：要求寄送年度对账单（纸面＋电子），列出并汇总全年各项费用（L1376）；把隐性费用醒目化（L1380）；允许并默认"全额自动还款"，矫正最低还款锚定（L1382）。
- **结论/结果**：作者想象用户看到"去年付了 $2,153 利息、$247 滞纳金、$57 换汇费"时的"wakeup call"（L1380）。这是提案而非已实施效果——作者未给出结果数据。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 要设计一个复杂产品（信贷、投资、保险、套餐）的费用披露或比价页面。
2. 用户被隐性费用剥削、却看不懂条款，需要可执行的防护设计。
3. 监管或平台要"只定披露、不定价"，需要具体的披露规格。
4. 账单里有锚（如"最低还款"）在引导用户做不利选择，需要识别并矫正。
5. 想催生第三方比价生态，需要规定机器可读的数据格式。

**语言信号（中英双写）：**
- "费用藏在条款里／看不懂" / "hidden fees / can't understand the terms"
- "怎么比价／哪个更划算" / "how do I compare these plans"
- "只披露不定价" / "disclosure not price regulation / mandate disclosure"
- "最低还款／默认还款" / "minimum payment / default repayment option"
- "账单明细／年度汇总" / "annual statement / itemized fees / machine-readable"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `structure-complex-choices`（v10）不同：v10 是通用的复杂选择结构化（排序、分组、漏斗）；本卡专用于金融／费用披露的监管框架（Record-Evaluate-Compare＋不定价立场）。
- 与 `nudge-design-checklist`（v04）不同：v04 是六字母全景审计，本卡是披露领域的具体机制；v04 在 iNcentives／映射处可路由到本卡。
- 与 `default-architecture`（v05）不同：本卡在"全额还款默认"一处用到默认，但核心是披露与可比性，不是默认设计。
- 与 `mandate-when-needed`（v24）不同：v24 处理强制的正当位置；本卡坚守"不禁止互利合同、不定价"的边界，禁止合同类的提案不在本卡范围内（L1324）。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默猜值）**：①产品类型与全部费用项（含隐性费用：换汇费、滞纳金、提前还款费等）；②当前披露形式与用户实际理解度；③是否存在不利锚（如最低还款）及其呈现方式；④是否可生成机器可读格式；⑤第三方比价生态是否可能存在；⑥是否有禁止互利合同的风险（边界检查）。缺①时先做费用清单，不从"披露一下就好"起步。

**交付物与完成标准**：一份 RECAP 方案（Record 表格规格／Evaluate 年度汇总字段／Compare 机器可读 schema／锚矫正与默认条款）＋一份"不定价、只披露"的边界声明＋局限清单。

1. **Record 费用清单**：列全所有费用与利率条款，统一表格＋公式，纸面＋电子双份。完成标准：费用项穷尽，用户能读出每项含义。
2. **Evaluate 年度汇总**：把隐性费用汇总成醒目的年度总额，附最坏情形演算（房贷加多年还款计划表）。完成标准：出现"年度总额"这一醒目数字，且最坏情形可算。
   - **判停点**：若披露方案实际禁止了可能互利的合同（L1324），停——那越出自由家长制，转 `mandate-when-needed`（v24）另行论证，不冒充 RECAP。
3. **Compare 机器可读与第三方**：定义机器可读明细字段，评估第三方比价可行性与串谋风险（L1330）。完成标准：schema 明确，串谋监控有方案。
4. **锚矫正与默认**：识别并弱化不利锚（最低还款），设全额还款默认。完成标准：锚被显式处理，默认条款写明且保留退出。
   - **判停点**：若披露本身作用太小（L1798 作者承认），标"单一披露不足—需配合默认／反馈"，不把 RECAP 当万能药。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①要的是通用复杂选择结构化（课程／基金菜单）——用 `structure-complex-choices`（v10）或 `staged-choice-funnel`（v08）；②方案核心是禁止某类合同——越出"不定价、只披露"，用 `mandate-when-needed`（v24）；③只需通用设计审计——用 `nudge-design-checklist`（v04）；④费用结构简单、已充分可比——无需 RECAP。

**作者在书中警告的失败模式**：
- RECAP 数据需防串谋（L1330）：作者说 "Care would need to be taken that the system did not foster collusion"——第三方比价生态不是自动向善。
- 禁止互利合同不算自由家长制（L1324）：Wilkins 提案因禁止可能互利的合同被作者排除；可变利率房贷对短期转手者可能很有吸引力。
- 披露有时作用太小（L1798）：作者承认某些披露干预 "may be too small an effect—they may well be right"；信息披露不等于行为改变。
- 最低还款锚与还款默认被发卡方操控（L1382）：作者指出设置全额自动还款"很难"，现行默认多是最低还款——披露须连同默认一起改，否则矫正无效。
- 相关非因果与偏好数据不可得（L1229、L1451）：引用披露效果研究时需区分相关与因果，别把"看到披露"当"行为必然改善"。

**时代局限（2008 口径／外部效度）**：房贷／信用卡数据来自 2007 前后的美国市场（teaser rate、换汇费、Woodward 研究），机器可读披露的设想在 2008 年是前瞻提案，"第三方比价网站会涌现"只是作者的 "strong hunch"（L1330）；2008 后的 API 驱动的比价生态、算法定价、dark patterns 未见于原书，RECAP 对算法个性化定价的适用性须另证。退出成本以 "one-click" 为上限（L2258）。2008 英文初版，非 2021 修订版。

**容易混淆的邻近方法论**：`structure-complex-choices`（v10）是通用结构化，本卡是金融披露专用；`staged-choice-funnel`（v08）处理选项过多的漏斗，本卡处理费用不可比；`default-architecture`（v05）在本卡的"全额还款默认"处衔接；`mandate-when-needed`（v24）处理本卡刻意回避的强制边界。
