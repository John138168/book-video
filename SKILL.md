---
name: 书与视频蒸馏流水线
description: 把一本书或长视频/播客转写蒸馏成可执行的 skill，并按需配套产出 DIGEST 精华长文、术语表与讲解片。当用户说「蒸馏这本书」「把 XX 做成 skill」「把这本书蒸馏成 skill 然后做成视频」「拆书做视频」「今天蒸馏这本书」并给出 txt/转写稿路径时使用；也适用于复用已验证的蒸馏+视频工程口径。不适用于简单书摘、读后感、角色扮演作者（用 nuwa-skill），也不是单独做视频（用 hyperframes）。
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Skill
  - Task
---

# 书与视频蒸馏流水线

把一本长内容（书 / 长视频转写 / 播客 / 课程）变成一组可被 agent 调用的能力，并按用户要求配套交付：skill 包、DIGEST、术语表、讲解片。口径来自 2026-11-26 至 12-01 在同一条线程里跑通的三本书（《如何阅读一本书》《思考，快与慢》《影响力》），完整原始轨迹见 @[蒸馏视频](alma://thread/mwxojha0gnksky4gzbg)。

## 开工前：解析活对象（不要凭记忆）

这三件事先做，规则以解析到的最新版本为准：

1. `alma ref resolve alma://skill/cangjie-skill --full` — 蒸馏主引擎 RIA-TV++ 的权威流程、模板、脚本入口。用它，不要自己重造流水线。
2. 做视频时：`alma ref resolve alma://skill/hyperframes --full`（以及需要时 hyperframes-cli / registry），拿渲染契约。
3. 需要核对历史口径：`alma ref resolve alma://thread/mwxojha0gnksky4gzbg --full`（全文很长，配合 `alma thread messages` 与本地归档分段读）。

本 skill 只固化这条线**反复踩坑后验证过**的口径；引擎细节一律回上面两个 skill 取。

## 输入契约

- 内容文本路径（txt / 转写稿）。**没有文本就停下来问**，绝不凭记忆蒸馏。
- 元信息：书名 + 作者 + 出版年。视频/播客：标题 + 讲者 + 时间。
- 用户目的决定输出模式：学习/查阅 → single；跨书组合/工作流 → pack。不确定按 single-first。
- 是否要视频：用户说「做成视频」才做；只说蒸馏就只交 skill + DIGEST + 术语表，不要自作主张加视频。

## 本机环境（Windows / Alma，踩过坑，照抄）

- 系统 `python`/`python3` 是微软商店占位符，**不可用**。一律用
  `PY="/c/Users/Q/.qoder-cn/tools/video-downloader-local/Scripts/python.exe"` 并先 `export PYTHONUTF8=1`。
- `cangjie.py doctor` 必须 PASS 才开工；`build_chunks.py` 的参数是 `--sidecar <dir>`，不是 `--out`。
- 校验 Bundle 时 `jsonschema.validate` 会去拉远程 schema（站点已挂）→ 用本地 `schemas/capability.schema.json` 配 `referencing.Registry` 解析 `$ref` 再验。
- `cangjie.py compile --out` 的相对路径基准是 **bundle 所在 cwd**，不是工作区根。产物别落在嵌套目录里，编译后定位并移到 `cangjie-distill/dist/`。
- 抖音链接拿不到干净视频时：`yt-dlp` 需要 cookies 会失败；走 `video-downloader` 技能的 `video-local <链接> --output-dir X --model small --language zh` 得到 `multimodal_transcript.md`（whisper 语言码用 `zh`，不是 Chinese）。分享页 `window._ROUTER_DATA` 里没视频数据，别在那解析半天。

## 蒸馏流程（阶段 0–5，逐阶段更新 PIPELINE_STATE.md）

严格按 cangjie-skill 的 RIA-TV++ 走，断点续跑看 `PIPELINE_STATE.md`。本线的验证口径：

- **阶段 0**：分章精读用 2–3 个子代理分组读，主代理汇总写 BOOK_OVERVIEW。必做 Adler 批判节（时代局限/立场盲点/未证明假设/最强反对），它直接成为每张卡 B 段。先定版本护栏：写明是初版还是修订版，缺的那层术语禁止倒灌（如 1940 版无「主题阅读」、1984 版无「联盟原则」）。
- **阶段 1**：5 个 extractor 并行。原则组撞过供应商限流（429）→ 主代理降级串行补齐，产出格式不变。候选宁可多收不筛选。
- **阶段 1.5** task-first-v2：三重验证 V1/V2/V3，写 `verified.md` + `coverage-audit.md` + `references.md` + `needs-review.md`。关键任务逐项有候选与去向；不为凑数淘汰或硬凑。
- **阶段 1.6** 晋级门：五判据，软预算 8（1 路由入口 + 最多 7 promoted）。未晋级不淘汰，作能力卡经路由入口可达。写 `destinations.json`。
- **阶段 2** RIA 卡：R/I/A1/A2/E/B 六段，无 frontmatter（元数据进 verified.yaml）。英文原文 ≤100 词 + 自译，不倒灌中译本。A1 用原书案例并标类型，**合成演练必须明确标记**。
- **阶段 3**：also_read 回填、GLOSSARY.md 与 bundle book/glossary.md。
- **阶段 4** 盲测：这是本线最容易翻车的地方，照下面「盲测规矩」做。
- **阶段 5** 编译：DIGEST.md（面向读者，约 8000 字）+ `cangjie.py compile --output single/auto` + `validate_skill_pack.py` 必须 0 errors + 安装到 `~/.config/alma/skills/<slug>/` + `alma skill list` 回读。DIGEST/GLOSSARY/zip 用 `alma send file` 发用户。

## 盲测规矩（三轮才稳，别信单轮）

1. 每个可发现入口写测试 JSON，**expected_behavior 先于盲判写好**（这是答案键）。
2. `_build_blind.js` 机械生成盲包：只含 name + frontmatter.description + prompt，固定种子打乱。答案键 `_blind_key_DO_NOT_SHOW_JUDGE.json` 对评判者不可见。
3. 派**独立子代理只读盲包**评判，不许读答案键/测试 JSON/verified.yaml。
4. `_score.js` 机械计分。过关标准：全量覆盖 + 高通过率。
5. **失败项要判性质**：description 触发词缺口（如「审讯好警察坏警察」「禁果/越禁越想要」「公开表态改口丢脸」）→ 补 A2 场景与 description，重建盲包重判；邻入口评判噪音 → 如实记录；预期本身过严 → 修正可接受项并同步答案键，重算分。三轮分数波动正常（本线 97.3%→95.9%→98.6%→修正边界后 74/74），把三轮过程如实写进 `test-results.md`，不靠调低难度取分。
6. 宿主抽检：至少实测一张卡的判停分支（如无参考类数据时是否停手不编造）。

## 硬护栏（三本书统一，违反即返工）

- **每本书的 B 段都写作者自己的边界**：《思考，快与慢》「知道偏差 ≠ 能避免」；《影响力》「知道原理 ≠ 挡得住」。依据必须回到原书原文行号，不许只写一句口号。
- 版本护栏：初版/修订版分清；书中未系统讨论的现代议题（复制危机、WEIRD 样本、算法/电商场景）一律标「未见于原书」，只作使用者谨慎边界，不冒充原文事实。
- 引文英文 ≤100 词/段，中文自译，不倒灌现成中译本措辞。
- 子代理报告不可全信：打包脚本可能渲染出 `undefined`、卡片行号可能写错（写成书里没有的 L2700 而非真实 L2964）。交付前 grep 校验关键数字与行号。

## 讲解片（用户明确要视频才做）

### ★ 开工铁律：版式必须回源，不许凭记忆（2026-12-14 返工教训）
这条线反复返工的根因，是凭 MEMORY.md 里互相矛盾的记录猜开头/片尾版式。**开工前第一步：回源看用户实际发布的抖音视频帧**，以真实画面为准，不要相信任何文字记录（包括本 skill 之外的 memory）。

回源方法（已验证）：
- 用户常直接发抖音链接（`douyin.com/user/self?modal_id=<id>`）。用 `alma iab goto <url>` 打开（内置浏览器已登录），sleep 5s。
- 拿视频直链：`alma iab eval "(()=>{var a=performance.getEntriesByType('resource').map(e=>e.name).filter(u=>u.includes('douyinvod')&&u.includes('media-video-avc1')); return a[0]||''})()"`，再用 `alma iab download <url> --out <绝对路径>.mp4` 下载（blob: 直链下不了，必须走 performance resource 里的 http 直链；`--out` 用绝对路径）。
- 抽帧：`ffmpeg -ss <秒> -i v.mp4 -frames:v 1 frame.png`，开头看 6s，片尾看 duration−2s。用 Read 工具目视。
- 本线权威参考（2026-12-14 实帧核对）：`如何阅读一本书`(modal 7713967739441794367)、`思考，快与慢`(7714289987755232527)。抽帧图留在 `superforecasting-video/ref_ends/` 可复用。

### 开头版式（真实定稿，覆盖此前所有"三行/76px/作者行"说法）
- **两行、同一字号**：行1「把世界名著蒸馏成技能」/ 行2「今天，我们要蒸馏的书叫《书名》」，两行**字号完全一样**（粗体大字，约 56px，前后不搞大小区分）。
- 书名**红色 #D34B3F + 下划线**，其余黑字 #1B1B1B，米白底 #F2F0EA。
- **没有第三行、没有作者行、没有大小字号差异**。此前记的"三行 76/48/34px + 作者·身份·卖点"是臆造，作废。
- 平滑淡入（power3.out），不要 steps() 逐字打字（用户嫌卡）。

### 片尾版式（真实定稿，覆盖此前"这一集讲了N件事+tag卡"说法）
- **只留内容本身三段**：主旨句 + 要点串 + 动作号召。通常：主旨句大字（可用红色）、一行要点串（· 分隔）、一行动作号召、底部一条红短线。
- **没有**「这一集，讲了 N 件事」标题、**没有**红 tag 卡、**没有**编号列表、**没有**自指文案、**没有**版本/来源提示。
- 片尾禁令：任何视频都不加「N 项能力，已蒸馏成一个 skill」「这本书，已经蒸馏成一个 skill」「N 项能力·随时可调」这类自指营销文案。

### 配音（用户 2026-12-14 明确口径）
- **只配开头一句**："把世界名著蒸馏成技能，今天我们要蒸馏的书叫《X》。"，用 Fish 音色 ID `698dc94a32354058b84ff2c5799b816b`（原生 API：`FISH_BASE_URL` 已含 `/v1`，端点拼 `/tts`，鉴权头 Authorization Bearer + X-API-Key 都带）。
- **正文静音**——用户明确不要全集配音（"浪费钱"）。除非用户当次明确说要全集配音，否则只做开头一句。生成 intro-only 音轨（开头有声、正文 −91dB 静音）。

### 制作流程与坑
- 工程脚手架从已完成的 `*-video/` 复制（`package.json`/`hyperframes.json`/`meta.json`/`AGENTS.md`），用 `npx hyperframes init` 慢且易断。
- **HyperFrames 头号坑**：运行时把 `.clip` 铺满全幅，定位必须写在 clip 的**子元素**上。写完用脚本扫一遍：凡是 `class="clip"` 的元素自身带 `position:absolute` 的就是雷，包一层子元素并把动画目标同步改。
- **RIA 卡动画坑**：每张 composition 必须 `var tl = gsap.timeline({paused:true}); tl.from(...); window.__timelines["<scene>"] = tl;`。**绝不能用全局 `gsap.from(...)` 不挂进注册时间轴**——渲染时元素停在 opacity:0，正文会整段消失。snapshot 抽帧能发现（正文空白）。
- 流程：`index.html`（root composition，挂各场景）→ `compositions/*.html` → `npx hyperframes check --json`（错误必须 0）→ `npx hyperframes snapshot --at ...` 看 contact sheet → `npx hyperframes render --quality delivery --format mp4 --fps 30 --output renders/<slug>.mp4 --skill hyperframes .`。
- 时长：用户不限时长就按要点清晰度定（本线 86s/90s/183s 都有）；用户说「不拖沓」就每景给足「机制→数字→边界→防御」，不注水。

### 成片验收（必做，不能只看 check）
- **必须 baseline + faststart**：`ffmpeg -c:v libx264 -profile:v baseline -level 4.0 -pix_fmt yuv420p -c:a aac -movflags +faststart`。High profile 用户播放器报 "Failed to load video"。
- **文字改动必抽帧验**：从**成片**（不是 snapshot）抽开头/正文/片尾三帧，用 Read 目视文字真的显示了、字号/版式对了。
- **音轨验**：`ffmpeg -af volumedetect` 确认开头有声（约 −15dB）、正文静音（−91dB）。
- `ffprobe` 量时长/帧率/尺寸；写 `REVIEW.md`；`alma send file` 发用户。

## 交付清单（默认）

- 项目目录 `cangjie-distill/books/<slug>/` 全套（PIPELINE_STATE / BOOK_OVERVIEW / verified / coverage-audit / references / needs-review / DIGEST / GLOSSARY / candidates / cards / tests）。
- 已安装 skill：`~/.config/alma/skills/<slug>/`（single）。
- 发给用户：`DIGEST.md` + `GLOSSARY.md` + `<slug>-skill.zip`（`alma send file`）。
- 要视频再加：`<slug>-video/renders/<slug>.mp4` + `REVIEW.md`。
- 收尾写 `~/.config/alma/MEMORY.md` 与 `~/.config/alma/memory/<date>.md`：版本护栏、能力数、盲测分、踩坑。

## 职责边界（委托方铁律）

- 「我教你做啥就做啥，你发现的东西我没叫你碰你就别碰」——排查中发现的副带问题**如实报告、不擅自处理**。
- 用户说蒸馏就只蒸馏，别顺手改别处；发现历史产物有同类问题只报告，等用户发话。
