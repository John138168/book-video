## R — 原文 (Reading)

> "'Nothing is one hundred percent,' he said several times during our interview."
>
> "'a 74 percent chance it will' also means 'a 26 percent chance it won't.'"
>
> "'maybe' has to be subdivided into degrees of probability... And those numbers should be as finely subdivided as forecasters can manage."

自译："没有什么是一百分之百，"他在采访里反复说。"有 74% 的概率会"也等于"有 26% 的概率不会"。"也许"必须被细分成不同的概率程度……这些数字应当尽可能细地划分，只要预测者做得到。

— Philip E. Tetlock & Dan Gardner, *Superforecasting: The Art and Science of Prediction*，Ch6「Superquants?」L1433、L1502、L1532；附录戒律6 L3095。2015 初版英文原版。

---

## I — 方法论骨架 (Interpretation)

这张卡把"判断"从一个装箱动作（会／不会／也许）改成旋钮上的一个位置——数字概率。它管的是**表达纪律**，不是问题定义，也不是计分。

核心动作只有三个，但每个都针对一个具体错误。第一，绝不封顶到 100%、也不封底到 0%：给任何判断留下非零的非目标可能性，防止"想象不出"被误当成"不可能"。第二，说出概率时同时说出补集：74% 会与 26% 不会是同一句话的两面，写出来就堵住了"结果没发生所以 74% 错了"的常见误读。第三，把"也许"细分到问题本身允许的精度：三档旋钮（会／不会／也许）丢掉了全部信息，60/40 与 55/45 在真实世界里是不同的赌注。

数字还有第二重用途：它逼预测者审视自己是怎么想的（元认知），并使校准与分辨率可被测量。但精细度不是装饰——若 11% 与 12% 并不对应真实的频率差，那只是用术语装权威。产出一个带截止日的 x% 及其补集，外加一句"单次无法判定"的声明。

---

## A1 — 应用示例 (Application Example)

### 示例 1：奥巴马的"这是五五开"（c17，历史案例，Ch6 L1439–L1484，关键句 L1457）
- **输入/问题**：击毙本拉登前，CIA 内部意见分歧，中位估计约 70%；奥巴马听完说"This is fifty-fifty... 我不能基于我们没有更大确定性来决策"，全场沉默。
- **执行**：作者分析两种解释——一是"我不确定"的口语化表达；二是因分歧太大而退回无知先验（直接报 50%）。后者把已收集的全部信息白白丢掉。
- **结论/结果**：分歧应当被转成尽可能细的概率，而不是压扁成"也许"。奥巴马最终是否改用细粒度表述，原文**未说明**。

### 示例 2：Barbara Mellers 的精细度实验（c18，实验，Ch6 L1556–L1562，关键句 L1559）
- **输入/问题**：锦标赛积累的预测数据；质疑"超级预测者用单个百分点只是 granularity as bafflegab（用精细数字装权威）"。
- **执行**：按整十（20/30/40）、整五（20/25/30）、个位（20/21/22）分组比较 Brier 分数；再把最细的单个百分点预测舍入到最近的 0.05、0.2，重算 Brier。
- **结论/结果**：整十不如整五，整五不如个位；超级预测者舍入到 0.05 就掉分，普通预测者舍入四倍幅度（0.2）才掉分。Brian Labatte 把"70%……不，65/35"的精确说法用在闲聊里，作者确认"Labatte 的精细度不是 bafflegab，是 precision"。

### 示例 3：Leonhardt 误判预测市场（个人轶事／转述，Ch3 L1502，另见 L584）
- **输入/问题**：预测市场给出"最高法院推翻该法案的概率 75%"，法院最终维持该法；《纽约时报》记者 Leonhardt 断言市场错了。
- **执行**：作者指出这条推理隐含了一个补集事实：74%（或 75%）"会"同时意味着 26%（或 25%）"不会"。
- **结论/结果**：单次结果不能判定一个概率预测；正确的读法是"这次落在了 25% 那一侧"，而不是"75% 错了"。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 会议里有人说"很可能会延期""大概率过审"，要你据此决定是否留缓冲。
2. 风险评审、立项或法律意见里出现"基本不可能""五五开""有相当把握"等弹性词。
3. 有人拿"他说 75% 会发生，结果没发生，所以他说错了"来评判专家或模型。
4. 你要向老板、客户或公众报告一个判断，习惯性说"也许""看情况"。
5. 复盘时把"我早觉得会"当成已经校准过的判断。

