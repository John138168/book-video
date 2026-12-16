# 将书蒸馏成SKILL再生成视频

把一本书或长视频/播客转写，蒸馏成一组可执行的 skill，并按需配套产出 DIGEST 精华长文、术语表和讲解片。

这套口径来自 2026-11-26 至 12-01 在同一条工作流里跑通的三本书：《如何阅读一本书》《思考，快与慢》《影响力》。`SKILL.md` 是把踩过的坑、验证过的流程固化后的结果，可直接装进 Alma 作为 personal skill 使用。

## 能做什么

- 输入一份书籍/转写稿文本（txt），产出：
  - 一个已安装的 skill（single 模式：1 入口 + N 张能力卡）
  - `DIGEST.md`（面向读者的精华长文，约 8000 字）
  - `GLOSSARY.md`（术语表）
  - skill 包 zip
- 用户明确要求视频时，再加一部讲解片（1080p MP4，只配开头一句，正文静音）。

## 怎么用

在 Alma 里一句话：

> 用「书与视频蒸馏流水线」处理 `C:\...\书.txt`，蒸馏成 skill，顺便做讲解片

只要蒸馏就把「顺便做讲解片」删掉——流程不会自作主张加视频。

三个前提：

1. 丢的是**文本路径**（txt / 转写稿）。PDF/EPUB 要先转文本；没有文本它会停下来问，不凭记忆蒸馏。
2. 视频要**点名**才做。
3. 成片**只配开头一句**（Fish 音色），正文静音；要全集配音/配乐得单独说。版式（开头两行同字号、片尾主旨+要点+号召）开工前先回源用户实际发布的视频帧核对，不凭记忆。

## 安装

```
alma skill create "书与视频蒸馏流水线" --file SKILL.md
```

或者把 `SKILL.md` 放到 `~/.config/alma/skills/书与视频蒸馏流水线/SKILL.md`。

## 口径与依赖

- 蒸馏主引擎：`cangjie-skill`（RIA-TV++ 六阶段），开工前 `alma ref resolve alma://skill/cangjie-skill --full` 取最新版。
- 视频引擎：`hyperframes`，`alma ref resolve alma://skill/hyperframes --full`。
- 原始轨迹：`alma://thread/mwxojha0gnksky4gzbg`（Alma 内可解析；外部读者当它是来源说明即可）。

`SKILL.md` 里已固化：本机 Windows 环境坑（Python venv、参数名、远程 schema、编译路径基准）、盲测三轮规矩、版本与边界护栏、HyperFrames 定位坑、片尾文案禁令。引擎细节回上面两个 skill 取，不在这里重复。

## 已蒸馏的书 skill（`books/`）

用这套流水线蒸馏出的书 skill（single 模式，每本 1 入口 + N 张能力卡 + references）。每个目录可直接放到 `~/.config/alma/skills/<slug>/` 安装。

| 目录 | 书名 | 版本 |
|---|---|---|
| `books/clear-thinking` | 清醒思考的艺术 | — |
| `books/euclid-elements` | 几何原本（Casey 删节版） | Cornell 扫描本 |
| `books/euclid-heath` | 几何原本（Heath 全集版） | Heath 1908 第二卷 |
| `books/how-to-read-a-book` | 如何阅读一本书 | 1940 英文初版 |
| `books/influence` | 影响力 | 1984 英文初版 |
| `books/kuhn-structure` | 科学革命的结构 | 1996 第三版 |
| `books/misbehaving` | 错误的行为 | 2015 英文初版 |
| `books/noise` | 噪声 | 2021 英文原版 |
| `books/nudge` | 助推 | 2008 英文初版 |
| `books/seven-habits` | 高效能人士的七个习惯 | 1989 初版 |
| `books/superforecasting` | 超预测 | 2015 英文初版 |
| `books/thinking-fast-and-slow` | 思考，快与慢 | 2011 英文原版 |

## 许可证

仅供个人学习/研究使用。蒸馏产物中的原文引用版权归原作者与出版社；引文一律自译且限量，不倒灌现成译本。
