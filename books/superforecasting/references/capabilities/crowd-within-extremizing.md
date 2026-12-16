## R — 原文 (Reading)

> "merely asking people to assume their initial judgment is wrong, to seriously consider why that might be, and then make another judgment, produces a second estimate which, when combined with the first, improves accuracy almost as much as getting a second estimate from another person."
>
> "...with extra weight given to those forty top forecasters. Then you give the forecast a final tweak: You 'extremize' it, meaning you push it closer to 100% or zero."
>
> "A team with zero diversity—its members are clones and everyone knows everything that everyone else knows—should not be extremized at all."

自译：只要让人假设自己最初的判断是错的、认真想为什么，然后再估一次，得到的第二个估计与第一个合并后，提升准确度的效果几乎抵得上从另一个人那里拿到第二个估计。／给约四十名顶尖预测者更高权重，最后再做一次微调：把预测"极端化"，即推向更接近 100% 或零。／一个多样性为零的团队——成员像克隆体、人人都知道别人知道的一切——根本不该被极端化。

— Philip E. Tetlock & Dan Gardner, *Superforecasting: The Art and Science of Prediction*，第3章 Keeping Score（L707 Galton 公牛平均值；L860 加权＋极端化操作；L869 "we extremize to simulate"）；第5章 Supersmart?（L1298 "the crowd within"）；第9章 Superteams（L2219 聚合需独立；L2363 多样性为零不应极端化）。2015 英文初版（uncorrected eBook，引文为原文摘录+自译，未用中译本）。

---

## I — 方法论骨架 (Interpretation)

这张卡汇集两条提高准确度的聚合术：把"人群智慧"搬进一个人脑子里，以及把多人判断加权后向外推。

第一条是"脑内群体"：做一次判断后，假设自己错了、认真想为什么，再估一次；或隔几周再估一次；把两次估计合并，准确度提升几乎抵得上真找第二个人估。索罗斯式地退后一步审视自己的思考，就是这个动作的践行。

第二条是多人聚合的三步：先取群体平均（Galton 公牛 1197 磅只差真值 1 磅），再按历史成绩给顶尖者更高权重，最后把加权平均值向 0/100 方向"极端化"（70%→85%）。极端化的逻辑是模拟"人人掌握全部信息会更有信心"——现实中做不到，所以用数学推一把。

边界写在方法里：极端化补的是信息分散造成的过度保守；成员信息高度重叠时这个缺口不存在，再推只会放大噪声。所以聚合前须检查判断独立性与信息多样性；脑内群体也不能替代真正的独立外部判断。产出是一份聚合口径说明＋一个带条件的概率，而不是无脑套用"加权＋极端化"的公式。

---

## A1 — 应用示例 (Application Example)

### 示例 1：Galton 的公牛（实验／自然观察，第3章 L704–L713）
- **输入/问题**：1906 年 Galton 在乡村集市看数百人各自猜一头活牛屠宰后的重量。
- **执行**：不做筛选，直接取所有人猜测的平均值。
- **结论/结果**：平均值 1197 磅，真值 1198 磅，只差 1 磅。作者强调个别猜中者多靠运气，持续击败平均才需 Rare skill；这是群体智慧与"聚合需独立"的经典依据。

### 示例 2：GJP 的加权＋极端化（实验／赛场方法，第3章 L860–L869；第9章 L2363）
- **输入/问题**：如何把数百名普通预测者的判断变成有竞争力的整体预测？
- **执行**：根据过往更新频率与准确度挑出约四十名顶尖者；算全体平均时给他们更高权重；再把结果极端化（70%→85%，30%→15%），"we extremize to simulate what would happen if we could"（让每人掌握全部信息）。
- **结论/结果**：这是作者团队赢得 IARPA 锦标赛所用的方法（L869）。但第9章补充：超级预测者团队信息共享充分、多样性低，"extremizing didn't help them much"；对普通预测者团队增益才大。极端化收益取决于信息未共享，此为其适用条件。

### 示例 3：脑内群体（研究综述／个人轶事，第5章 L1298）
- **输入/问题**：无人可商量的独立判断，如何获得"第二个人"的聚合收益？
- **执行**：假设初判错了、认真想原因、再估一次并合并；或隔几周再估。索罗斯把它变成习惯性自我审视。
- **结论/结果**：研究者发现其准确度提升 "almost as much as getting a second estimate from another person"。书中未给出合并权重公式（标为"未说明"）。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 有多人／多模型的概率估计，需要聚合成一个团队判断（评审委员会、预测市场校正、专家小组）。
2. 团队成员成绩差异明显，需要决定是否按历史准确度加权，而不是一律平等。
3. 聚合后概率总在中间（60%–70%）不敢下注，考虑是否该向外推、推多少。
4. 一个人独断、无人可问，需要在自己脑子里制造"第二个独立估计"。
5. 团队长期共事、共享同一信息源，纠结"还要不要极端化"。

