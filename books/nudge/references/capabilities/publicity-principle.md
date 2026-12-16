## R — 原文 (Reading)

> "In this context we endorse what the philosopher John Rawls (1971) called the publicity principle. In its simplest form, the publicity principle bans government from selecting a policy that it would not be able or willing to defend publicly to its own citizens. ... The government should respect the people whom it governs, and if it adopts policies that it could not defend in public, it fails to manifest that respect. Instead, it treats its citizens as tools for its own manipulation."

自译：这里我们采用哲学家罗尔斯所说的公开性原则。最简单的形式是：政府不得选择一项它无法或不愿向自己的公民公开辩护的政策。……政府应当尊重被治理者；若采取无法公开辩护的政策，就没有体现这种尊重，而是把公民当作自己操纵的工具。

— Thaler & Sunstein, *Nudge*（2008）Ch17 "Drawing Lines and the Publicity Principle"（L2224 音乐节标牌；L2228 潜意识广告对比；L2232 罗尔斯公开性原则；L2234–L2236 SMT/自动加入/法定默认/"This is your brain on drugs"；L2238 披露仍不足；L2242–L2246 宪法权利中立例外）。引文为原文摘录＋自译，未用中译本。

---

## I — 方法论骨架 (Interpretation)

这张卡给"正当助推"和"暗中操纵"划一条可操作的线：把干预者的手法和动机写成一段能当面念给被干预者听的话。如果方案经不起这段公开陈述——念出来就尴尬、就会引发反对、或必须隐瞒机制——它就失败了。

作者给这条线两个理由：实用的（曝光会难堪）和根本的（尊重被治理者，不能把人当工具，与禁止撒谎同类）。它适用于公共和私人部门：自动加入、SMT、法定默认都可以坦白说明动机；而潜意识广告即使事先披露仍应拒绝，因为不可见即不可监督。

公开性是**必要闸门而非充分条件**。直言"你脱水会损失水分"是强力的损失厌恶措辞，但不违反公开性；"这是你大脑吸毒的样子"显得操控，却也不违反。反过来，通过公开性检验的方案仍要过效果、退出成本和领域中立三关。

操作上先写陈述、再做反向检验：假设这段话明天登在报纸上，方案是否仍成立；若不成立，问题不在措辞而在机制。完成标准不是"措辞温和"，而是手法和动机都能被当事人复述。

判定要分两步：先看可见性与可监督性，再看效果与退出。顺序不能反——用"收益很大"去救一个不可见的机制，正是作者要禁止的推理。

---

## A1 — 应用示例 (Application Example)

### 示例 1：Lollapalooza 音乐节的补水标牌（公开可辩护的 nudge／作者亲历，L2224–L2226）
- **输入/问题**：芝加哥热浪期间，音乐节需要让观众补水，又不能强制。
- **执行**：在大屏上打出 "DRINK MORE WATER" 与 "YOU SWEAT IN THE HEAT: YOU LOSE WATER"，用"损失水分"调动损失厌恶；没有禁止任何选项。
- **结论/结果**：作者称措辞选择"excellent"，且明确说"No one was forced to drink"；手法和目的都可以公开讲（L2226）。这是通过公开性检验的典型。

### 示例 2：假想的潜意识广告（公开性不足／对比论证，L2228、L2238）
- **输入/问题**：如果把补水提示换成不可见的潜意识帧，同样不强制，是否还算自由家长制？
- **执行**：作者追问"如果政府公开宣布将使用潜意识广告"是否就够；指出人们愤怒是因为"being influenced without being informed of that fact"。
- **结论/结果**：明确回答不够——"manipulation of this kind is objectionable precisely because it is invisible and thus impossible to monitor"（L2238）。公开披露不能救回不可监督的机制。

### 示例 3：可坦白动机的默认与宣传（公私部门应用／L2234–L2236）
- **输入/问题**：企业自动加入员工养老金、政府改法定默认、公益宣传是否被算作操纵？
- **执行**：作者要求架构师"be happy to reveal both their methods and their motives"；SMT 明说方案性质并询问是否接受；自动加入可以诚实说"认为多数员工加入更好"。
- **结论/结果**：这些都通过检验；反过来"这是你大脑吸毒的样子"虽显得 manipulative，但作者判定其"did not violate the publicity principle"（L2236）——说明公开性与"感觉操控"不是同一标准。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 产品或政策要上线默认选项、排序、提醒文案，团队担心"被说成操纵用户"。
2. 合规/伦理审查中，需要判断一个行为设计能不能对外说清楚。
3. 平台被指"dark pattern"——隐藏费用、诱导续订、不可见排序，需要一条判弃用标准。
4. 政府或机构要做公益宣传、能耗可视化、披露 campaign，需界定可接受的措辞强度。
5. 涉及投票、宗教、言论等领域的排序或提示设计，需要切换成中立规则。

