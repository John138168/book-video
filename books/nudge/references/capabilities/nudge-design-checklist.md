## R — 原文 (Reading)

> "We have sketched six principles of good choice architecture. ... By rearranging the order, and using one small fudge, the following emerges. ... iNcentivesUnderstand mappingsDefaultsGive feedbackExpect errorStructure complex choices. ... Voilà: NUDGES. With an eye on these NUDGES, choice architects can improve the outcomes for their Human users."

自译：我们已经勾勒了六条良好选择架构的原则。……把顺序重排、再作一点小小的通融，就得到下面这串……iNcentives（激励）／Understand mappings（理解映射）／Defaults（默认）／Give feedback（给反馈）／Expect error（预期犯错）／Structure complex choices（结构化复杂选择）。……瞧：NUDGES。盯着这六个字母，选择建筑师就能改善其 Human 用户的结果。

— Thaler & Sunstein, *Nudge*，Ch5 "Choosing by Default / The Six Principles"（L838–L976；L848–L872 默认；L874–L898 预期错误；L900–L912 给反馈；L914–L932 理解映射；L934–L952 结构化复杂选择；L954–L972 激励；L970–L976 NUDGES 助记词）。2008 英文初版，引文为原文摘录＋自译。

---

## I — 方法论骨架 (Interpretation)

这张卡把散落的心理学发现压成一张可穷尽的设计检查表：面对一个选择架构，按六个字母逐条审，每条问"这里有没有改进空间"，最后输出一张改造清单。

NUDGES 六个字母各指一类设计杠杆。iNcentives：激励先问四问——谁使用、谁选择、谁付钱、谁获利，四者分离处是冲突高发处，并补一问"选择者真的注意到激励吗"（显著性），把隐藏成本实时显示。Understand mappings：帮人把选项翻译成自己将拥有的体验，数字要换成可感知的图像，反馈要可感知但避免警告疲劳。Defaults：默认是不作为时的结果，是最强单一杠杆，必须显式选择。Give feedback：把行为后果变成即时可感知的反馈，缺反馈就别指望学习。Expect error：假设用户必然犯错，在危险处加防呆（forcing function），复杂系统多给指路标识。Structure complex choices：选项越多越给结构（排序、分组、分层菜单），但保留偶遇异质信息的通道。

它的价值在"穷尽"：设计师容易只想到默认或只想到提醒，六字母逼着逐条扫一遍。它是审计与改造清单，不是充分条件——先用合法性四门槛与适用五条件过门，再用它做设计；六条也要受黄金规则统辖。

---

## A1 — 应用示例 (Application Example)

### 示例：信用卡账单的 NUDGES 全面审计（作者在多处拼合的设计示范，L1376–L1382 信用卡＋L958 激励四问＋L904 反馈＋L886 forcing function）
- **输入/问题**：一张复杂信用卡账单，用户只看最低还款、看不到真实年费与利息，隐藏费用多，容易逾期。
- **执行（六字母逐条）**：①iNcentives——问四问（银行收费、持卡人付、发卡方获利，三者分离），补显著性：把费用做成醒目的年度总额（L1376、L1380）；②Understand mappings——把"货币转换费"翻成"你在墨西哥刷卡多付了多少"（L1380）；③Defaults——把"全额还款"设为自动还款默认，而非最低还款（L1382）；④Give feedback——年度对账单列出利息／滞纳金／换汇费明细（L1380）；⑤Expect error——缩短账单日到还款日的"陷阱"需给提醒防呆（L1378）；⑥Structure complex choices——按类别列出消费明细、机器可读供第三方比价（L1376、L1330）。
- **结论/结果**：改造清单指向"披露＋全额还款默认＋最低还款锚定矫正"，作者称这是 RECAP 的用武之地（L1376）。此例展示六字母如何把零散技巧整合成不可遗漏的清单；其中默认与披露部分由 v05、v07 展开。

---

## A2 — 触发场景 (Future Trigger) ★

**用户会在什么情境下遇到：**
1. 拿到一个已有的流程／表单／界面，要做一次系统的可用性或行为审计。
2.  redesign 一个选择架构，担心漏掉某类干预手段。
3. 团队只想到"改默认"或"加提醒"，需要一份可穷尽的清单来发散。
4. 评审一个设计方案是否覆盖了激励、映射、反馈、容错、结构化等维度。
5. 要把零散的"助推技巧"整理成结构化的改造清单与优先级。

**语言信号（中英双写）：**
- "审计一下这个流程／界面" / "audit this flow / choice architecture"
- "还有哪些地方能改" / "what else can we nudge / any other levers"
- "我们只想到改默认" / "we only thought of the default"
- "设计清单／检查表" / "design checklist / principles of choice architecture"
- "用户老出错怎么改" / "how to make this forgiving / error-proof"