**语言信号（中英双写）：**
- "大家意见怎么合 / 取平均" / "how do we aggregate / take the average"
- "听谁的 / 按成绩加权" / "whose estimate counts more / weight by track record"
- "概率太保守 / 敢不敢推到 85%" / "too cautious / push it toward 85%"
- "再想一次 / 假设我错了" / "take a second pass / assume I'm wrong"
- "我们信息都一样 / 还有多样性吗" / "we all share the same info / is there diversity"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `dragonfly-eye-multi-perspective`（v13）不同：v13 在同一大脑里并陈不同视角再综合；本卡聚合的是多人／多次的独立估计，含统计加权与极端化，不涉及视角内容。
- 与 `superteam-craft`（v22）不同：v22 处理组队规范（心理安全、给予者、AOM）；本卡只处理已拿到判断后的聚合算法。
- 与 `brier-calibration-resolution`（v05）不同：v05 用 Brier 给预测者打分；本卡把该分数拿来当加权权重，是下游步骤。
- 与 `outside-inside-synthesis`（v12）不同：v12 合成基准率与个案信息得出单一判断；本卡合成多个已形成的判断。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①每个判断者的估计值（数字概率）与其历史准确度记录；②各判断形成时是否独立（是否讨论过、是否同源信息）；③信息重叠度／多样性粗评；④极端化的目标方向与幅度约定（原书只给示例 70→85，不给公式——须标为使用者约定）。无历史记录时不得按"谁更自信"加权，须等权。

**交付物与完成标准**：一份聚合口径说明（独立性检查／权重来源／是否极端化及幅度理由）＋聚合后的单一概率＋补集。所有参数可复算，极端化幅度被明确标为约定而非原书公式。

1. **查独立性**：确认各判断在讨论前独立形成；若团队已充分共享信息，降权独立性评分。完成标准：写明"独立／部分独立／不独立"及依据。
2. **取平均并按成绩加权**：计算群体均值，对有可核成绩单的顶尖者给更高权重（权重表须写明）；无成绩单则等权。完成标准：权重来源可查，加权算式可复算。
   - **判停点**：若判断不独立（如同一群人反复讨论后给出的同一个数），停止把它们当多个样本聚合——合并为一个判断，转 `dragonfly-eye-multi-perspective`（v13）或 `crowd-within-extremizing` 的脑内二次估另起一个独立估计。
3. **按多样性决定是否极端化**：先粗评信息重叠度；重叠低（成员各知一块）才把加权均值向 0/100 推（如 70%→85%），并声明幅度是约定；重叠高或为零多样性则不推。完成标准：极端化前后数值与"为何可推／不可推"同时记录。
4. **单人版：脑内群体**：假设初判错了→写原因→再估一次→合并两次（权重未说明者取约定等权并标注）。完成标准：两次估计与合并值都在案，并注明这不能替代真正独立外部判断。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①判断互不独立、信息完全共享的团队——作者明令不该极端化（L2363）；②没有可核成绩单却想按"权威感"加权；③单一判断、没有第二来源且无时间做二次估计时——本卡帮不上，回 `outside-inside-synthesis`（v12）。

**作者在书中警告的失败模式**：
- 极端化误用（L2363）："A team with zero diversity ... should not be extremized at all"，且 "Superforecaster teams were like that, which is why extremizing didn't help them much."——增益完全依赖信息不重叠；对同源团队机械外推会把校准推坏。
- 聚合需独立（L2219）："aggregation can only do its magic when people form judgments independently"；群体讨论后独立性会丢失，"the mistakes will pile up, not cancel out"。
- 个别猜中多靠运气（L707）：群体里总有人单次击败平均，"chimps who throw a lot of darts will get occasional bull's-eyes"——不可据此给无成绩单者高权重。
- 脑内群体有限度（L1298、L2219）：合并权重书中未给出；单人二次估计提升"almost as much as"真人第二估计，不是等同，不能替代真正独立外部判断。
- 增益幅度未公式化：L860 只给 70→85、30→15 示例，L869 说明是"simulate"的近似；任何固定极端化系数都是使用者约定，须自我标注。

**时代局限（2015 口径／外部效度）**：证据来自 2011–2014 IARPA／GJP——英美地缘政治短期题、自我选择志愿者（"far from a randomly selected sample"，L1040）、礼品券与声望奖励、无真金赌注；超级团队实验作者自承 "in its infancy"、复制不保证结果（L2348）。2015 后算法回音室／水军对群体独立性的侵蚀、LLM 批量伪独立估计未见于原书，仅作使用者谨慎边界；这些恰恰会破坏本卡的前提（独立性）。版本为 2015 uncorrected eBook，正式引用前须与定稿核对。

**容易混淆的邻近方法论**：`dragonfly-eye-multi-perspective`（v13）聚合视角内容、`superteam-craft`（v22）管组队规范、`brier-calibration-resolution`（v05）提供加权用的成绩单——本卡只做独立判断的加权与条件性极端化。