**语言信号（中英双写）：**
- "这样会不会被说操纵 / 能公开说吗" / "is this manipulative / would we defend this publicly"
- "暗黑模式 / 隐藏费用 / 不可见排序" / "dark pattern / hidden fee / invisible ranking"
- "先不告诉用户行不行 / 悄悄推一把" / "can we nudge them without telling them"
- "透明度审查 / 合规辩护" / "publicity test / transparency review / compliance defense"
- "选票顺序 / 排序要不要随机" / "ballot order / randomize the order"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `anytime-nudge-audit`（v14）不同：v14 做综合边界审查（退出/透明/效果/滑斜坡）；本卡只做"能否公开辩护 + 是否可监督"这一维，结论可直接判弃用。
- 与 `asymmetric-paternalism`（v19）不同：v19 管干预强度与对老练者的成本，本卡管可见性与尊重，不管成本分配。
- 与 `goldilocks-salience`（v20）不同：v20 教如何把激励做得显著，本卡防止显著性被用来做不可见的操纵（L964 明说显著性可被操纵）。
- 与 `choice-architecture-neutrality-myth`（v26）不同：v26 破"不干预即中立"的幻觉；本卡在承认无法中立之后设合法性闸门。

---

## E — 可执行步骤 (Execution)

**输入契约（缺则先问）**：①干预的完整机制描述（用户看到什么、看不到什么）；②设计者的真实动机；③面向谁（公民/员工/消费者）；④拟对外披露的文本（若没有，要求先写）；⑤领域标记（是否投票/宗教/言论）。机制不可见时不得静默假设"披露即可"。

**交付物与完成标准**：一段 2–3 句、可当面念给被干预者的说明（含方法与动机）＋判定（通过 / 整改 / 弃用）＋逐条理由并附行号。

1. **写公开陈述**：把手法和动机写成给当事人听的话。完成标准：不用"为了你好"这类空话，且当事人听后能复述"他们想让我做什么、为什么"。
2. **反向检验**：假设这段话明天登在报纸上，方案是否仍成立？完成标准：明确回答"成立/失效"，失效即判操纵，停止后续论证。
3. **可监督性检验**：机制是否可见、可被第三方监测？完成标准：潜意识式、隐藏式、不可复现的机制一律判弃用，即使已经披露（L2238）。
4. **领域检验**：若属投票/宗教/言论，切换为中立与随机化要求（L2242–L2246），本卡不再允许"按效果助推"。
5. **接效果与退出关**：通过 2–4 后，仍须检查效果是帮是伤（L2246）和低成本退出（L2258）。完成标准：三个闸门都通过才算可用。

**判停点**：第 3 步失败即弃用，不得用"收益很大"或"披露过了"翻案；第 4 步命中宪法权利领域即移交中立规则，不再做说服性设计。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①判断方案是否有效——公开性通过不等于行为会改变，作者自己承认披露"may be too small an effect"（L1798）；②把"感觉像操控"当作判据——"DRINK MORE WATER" 充满损失厌恶仍正当（L2226），"This is your brain on drugs" 看似操控也不违反（L2236）；③代替退出权与效果评估两道关；④投票等宪法权利领域，那里要求的是中立与随机化（L2244）。

**作者在书中警告过的失败模式**：
- 不可见即不可监督：即使政府公开宣布使用潜意识广告，作者仍拒绝——"objectionable precisely because it is invisible and thus impossible to monitor"（L2238）。公开性不是充分条件。
- 把人当工具：不能公开辩护的政策"treats its citizens as tools for its own manipulation"（L2232），与禁止撒谎同源。
- 游说劫持：政客"rigging its decisions for partisan ends"、说客"hijacking the whole effort"的风险真实（L2194–L2198），所以还须把投票、拨款、说客捐款放上网。
- 无证据的立场：作者坦承对"多数 Peter 乐于帮 Paul"这一信念"we admit to having no evidence to support our view"（L2214）——不要拿公开性包装未被证明的善意。
- 领域例外：投票顺序的先列效应约 3.5 个百分点（L2242），政府在此不能偏向任何候选人；一般领域才按效果评估（L2246）。

**时代局限（2008 口径）**：潜意识广告在书中是假想对比，不是实测项目；引用罗尔斯（1971）、阿布格莱布、Lollapalooza 音乐节等 2000 年代场景。算法黑箱、A/B 暗黑模式、个性化操纵和"披露了但用户没能力理解"的复杂账单都"未见于原书"，只能作谨慎边界，不冒充作者结论。

**容易混淆的邻近方法论**：`anytime-nudge-audit`（v14）是总闸门；`goldilocks-salience`（v20）提供显著性手法，须受本卡约束；`evidence-humility`（v23）管证据强度；`choice-architecture-neutrality-myth`（v26）与本卡共享"无法中立"的前提但处理不同问题。
