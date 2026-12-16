# 倍量比较（处理不可通约量）

## R — 原文
> "The first of four magnitudes has to the second the same ratio which the third has to the fourth, when any equimultiples whatsoever of the first and third being taken, and any equimultiples whatsoever of the second and fourth, if, according as the multiple of the first is greater than, equal to, or less than the multiple of the second, the multiple of the third is... the multiple of the fourth."
> 自译：取第一、三的任意等倍与第二、四的任意等倍，若第一倍量大于/等于/小于第二倍量时，第三倍量亦相应大于/等于/小于第四倍量，则两比相等。
> — Book V, Def. v（L4838–4845）

## I — 骨架
面对没法用同一把尺子量的两量（如正方形边与对角线，不可通约 L4791–4800），不比具体数值，改比"任意整数倍放大后，大小方向是否总同步"。
这是 Eudoxus 的比值定义，绕开"必须能公共度量"，能处理无理量。

## A1 — 案例
**边与对角线（Book V，L4791–4822）**：比值不是任何两整数之比，无法用公共度量；用倍量法+分数逼近给出严格比值。

## A2 — 触发
用户"两个量没法直接同尺度比""单位不一样怎么比""什么是不可通约"时用。不适用于可同尺度直接比的量。

## E — 步骤
输入：两个无法直接同尺度比较的量。输出：倍量/中间量比较方案。
1. 确认无法直接度量。2. 取任意等倍比较大小方向。3. 同步则两比相等。判停：若能量出数值，直接比。

## B — 边界
- 依赖"较小量可放大到超过较大量"（阿基米德性 L4726），不是所有量都满足。
- 古代比例论严格性有漏洞，作者以"历史兴趣"承认（L4706–4712）。
- 相邻混淆：`analogy-transfer`（跨域迁移）vs 本卡（同域比大小）。