**语言信号（中英双写）：**
- "很可能 / 大概率 / 基本不可能 / 五五开 / 也许" / "probably / likely / slim chance / fifty-fifty / maybe"
- "他都说 75% 了还没发生，说明判断错了" / "it was 75% and it didn't happen, so the forecast was wrong"
- "别说得那么绝对" / "don't be so categorical"
- "给我一个准数" / "give me an exact number"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `define-scoreable-question`（v04）不同：v04 让问题可判定（术语／时限／数字概率三条件），本卡假定命题已成形，只管概率表达的精度与补集。
- 与 `brier-calibration-resolution`（v05）不同：v05 用大样本算分，本卡管单次表达；本卡产生的数字正是 v05 的计分输入。
- 与 `epistemic-aleatory-cloudy`（v16）不同：v16 判断不确定性类型并决定初始概率是否该待在 35–65 灰区，本卡决定用什么刻度把结果写下来；先 v16 判类型，再 v15 落数字。
- 与 `system2-audit`（v19）不同：v19 审查直觉是否被偷换问题，本卡不追溯来源，只规范输出格式。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默补默认）**：①待判断的命题及其截止日（"到 X 日期之前，Y 是否发生"）；②当前措辞或直觉强度；③该命题是否已有基准率／历史数据（决定细粒度是否有依据）；④是否处于 `epistemic-aleatory-cloudy`（v16）判出的 35–65 灰区。命题或时限缺失时先回 `define-scoreable-question`（v04），不要直接给百分数。

**交付物与完成标准**：一行"命题 P（截止日 D）：x%；补集 100−x%"＋一句"为何保留非目标可能性"＋一行"细粒度是否已验证／未验证（约定）"＋一句"单次结果不可判定"的声明。

1. **把弹性词换成数字**。查对应档位（如 probable ≈ 63%–87%），给出 x% 并绑定截止日。完成标准：输出含数字与日期，无"很可能／也许"。
2. **同时写出补集**。计算 100−x%，两个数都落在稿面上。完成标准：两数相加为 100，且都可读。
3. **封顶检查**。若出现 0% 或 100%，改写一个非零的非目标值（如 98% → 保留 2%），并写出"仍有可能不发生"的具体理由。完成标准：非目标可能性被明写。
   - **判停点**：若发现命题术语歧义或无截止日，停止本流程，转 v04 重写问题后再回来。
4. **细分刻度**。只有当你能说出相邻档位的真实频率差时，才用个位（11% 而非 10%）。完成标准：写出一处依据（数据或明确标注"这是约定，非原书规定"）。
5. **校验精细度**（有历史数据时）。把预测舍入到 0.05／0.1，重算 Brier；掉分才保留原始细粒度。完成标准：写出"已舍入验证／无数据未验证"，未验证不得声称更准。
6. **输出**，附一句边界声明："这一次的结果无法判定这个概率本身（L542、L584）。"

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：纯事实查询（无概率判断）；问题本身不可判定（先走 v04）；你真正需要的是同类基准率而非表达刻度（先走 v10 `outside-view-first`）；审美／价值判断中数字会制造虚假客观感。

**作者在书中警告过的失败模式**：
- `granularity as bafflegab`（L1559）：用"stochastic 这个、regression 那个"和 73.4% 这类数字装权威，是"用精细数字伪装权威"；必须用 Brier 与舍入实验验证。
- 三档旋钮关不掉（L1481、L2600）：多数人只有"gonna happen／not gonna happen／maybe"三档；原书说"Not even knowing it's an illusion can switch off the illusion"（L2600）——错觉**知道也关不掉**，只能监控并用尺子量。
- 数字被当成客观事实（L578）："expressing a probability estimate with a number may imply to the reader that it is an objective fact... That is a danger."；解法是声明数字仍是估计，不是弃用数字。
- 只看 50% 哪一侧（L584）：判断概率预测对错时最常见的错误。

**作者自承的边界（回原文行号）**：
- **单次概率不可判定**："The only way to settle this definitively would be to rerun history hundreds of times... But we can't do that, so we can't know."（L542；L544–550 续论即使重跑 63% 仍不知对方"very likely"何意）。因此本卡给的是可读的判断，不是可判定的真理。
- **100% 规则有例外**：作者自嘲"98% sure he was joking. And 99% sure his joke captures a basic truth"（L1481）——保留非零可能性是默认，不是绝对禁令。
- **细粒度有上限**："The finer grained the better, as long as the granularity captures real distinctions"（L1532）——只有 11% 与 12% 真对应不同的发生频率，细分才有意义；否则是装饰（L1559）。
- **校准跨情境迁移很差**："judgment calibrated in one context transfers poorly, if at all, to another."（L2036）。在 GJP 地缘题上练出的刻度感不能直接搬到你所在领域。
- **规则不是铁律**："no magical formula, just broad principles with lots of caveats"（L1901）。
- **心理代价未解**："Is misery the price of accuracy? I don't know."（L1658）——持续精确到令人不适，作者没有给出答案。

**2015 时代局限与 GJP 外部效度**：全部经验证据来自 2011–2014 的 IARPA／Good Judgment Project 赛制——英美地缘政治短期题、线上自我选择志愿者、奖励为礼品券与声望、无真实金钱赌注（BOOK_OVERVIEW 版本护栏；样本"far from a randomly selected sample"，L1040–1044）。Mellers 的舍入实验与 Labatte 的精细度都是该赛制内证据；跨领域、跨组织的刻度纪律是否有效未被验证。2015 后的 LLM／大模型对概率表达的冲击"未见于原书"。

**容易混淆的邻近方法论**：`epistemic-aleatory-cloudy`（v16）先判不确定性类型，再决定灰区；`brier-calibration-resolution`（v05）在大样本上评分；`define-scoreable-question`（v04）定义可判定问题；`unflinching-postmortem`（v20）在结果出来后解释数字。
