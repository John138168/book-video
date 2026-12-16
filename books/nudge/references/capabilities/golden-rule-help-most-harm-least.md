## R — 原文 (Reading)

> "Choice architecture and its effects cannot be avoided, and so the short answer is an obvious one, call it the golden rule of libertarian paternalism: offer nudges that are most likely to help and least likely to inflict harm. A slightly longer answer is that people will need nudges for decisions that are difficult and rare, for which they do not get prompt feedback, and when they have trouble translating aspects of the situation into terms that they can easily understand."

自译：选择架构及其影响无法回避，所以简短答案很明显，称之为自由家长制的黄金规则：提供那些最可能帮忙、最不可能造成伤害的助推。稍长的答案是：人们最需要助推的，是困难而罕见的决策、得不到及时反馈的决策，以及难以把情境要素翻译成自己能理解的术语的决策。

— Thaler & Sunstein, *Nudge*（2008）Ch4 "When Do We Need a Nudge?"（L753 黄金规则与五条件总述）；配合 L165 真实偏好难定义、L217 "how well people choose is an empirical question"、L235 好默认只是 "a good guess"、L2214 "we admit to having no evidence"。引文为原文摘录＋自译，未用中译本。

---

## I — 方法论骨架 (Interpretation)

这张卡解决"候选干预很多、只能选一个"的问题：既然不存在中性架构、也不存在不干预的选项，元规则就不是"要不要推"，而是"推哪一个"——选最可能帮人、最不可能伤人的那个。

它是一条排序准则，不是计算公式。执行时要把每个候选拆成"帮谁、伤谁、多大、有没有证据"四栏，再按净收益排序；若某方案会显著伤害可识别的少数群体，总收益再大也不能直接入选，因为"帮"和"伤"的判断在书中并没有统一福利函数。

作者给出的"稍长答案"是优先把助推用在困难、罕见、反馈差、难翻译、跨期错位的决策上——这些地方人的系统性失误最大，干预的边际收益最高。反过来，在人有经验、信息好、反馈快的地方（例如选冰淇淋口味，L217），不必急着推。

排序时先排除不可接受的伤害，再比较收益大小；顺序反了就会用总收益替少数人的损失背书。完成标准是每个被排除的方案都有具体伤害对象，而不是"感觉风险高"。

这条规则不解决"谁来判断帮或伤"。作者把福利判断留给选择者本人（L183），又在设默认时让架构师猜反思型人的偏好（L235）——两者冲突时须显式声明采用的口径。

---

## A1 — 应用示例 (Application Example)

### 示例 1：器官捐献的默认改变（高收益低伤害的候选／第9章 L1710–L1718）
- **输入/问题**：明确同意制造成大量"愿意但没登记"的潜在捐献者；候选方案有维持现状、推定同意、强制移除、强制选择。
- **执行**：按黄金规则排序——强制移除虽能救命却未经同意（L1700–L1702），出局；推定同意保留退出、收益巨大（opt-in 42% → opt-out 82%，L1712），入选；强制选择作为政治上更易卖的次优（L1726）。
- **结论/结果**：作者选推定同意，同时强调" hardly a panacea"——需要配一套完整的移植基础设施，美国匹配与运送体系甚至优于某些推定同意国家（L1718）。这是"最可能帮、最不可能伤"后面必须附加执行条件的例子。

### 示例 2：Save More Tomorrow 的净收益（黄金规则在储蓄上的应用／L2212）
- **输入/问题**：反方认为所有政策都在从 Peter 身上拿资源给 Paul。
- **执行**：作者按"帮谁、伤谁"作答：多数时候助推帮到需要的人，而对不需要的人成本极小——已经在储蓄的人参加 SMT "will cause no problems"；不吸烟、不胖的人看到戒烟/减重宣传"will do them little harm"。
- **结论/结果**：结论是"nudging helps those who need help while imposing minimal costs on those who do not"（L2212）。这是净收益排序的原文示范。

### 示例 3：瑞典"劝退好默认"的反面（为了口号牺牲净收益／L1503–L1505）
- **输入/问题**：瑞典养老金私有化提供 456 只基金，广告鼓励参与者自选，并把默认基金描述成不该停留的选择。
- **执行**：作者指出默认基金本身设计精良，"the worst feature of the Swedish plan was the decision to encourage participants to choose their own portfolios"；主动选择者配置更差（96% 投股票、近半本国股、费率更高）。
- **结论/结果**：把"选择最大化"置于净收益之上，恰恰违背黄金规则；在复杂、反馈慢的决策里，政府给好默认并轻推是正确的方向（L1505）。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 手上有多个干预方案、预算或政治资本只够上一个，需要排序并说明取舍。
2. 评审问"为什么选这个方案而不是那个"，需要可陈述的优先级准则。
3. 方案会帮到一群人、伤害另一群人，需要做净收益判断和伤害豁免。
4. 设计 A/B 实验的核心指标，想从"点击率"改为"帮还是伤"。
5. 被"中立"/"不干预"话术困住，需要把问题改写为"哪种安排伤害更小"。

