---
name: how-to-read-a-book
description: |
  当用户问《如何阅读一本书》这本书本身、或要按书中方法处理一本具体的书时调用：给书分类、概括结构、与作者达成术语、拆命题、找论证、有理有据地批评、按书类（实用/历史/科学/哲学/想象文学）调整读法、用四个问题读文章、检查自己是否在主动阅读。不适用于：1972 修订版才有的四层阅读/主题阅读术语、具体专业领域的知识问答、临床/法律/安全问题。Triggers: 如何阅读一本书/Adler/怎么读书/读书笔记/概括一本书/给书分类/读小说/批评一本书/how to read a book
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.how-to-read-a-book
  cangjie.capability-count: 16
  cangjie.entrypoint-count: 1
---
# 如何阅读一本书（How to Read a Book，1940 初版） — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 1972 修订版新增的主题阅读（syntopical reading）与四层阅读术语——源文件为 1940 初版，只在 ch16 修订替换章有一处交叉引用，不提供操作规则。
- 具体学科知识问答（医学/法律/投资建议等）——本书是阅读方法论，不替代领域专家。
- 快速略读与选书止损：原书只有零散准则，没有系统程序（见 needs-review.md）。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 阅读是主动的心智技艺：规则必须靠练习变成习惯，知道规则不等于会读。
2. 先用书名、目录、序言给书分类（虚构/说明、实用/理论、历史/科学/哲学），再决定读法。
3. 结构性阅读：一句话说出全书统一性，列出主要部分及其顺序与关系，找出作者要回答的问题。
4. 解释性阅读：与作者达成术语，从关键句拆命题，找出或重构论证，用重述与举例检验自己是否真懂。
5. 批评性阅读：先回答作者解决了哪些问题、确认「我理解」，再以无知/错误/不合逻辑/不完整四点批评并给理由。
6. 按书类调整读法：实用书问目标与手段；历史分事实与解释；科学跟上证据；哲学看假定与自明；小说用否定规则与类比。
7. 任何读物都能用四个问题处理：大体说什么、具体怎么说、是否为真、与我何干。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 判断这本书是什么类型；决定用哪种读法读这本书；判断建议类书是讲道理还是教做法 | references/capabilities/classify-book.md | references/capabilities/structural-reading.md、references/capabilities/fiction-reading.md、references/capabilities/practical-book-reading.md |
| 说出这本书的主旨；理清一本书的骨架和大纲；找出作者想回答的问题 | references/capabilities/structural-reading.md | references/capabilities/terms-with-author.md、references/capabilities/proposition-extract.md、references/capabilities/argument-mapping.md、references/capabilities/four-questions.md |
| 弄清作者所说某个词的含义；发现同一词前后含义是否变化；化解定义不同导致的争论 | references/capabilities/terms-with-author.md | references/capabilities/proposition-extract.md、references/capabilities/argument-mapping.md、references/capabilities/structural-reading.md |
| 弄清一个长句断言了什么；检查自己是否只会照抄原文；分别同意或反对一句中的不同主张 | references/capabilities/proposition-extract.md | references/capabilities/argument-mapping.md、references/capabilities/terms-with-author.md、references/capabilities/criticism-gate.md |
| 判断作者的论证是否成立；找出一段文字的前提与结论；检查一段文字是否省略了推理步骤 | references/capabilities/argument-mapping.md | references/capabilities/proposition-extract.md、references/capabilities/four-point-criticism.md、references/capabilities/terms-with-author.md |
| 判断自己是否可以批评一本书；核对作者解决了哪些问题；在同意、不同意、悬置判断之间表态 | references/capabilities/criticism-gate.md | references/capabilities/four-point-criticism.md、references/capabilities/criticism-etiquette.md、references/capabilities/structural-reading.md |
| 检查自己是否有理由不同意；把争论从输赢改回问题本身；区分知识判断与意见表达 | references/capabilities/criticism-etiquette.md | references/capabilities/criticism-gate.md、references/capabilities/four-point-criticism.md |
| 有理有据地反驳一本书；说出作者具体错在哪里；区分无知、错误、不合逻辑与不完整 | references/capabilities/four-point-criticism.md | references/capabilities/criticism-gate.md、references/capabilities/criticism-etiquette.md、references/capabilities/argument-mapping.md |
| 判断一本建议书该不该照做；找出作者的目标与手段；识别实用书中的宣传与煽动；从原则中读出可执行规则 | references/capabilities/practical-book-reading.md | references/capabilities/classify-book.md、references/capabilities/four-questions.md、references/capabilities/external-reading.md |
| 分清史实与史家的解释；判断史书是否有偏向或宣传；对照两部同题史书；读懂历史叙事中的理论 | references/capabilities/history-reading.md | references/capabilities/classify-book.md、references/capabilities/four-point-criticism.md、references/capabilities/external-reading.md |
| 找出科学结论的证据链；分清作者的假定与已确立的结论；判断没有实验条件能否读懂；列出需要补的特殊经验 | references/capabilities/science-reading.md | references/capabilities/classify-book.md、references/capabilities/terms-with-author.md、references/capabilities/external-reading.md |
| 读懂哲学著作中的日常词特殊义；分清第一原理是假定还是自明；知道是否要读同题其他哲学家；判断哲学术作是否可用科学错误否定 | references/capabilities/philosophy-reading.md | references/capabilities/classify-book.md、references/capabilities/terms-with-author.md、references/capabilities/argument-mapping.md |
| 读懂小说戏剧的统一性与结构；把喜欢不喜欢改成有理由的批评；判断一部虚构作品是否可信；避免把小说当事实或论文读 | references/capabilities/fiction-reading.md | references/capabilities/classify-book.md、references/capabilities/four-point-criticism.md |
| 快速判断一篇文章讲了什么；判断新闻或宣传是否可信；把资讯推进为理解；获得读任何东西的通用检查表 | references/capabilities/four-questions.md | references/capabilities/structural-reading.md、references/capabilities/classify-book.md、references/capabilities/active-reading-check.md |
| 为读不懂的书找前置书单；按顺序列一个主题的关联书单；组织共读或读书小组；确认辅助资料没有代替原书 | references/capabilities/external-reading.md | references/capabilities/classify-book.md、references/capabilities/history-reading.md、references/capabilities/science-reading.md |
| 检查自己是不是在主动阅读；建立读书笔记与标记方式；诊断只会复述原话的问题；判断练习无进步是否只是高原期 | references/capabilities/active-reading-check.md | references/capabilities/four-questions.md、references/capabilities/proposition-extract.md、references/capabilities/terms-with-author.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 用户要的是书摘或读后感而非可执行读法 → 用 BOOK_OVERVIEW/DIGEST 回答，不展开能力卡。
- 问题涉及 1972 版术语或无原文依据的规则 → 明确说明版本边界，不脑补。
- 用户无法提供书名/目录/序言/目标文本等必要输入 → 先询问，不猜测书性。
