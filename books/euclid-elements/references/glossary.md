# 《几何原本》术语候选（阶段1 / 主代理串行）

```yaml
- id: g01
  term: definition 定义
  type: term
  source_chapter: Book I L291
  author_definition: |
    "A point is that which has position but not dimensions." (L291)
  key_distinction: |
    ≠ 随便约定 — 界定对象本质
    作者指出某些"定义"实际可被证明是定理（L1509–1511）
  why_it_matters: |
    定义是体系第一层，与公设/公理性质不同，混用则地基错。
  tags: [term, foundation]

- id: g02
  term: postulate 公设
  type: term
  source_chapter: Book I L480–509
  author_definition: |
    "Let it be granted that—i. A right line may be drawn from any one point to any other point." (L482–484)
  key_distinction: |
    ≠ 假设(assumption) — 是"授权做某作图动作"，本质属"问题"而非"断言"
    "凡能作图者不设为公设"（L508）
  why_it_matters: |
    常被误当"未证明的假设"；实际是操作性授权，理解错则地基分类错。
  tags: [term, foundation, operation]

- id: g03
  term: axiom 公理
  type: term
  source_chapter: Book I L513–580
  author_definition: |
    "Things which are equal to the same... are equal to each other." (L515–516)；"self-evident... incapable of demonstration"（L573–580）
  key_distinction: |
    ≠ 普遍同意的观点 — 是逻辑地基，服务"定理"；本版把传统第4/5公设并入（xii等）
  why_it_matters: |
    公理是不可证前提，不与结论混淆。
  tags: [term, foundation]

- id: g04
  term: proposition 命题
  type: term
  source_chapter: Book I L586–590
  author_definition: |
    分 theorem（定理）与 problem（问题），皆由公设+公理+已证命题推出
  key_distinction: |
    ≠ 随便的断言 — 必须可回溯到地基
  why_it_matters: |
    命题是"结论层"，与地基区分是全部严格性的前提。
  tags: [term, conclusion]

- id: g05
  term: reductio ad absurdum 归谬/反证
  type: term
  source_chapter: Book III.1 L1616–1624
  author_definition: |
    "If possible, let any other point G be the centre... a part equal to the whole—which is absurd." (L1616–1624)
  key_distinction: |
    ≠ 举例说明 — 是"证明反面不可能"
  why_it_matters: |
    最通用的证明手法之一，用于否定型/唯一型结论。
  tags: [term, proof-method]

- id: g06
  term: construction 构造
  type: term
  source_chapter: Book III.1 L1604–1616
  author_definition: |
    作辅助线/辅助圆等把未知化归已知（如作中垂线求圆心）
  key_distinction: |
    ≠ 画图装饰 — 是解题核心动作，受公设/尺规限制（L4243–4248）
  why_it_matters: |
    构造法是"化归"的具体手段。
  tags: [term, proof-method]

- id: g07
  term: superposition 叠加
  type: term
  source_chapter: Book I Axiom viii L535–544
  author_definition: |
    "The placing of one geometrical magnitude on another... is called superposition."（L538）
  key_distinction: |
    隐含"图形可搬动不变形"原理（L538–544），非显然
  why_it_matters: |
    叠合法的隐含前提是常见证明漏洞源。
  tags: [term, proof-method, hidden-premise]

- id: g08
  term: Rule of Identity 同一律（Casey 命名）
  type: term
  source_chapter: Book I L4148–4173
  author_definition: |
    "If there is but one X and one Y, then, from the fact that X is Y, it necessarily follows that Y is X." (L4150–4153)
  key_distinction: |
    ≠ 欧几里得原文 — Casey 自己命名的成对命题原则
    仅"唯一对应"时成立
  why_it_matters: |
    解释为何许多逆命题可"证一得二"，也是逆命题误用之源。
  tags: [term, converse]

- id: g09
  term: ratio 比例（Eudoxus 倍量定义）
  type: term
  source_chapter: Book V Def.v L4838–4846
  author_definition: |
    "any equimultiples... if, according as the multiple of the first is greater than, equal to, or less than the multiple of the second..." (L4838–4845)
  key_distinction: |
    ≠ 数值除法 — 不比具体值，比倍量方向；能处理不可通约量
  why_it_matters: |
    处理无理量的钥匙，理解它是理解 Book V/VI 的前提。
  tags: [term, ratio, core-concept]

- id: g10
  term: incommensurable 不可通约
  type: term
  source_chapter: Book V L4791–4800
  author_definition: |
    "if a be the side and b the diagonal of a square, the ratio of a : b is ...1/√2"（L4791–4800）
  key_distinction: |
    ≠ "没有比值" — 有严格比值，只是不等于任何两个整数之比
  why_it_matters: |
    不可通约量正是倍量比较法要解决的问题。
  tags: [term, ratio]
```