**与相邻能力的区分（阶段 2 初稿）：**
- 与 `nudge-needed-five-conditions`（v02）不同：v02 是立项筛选（要不要推），本卡是设计审计（怎么推、推得全不全）；过门后用本卡。
- 与 `feedback-and-error-proofing`（v09）不同：v09 只深耕 NUDGES 中的 Give feedback 与 Expect error 两字母；本卡是六字母全景，深度上让位给 v09。
- 与 `structure-complex-choices`（v10）不同：v10 深耕 Structure 一字母；本卡在 Structure 处只做检查与路由。
- 与 `default-architecture`（v05）不同：v05 深耕 Defaults 一字母；本卡只确认默认是否被显式设置，深设默认转 v05。
- 与 `libertarian-paternalism-test`（v01）不同：v01 判合法性，本卡不判断方案是不是 nudge，只审计已过门的方案设计质量。

---

## E — 可执行步骤 (Execution)

**必需输入（缺则先问，不静默猜值）**：①待审选择架构的描述（有哪些选项、默认、流程步骤、信息呈现）；②目标用户与关键任务；③已知的错误点或摩擦点；④各类激励的实际承担者（谁用／谁选／谁付／谁获利）；⑤该方案已过 `libertarian-paternalism-test`（v01）合法性门槛与 `nudge-needed-five-conditions`（v02）适用门槛。若⑤未做，先路由回 v01／v02，不直接设计。

**交付物与完成标准**：一张六字母审计表（字母／现状／问题／改造建议／优先级）＋按黄金规则排序的改造清单。每个字母都要有"现状＋建议"，不允许出现"不适用"而不说明理由。

1. **iNcentives**：问四问并查显著性。完成标准：四个角色都有明确归属，隐藏成本有实时显示方案。
2. **Understand mappings**：查选项→体验的翻译缺口，查反馈是否可感知、警告是否疲劳。完成标准：至少列出一处难翻译项并给出可感知替代。
3. **Defaults**：确认默认是什么、是否显式选择、退出成本。完成标准：默认项被明确写出；深设默认转 `default-architecture`（v05）。
4. **Give feedback**：查反馈通道是否存在、是否即时可感。完成标准：指出一处反馈缺失或延迟并给补全方案；细节转 `feedback-and-error-proofing`（v09）。
5. **Expect error**：预判高频错误并加防呆。完成标准：至少一条 forcing function 或指路/遗漏提示；细节转 v09。
6. **Structure complex choices**：查选项数、维度、排序分组、偶遇通道。完成标准：给出结构化方案且保留异质信息入口；细节转 `structure-complex-choices`（v10）。
7. **汇总排序**：按"最可能帮、最不可能伤"给改造项排序。完成标准：清单有优先级与责任归属，且每条对应到具体字母。
   - **判停点**：任一改造建议触碰"禁止选项／显著改变激励／退出成本高"（v01 门槛），标为"越界—需重新定性"，不纳入 nudge 清单。

---

## B — 边界 (Boundary) ★

**不要在以下情况使用**：①方案尚未通过合法性（v01）与适用性（v02）门槛——先过门；②只需要深耕某一字母——转专项卡（v05 默认、v09 反馈／容错、v10 结构化）；③纯审美／品牌视觉设计，不涉及选择后果；④已验证过的算法或检索能直接给出答案的场景——作者明确 "when you have a well-validated statistical algorithm, use it"（其通用立场），六原则是行为设计清单而非算法替代。

**作者在书中警告的失败模式**：
- 六条是设计清单而非充分条件（L970–L976）：仍须先过 v01 四要素、v02 适用门槛与黄金规则；照抄六字母不等于方案正当。
- 默认可能被私利劫持（L862）："not all defaults are selected to make the chooser's life easier or better"；审计 Defaults 时必须同时查设置者的动机。
- 警告疲劳（L906、L910）：Give feedback 不是"警告越多越好"，L910 对国土安全部颜色警戒直言 "It is a safe bet that these announcements are useless"。
- 结构化不能只喂"像我的人"（L952）："surprise and serendipity can be fun for people, and good for them too"——过滤必须留偶遇通道。
- 激励四问是补充而非替代（L956）：作者明说仍相信供需，"we do not intend to suggest that standard economic forces are unimportant"。

**时代局限（2008 口径／外部效度）**：六原则成型于 2008 前的线下选择架构（食堂、账单、表单、基金菜单），显著性靠"实时显示费用"、反馈靠"假快门声"这类低成本手段（L966、L904）；2008 后的算法推荐、dark patterns、注意力经济未见于原书，其"激励"与"结构化"的操纵潜力远超作者设想。退出成本以 "one-click" 为上限（L2258），不适用于无限滚动等成瘾架构。部分支撑心理学效应落在复制危机范围。2008 英文初版，非 2021 修订版。

**容易混淆的邻近方法论**：`feedback-and-error-proofing`（v09）、`structure-complex-choices`（v10）、`default-architecture`（v05）都是本卡某字母的深挖；`goldilocks-salience`（v21）是 iNcentives 的显著性四问的专项；`nudge-needed-five-conditions`（v02）与 `libertarian-paternalism-test`（v01）分别是本卡的上游门槛。