**语言信号（中英双写）：**
- "选哪个 / 优先级 / 排个序" / "which nudge to pick / prioritize / rank the options"
- "帮多伤少 / 净收益 / 别误伤" / "most help least harm / net benefit / do no harm"
- "会不会伤害某一群人" / "does it hurt a specific group"
- "中立是不是最好 / 干脆别管" / "is neutral best / just leave it alone"
- "证据够不够推" / "is there evidence this helps"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `nudge-needed-five-conditions`（v02）不同：v02 判断**是否需要**助推（难/罕见/反馈差/映射模糊/跨期错位）；本卡在需要之后**选哪一个**。
- 与 `asymmetric-paternalism`（v19）不同：v19 决定**干预强度与是否强制**（只对高成本方向）；本卡决定**方案间优先级**。
- 与 `evidence-humility`（v23）不同：v23 审证据可信度；本卡用证据做排序，证据不足时标"no evidence"而不推荐。
- 与 `mandate-when-needed`（v24）不同：v24 处理无退出权领域；本卡默认在可退出的 nudge 集合内排序。

---

## E — 可执行步骤 (Execution)

**输入契约（缺则先问）**：①至少两个候选干预；②每个方案的受益人群与估计幅度；③可能受损的人群与估计幅度；④证据等级（实测/推测/无证据）与可逆性；⑤由谁判定"帮/伤"的评估口径。不得用"大家都受益"作为默认填法。

**交付物与完成标准**：一张排序表（方案 × 受益方/受损方/幅度/证据/可逆性）＋排除名单与理由＋一段评估口径声明。

1. **逐方案列四栏**：帮谁、伤谁、幅度多大、证据等级。完成标准：每格都有具体人群与数字或明确标注"推测/未说明"，不留空。
2. **按黄金规则排序**：先看伤害下限（最不可能伤），再看收益上限（最可能帮）。完成标准：能用一句话说明 A 为什么排在 B 前，而不是"感觉更好"。
3. **判停点**：若某方案对可识别群体造成显著且不可逆的伤害 → 直接排除，不论总收益；若所有方案都无受益证据 → 全部标"no evidence"，不推荐，转 `evidence-humility`（L2214）。
4. **叠加五条件加权**：对困难、罕见、反馈差、难翻译、跨期错位的决策优先加权重（L753 的"稍长答案"）；在人有经验、反馈快的领域降低干预优先级（L217）。
5. **声明评估口径**：写明"谁判断更好"——按选择者自我判断还是架构师推断（L183 vs L235），承认两者可能冲突。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①当作精确算法或唯一决策依据——作者没给出福利函数，只给方向性规则；②判断是否需要助推（用 `nudge-needed-five-conditions` v02）；③决定强制/冷静期强度（用 `asymmetric-paternalism` v19）；④把"净收益为正"当作可以取消退出权的理由（L2258 无硬停止点，L2268 不可放弃权利）。

**作者在书中警告过的失败模式**：
- "更好"难定义：追问孩子"真正想要什么"时，作者指出选择随陈列顺序改变，真实偏好无法确定（L165）；用模拟"如果他们会自己选什么"也难以落实。
- 选择质量是经验问题："how well people choose is an empirical question, one whose answer is likely to vary across domains"（L217）——不能把"人总出错"当全域前提。
- 好默认只是猜测：设默认要问"处于该处境的反思型员工会想要什么"，但作者承认它可能"not always lead to a clear choice"，对医保默认只是"a good guess"（L235）。
- 无证据的立场："we admit to having no evidence to support our view"（L2214）——黄金规则的排序常建立在未验证的善意上。
- 温和助推不是万能：环境外部性上"gentle nudges may appear ridiculously inadequate—a bit like an effort to capture a lion with a mousetrap"（L1768）；此时应先用价格工具（L1776–L1786）。
- 无硬性停止点：L2258 明说不存在清晰界线，排序规则本身不能充当边界证明。

**时代局限（2008 口径）**：案例与数据集中于 1998–2007（器官捐献、401(k)、瑞典 2007 基金改革）；大量心理学效应处在后来的复制危机讨论中，本书未讨论其复制状态。2021 修订版新增的疫情、气候极化、加密货币、dark patterns 均"未见于原书"，只作使用者谨慎边界。

**容易混淆的邻近方法论**：`nudge-needed-five-conditions`（v02）在更前一步；`asymmetric-paternalism`（v19）处理强度；`evidence-humility`（v23）处理证据；`mandate-when-needed`（v24）处理强制例外；`publicity-principle`（v16）是本排序的合法性前置闸门。
