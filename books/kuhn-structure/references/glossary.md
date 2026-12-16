# 《科学革命的结构》术语候选（阶段 1 / glossary-extractor / 降级：主代理串行）

```yaml
- id: g01
  term: paradigm 范式（正文义）
  type: term
  source_chapter: 导论 Ch1–4（L295, L923–927, L1520–1523）
  author_definition: |
    "universally recognized scientific achievements" (L295)；"examples which include law, theory, application, and instrumentation together" (L923–927)
  key_distinction: |
    ≠ "世界观" 泛称 — 是具体成就 + 可展开的开放式范本
    ≠ "假设/猜想" — 已被共同体承认并支撑后续实践
  why_it_matters: |
    正文未分两义，后记才纠偏；下游能力引用"范式"必须标义，否则失真。
  tags: [term, core-concept]

- id: g02
  term: paradigm 范式（后记两义）
  type: term
  source_chapter: Postscript §1 开头（L9018–9027）
  author_definition: |
    广义 = "entire constellation of beliefs, values, techniques...shared by members of a community"；狭义 = "concrete puzzle-solutions...employed as models or examples"
  key_distinction: |
    广义（社会学义）≠ 狭义（哲学义，即 exemplar）
    作者承认正文混用，建议用 exemplar 专指狭义
  why_it_matters: |
    这是全书最核心的概念澄清；不区分就无法正确使用"范式"一词。
  tags: [term, core-concept, postscript]

- id: g03
  term: exemplar 范例
  type: term
  source_chapter: Postscript §3（L9640 起）
  author_definition: |
    共享的过去成就，作为解题模型；新手通过做题习得"如何把公式对应到自然"
  key_distinction: |
    ≠ "典型案例"（通俗义）— 是承担规则替代功能的具体题解
    ≠ "规则" — 先于规则、强于明文规则
  why_it_matters: |
    库恩用它替代狭义"范式"，是后记最重要的术语修正。
  tags: [term, postscript, learning]

- id: g04
  term: normal science 常规科学
  type: term
  source_chapter: Ch1–2（L898–902, L1533）
  author_definition: |
    "research firmly based upon one or more past scientific achievements"；"mop-up work"（兑现范式承诺）
  key_distinction: |
    ≠ "日常科研" 泛称 — 特指范式承诺的兑现期，目标是扩展而非挑战范式
  why_it_matters: |
    理解"保守=高效"的前提，避免把常规科学误判为教条或堕落。
  tags: [term, core-concept]

- id: g05
  term: puzzle / puzzle-solving 谜题 / 解谜
  type: term
  source_chapter: Ch3（L2144, L2172–2173, L2231, L2447–2449）
  author_definition: |
    "the assured existence of a solution is [the criterion]"；规则限定解与步骤
  key_distinction: |
    ≠ "开放问题" — 谜题保证有解，所以常规科学能专注
    ≠ "照规则做" — 实践不 entirely determined by rules
  why_it_matters: |
    解谜是常规科学的运作核心，也是后记反驳"主观主义"的支点。
  tags: [term, normal-science]

- id: g06
  term: anomaly 反常
  type: term
  source_chapter: Ch5（L2900–2903, L3510–3511）
  author_definition: |
    "violation of the paradigm-induced expectations that govern normal science"；只在范式背景下出现
  key_distinction: |
    ≠ "客观异常事实" — 相对于范式预期才有意义
  why_it_matters: |
    反常识别是所有危机/发现能力的前置。
  tags: [term, core-concept]

- id: g07
  term: crisis 危机
  type: term
  source_chapter: Ch6–7（L3595–3597, L3631–3633, L3778）
  author_definition: |
    反常持续深入 → "state of growing crisis"；征候：解谜持续失败、理论版本增殖、根本规则争论
  key_distinction: |
    ≠ "外部灾难/经费危机" — 是共同体内部的实践失序
  why_it_matters: |
    可迁移到团队/行业诊断，是最实用的框架之一。
  tags: [term, diagnosis]

- id: g08
  term: discovery 发现
  type: term
  source_chapter: Ch5（L2898, L3040–3043）
  author_definition: |
    "not isolated events but extended episodes"；"discovery is a process"
  key_distinction: |
    ≠ "某天某人发现 X" — 观察与概念化共变，是过程
  why_it_matters: |
    反对单点发现叙事，是科学史与团队复盘的共同工具。
  tags: [term, process]

- id: g09
  term: scientific community 科学共同体
  type: term
  source_chapter: Ch7–8, Ch11–12（L4900–4901, L8672）
  author_definition: |
    范式选择与革命解决的最终法庭；"no standard higher than the assent of the relevant community"
  key_distinction: |
    ≠ "机构/学会" — 是范式实践的承载者与裁决者
  why_it_matters: |
    共同体的忠诚分布是理解革命如何完成的关键变量。
  tags: [term, core-concept, adjudication]

- id: g10
  term: revolution 革命
  type: term
  source_chapter: Ch8（L4792–4795, L4879）
  author_definition: |
    "non-cumulative developmental episodes in which an older paradigm is replaced...by an incompatible new one"；"incompatible modes of community life"之争
  key_distinction: |
    ≠ "重大进展" — 是范式整体更替、世界观改变、历史重写
  why_it_matters: |
    全书核心机制，决定后续所有能力的边界。
  tags: [term, core-concept]

- id: g11
  term: incommensurability 不可通约
  type: term
  source_chapter: Ch8 Ch11 + Postscript §5（L5380–5381, L7697–8236, L10179 起）
  author_definition: |
    "not only incompatible but often actually incommensurable"；双方把相同词项 attach to nature differently
  key_distinction: |
    ≠ "完全无法交流" — 作者明确反对；是部分不可翻译，按翻译问题分析
    ≠ "逻辑矛盾" — 是标准、语词、世界的整体错位
  why_it_matters: |
    最常被误读的概念；下游争论分析能力必须以此定义为准。
  tags: [term, core-concept, translation]

- id: g12
  term: tacit knowledge 默会知识
  type: term
  source_chapter: Postscript §4（L9849 起）
  author_definition: |
    嵌入共享范例的知识，"tested and shared possessions of a successful group"；训练习得，非个人直觉
  key_distinction: |
    ≠ "主观直觉" — 是群体检验过的、可训练的、某种程度可纠正的
    ≠ "不可分析" — 只是不能用"抽出规则替代范例"的方式重构
  why_it_matters: |
    反击"非理性"指控的关键，也是技能习得的通用模型。
  tags: [term, postscript, learning]

- id: g13
  term: world view 世界观
  type: term
  source_chapter: Ch9（L5834–5838, L6351）
  author_definition: |
    "after a revolution scientists are responding to a different world"；"works in a different world"
  key_distinction: |
    ≠ 字面地理移植 — 作者自注 "no geographical transplantation"（L5834–5838）
    = 概念/知觉框架的改变
  why_it_matters: |
    理解"革命后不可比"的现象学基础。
  tags: [term, perception]

- id: g14
  term: gestalt switch 格式塔转换
  type: term
  source_chapter: Ch9（L5842, L5882）
  author_definition: |
    鸭兔图、倒转透镜式的知觉翻转；用于类比范式转换
  key_distinction: |
    ≠ 严格等同 — 作者警告此类比"misleading"：科学家不能来回切换（L4484–4492）
  why_it_matters: |
    使用类比时必须带警告，否则会把范式转换说成任意的主观切换。
  tags: [term, perception, boundary]

- id: g15
  term: progress 进步
  type: term
  source_chapter: Ch12 + Postscript §6（L8416, L8807, L10502–10602）
  author_definition: |
    "lies simply in the eye of [the] beholder"；拒绝 "some goal set by nature in advance"；后记给出比较标准（预测精度、解题数等）
  key_distinction: |
    ≠ 逼近真理/预定目标 — 是无目标的单向进化
    ≠ 纯相对主义 — 有可比较标准
  why_it_matters: |
    全书最容易被误读为相对主义的地方，需以后记 §6 校准。
  tags: [term, core-concept, postscript]
```
