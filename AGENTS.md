# AGENTS.md — 在本仓库工作的约定

> **接手前先读 [`docs/HANDOFF.md`](docs/HANDOFF.md)**：那里有一页纸的现状、学校资料里已确认的事实（期中范围 / 卷型 / 考点频率）、关键决策与理由、环境坑、已知不足、下一步优先级。这份 AGENTS.md 讲"怎么做"，HANDOFF 讲"现在到哪儿了"。

## 这个仓库是什么

一套面向单人自学的高等数学 A-1 教材站。同时服务两个目标：

1. **期中冲刺**（短期）：本校期中只考第一、二章（大纲写明 48% + 45% + 综合 7%，90 分钟），所以有一层"背多分"内容——考点地图、公式速查卡、题型模板、真题；
2. **长期学习**（贯穿全学期）：按节组织的正文，每节是 15–25 分钟的交付原子。

仓库：`git@github.com:miaki03/gaoshu.git`。线上站尚未绑定域名。

**方法论在 [`PLAYBOOK.md`](PLAYBOOK.md)**（学科无关版）：Part（能力阶层）→ 章（验收单位）→ 节（15–25 分钟交付）。**每节四件套：锚点结果 / 机制 / 速查 / 题。** 这份文件只给 agent 用，不进站点。

## 环境事实（省去重复勘探，2026-11 实测）

| 项 | 事实 |
| --- | --- |
| 宿主 | Windows 11，DSH 沙箱 workspace-write（只有 `E:\gaoshu` 可写） |
| Node | v24.20，可用；`marked` 与 `katex` 已装在本仓库 |
| Python | `C:\Python314\python.exe`（3.14），**只有标准库可用** |
| Hugo | **不可用**：Windows 侧没装，WSL 被沙箱挡住（`Wsl/E_ACCESSDENIED`） |
| 构建 | 自己写的 `scripts/build.mjs`，零前端框架 |
| pip | 装包会失败（pip 的临时目录权限被沙箱拒），**不要试图 pip install**，一律用标准库 |
| 代理 | `HTTPS_PROXY=http://127.0.0.1:7890`（Node 的 `fetch` 要配 `NODE_USE_ENV_PROXY=1`） |
| git push | 22 端口不通，需走 443：`connect.exe -H 127.0.0.1:7890 %h %p`；且在沙箱内 git spawn ssh 会因命名管道被拒（`couldn't create signal pipe`），**push 必须用 danger-full-access 提权一次** |
| 截图 | Edge headless 也被沙箱挡住（mojo 命名管道），**无法截图自检**，只能靠结构与链接校验 |
| 素材格式 | 期中卷的公式是 **MathType OLE + WMF 图片**（不在文本里），文本提取会得到 `【EQ:rIdN】` 占位 |

### 必须记住的坑

- **PowerShell 5.1 的 `Set-Content -Encoding utf8` 会写 BOM**。构建脚本现在会 strip BOM（`build.mjs` 与 `check.mjs` 都做了），所以带 BOM 不再让整页消失；但前端工具、diff、以及别的工具链仍可能被 BOM 坑到。改文件统一用
  `[System.IO.File]::WriteAllText($p, $t, (New-Object System.Text.UTF8Encoding($false)))`。
- **`$home` 是 PowerShell 只读自动变量**，用 `$homePath` 之类。
- **沙箱里不能给子进程接管道**：Node 的 `child_process` 用默认 `stdio: 'pipe'` 会 EPERM。要 spawn 子进程就传 `stdio: 'inherit'`（`scripts/check-base.mjs` 就是这么做的）。
- **Python 输出中文**：`verify.py` 已加 `sys.stdout.reconfigure(encoding='utf-8')`，不加 `PYTHONIOENCODING` 也不会乱码；新写的脚本照做。

## 命令

```bash
npm run all                 # 四道关：strict 构建 → 结构校验 → 子路径回归 → 答案复算
node scripts/build.mjs --strict   # 单独构建（坏链/坏锚点即失败）
node scripts/check.mjs      # 结构校验：front matter / 概念台账 / ::: 配平 / 题库覆盖 / 例题标记
node scripts/check-base.mjs # 以 base=/gaoshu 构建，断言"漏加前缀的链接 = 0"
python scripts/verify.py    # 复算题库与例题；打印 numeric/proxy/manual 三类数量
node scripts/serve.mjs      # 本地预览 http://127.0.0.1:4173/
```

**提交前跑 `npm run all`，四道关全绿再提交。**
`--strict` 的意义：以前坏链只打警告、退出码仍是 0，等于"绿"没有守卫力（审计实测：只改正文答案也能全绿）。现在会拦住。

## 推送（这台机器上怎么推）

远端已设为 `ssh://git@ssh.github.com:443/miaki03/gaoshu.git`（22 端口不通，必须走 443）。

本仓库的 `.git/config` 里已设 `core.sshCommand = ssh -F E:/gaoshu/.tmp/ssh_config`，那个配置文件里写了：

- 用 `id_ed25519_mephisto` 这把 key（**账号级**，有写权限）
- 用 `E:/gaoshu/.tmp/connect.exe` 走 `127.0.0.1:7890` 的 HTTP 代理

**两个必须知道的坑**：

1. 默认的 `id_ed25519` 是一把 **deploy key（HugoPoster）**，推送会报 `Permission to ... denied to deploy key`。必须用 mephisto 那把。
2. git 在这个沙箱里 spawn ssh 会被拒（`couldn't create signal pipe`），所以 **push 必须提权到 danger-full-access** 跑一次。

## 每轮工作协议

1. 读 `content/00-start/02-cram-plan.md` 与 `content/00-start/01-exam-map.md`，确认现在该写哪一块；
2. 只领取**一节**，不顺手改别的；
3. 开写前先确认这节的**锚点结果**能写出来——写不出来说明这节不该存在；
4. 按四件套顺序写：锚点 → 机制 → 速查 → 题；
5. 题目**先入题库**（`kb/problems*.json`），写 `verify` 字段，跑 `python scripts/verify.py` 确认答案对，再写进正文；
6. 若引入新概念，登记到 `kb/concepts.json`（每个概念只能有一个首次定义节），并在该节 front matter 的 `concepts:` 里声明；
7. **正文出现的可计算例子（写在「机制」里的那种）必须入库**：在 `kb/examples.json` 登记一条带 `verify` 的记录，并在正文例子后面插 `<!-- ex: <id> -->` 标记。`check.mjs` 会校验双向一致。这次的 P0 就是因为例题不入库、没人复算才漏掉的；
8. 跑 `npm run all`，四道关全过；
9. 一项目一次提交，提交信息用 `feat:` / `fix:` / `docs:` 前缀并写明节号。

## 数学正确性是硬要求

**任何数值答案都必须有 `verify` 字段**，否则 `check.mjs` 会报错。原因：只靠人写答案早晚错一处，而学生没法判断是哪一处错了。

`verify` 是一段 Python 表达式，可用 `scripts/verify.py` 提供的一组工具：

| 工具 | 用途 |
| --- | --- |
| `lim(f, target, side='both'\|'left'\|'right')` | 数值极限（Richardson 外推），`target` 可为数字或 `'inf'` |
| `d1(f, x)` / `d2(f, x)` | 一阶 / 二阶数值导数 |
| `integ(f, a, b)` | 复合 Simpson 数值积分 |
| `solve(f, lo, hi)` | 二分法解 `f(y)=0`，用于隐函数题 |
| `F(1,3)` | 精确分数 |
| `tol` 字段 | 单题容差（默认 `1e-6`），靠数值微分求出的答案要放宽到 `1e-3` |

**振荡型极限**（如 `sin(1/x)`、`x·cos(1/x)`）不能用 `lim`——外推会失效。改用不等式界验证：
`float(max(abs(h*sin(1/h)) for h in [...]) <= ...)`。

## 目录约定

```
content/00-start/     期中冲刺层（考点地图、公式卡、题型手册、真题）
content/10-limit/     第一章 函数与极限（7 节）
content/20-derivative/第二章 导数与微分（8 节）
content/30-future/    期末：第零章（01/02/03）、总览（31）、第三至五章正文
content/99-meta/      关于页（不参与导航）
kb/problems.json      章节题库
kb/problems-papers.json 真题题库
kb/concepts.json      概念台账（每个概念唯一首次定义节）
specs/                各章的节表（不进站点）
assets/               CSS / JS / 下载用的原始资料
scripts/              build.mjs / check.mjs / verify.py / serve.mjs
site.json             站点配置：Part 与章的定义、考试日期
dist/                 构建产物（.gitignore）
.tmp/                 临时脚本与素材提取（.gitignore）
```

## 教学节的结构硬要求（2026-11-23 补，违反过；2026-11-24 再加两条）

**教学节不是题库。** 读者是零基础的本科生，他打开一节，第一屏必须能看懂"这一节在讲什么"。

每一节（p1/p2/p3 里 type=section 的页）必须按这个顺序：

1. **先看懂**（`## 先看懂：…`）：**必须是正文第一块**（第一章、第二章原来的 `## 锚点结果` 要排在它后面）。
   内容固定五件：① `**读之前**` 一行（列本节依赖的先验知识 + 链到 [0.1 符号](/s/0-1-symbols) 与 [0.2 高中补丁](/s/0-2-basics)）；② 本节新符号表（读法 + 意思）；③ 每个核心概念三段（人话 / 严格说法 / 为什么需要）；④ 一个算到底的例子；⑤ 容易误解的三处。
2. **这节怎么用**：对应本校检测题的题型表（可选，有作业的节写）。
3. **题与讲解**：题驱动没问题，但题必须在概念之后。
4. **速查** / **作业对应**。

`scripts/check.mjs` 有结构守卫：教学节在第一道 `:::problem` 之前，必须有一个含"先看懂/是什么/定义/概念/机制"的 `##` 标题，且该部分正文不少于 300 字。删掉定义块会让 CI 红。

**为什么定这条**：2026-11-23 用户反馈"一打开一句话没看懂，一上来就是题目"。起因是我把"以题为主"理解成"把题提到最前面"，删掉了四件套里的锚点与机制，违反了本文件开头的"每节四件套：锚点结果 / 机制 / 速查 / 题"。**"以题为主"是指学完立刻做题、题目占主要篇幅，不是取消概念讲解。**

### 题解不许跳步（2026-11-23 用户追加，原话）

> "我希望你的题解不要写什么'易得''通过什么定理得'，除非非常简单明了的或者二级结论太复杂不方便展开的，你留一个链接到专有页面，不要直接摆个定理，我完全看不懂。我只能假装自己懂了然后继续往下看。"

所以 `:::ans` 里：

1. **禁止** 易得 / 易知 / 易证 / 显然 / 不难看出 / 容易看出 / 容易验证 / 同理可得 / 同理可证 / "由…定理得（知、可、推出）"。
2. 要么**把那一步真的写出来**，要么给链接 + **一句人话**说明这个定理在这里给出什么。链接目标优先 [0.3 定理速查](/s/0-3-theorems)，更具体的就给对应小节。
3. **不许只摆定理名字**。"夹逼定理"后面必须跟"左边那串趋于 1、右边那串也趋于 1、中间被夹住"这种一句话。
4. 这一条由 `check.mjs` 强制：`:::ans` 里出现上面任一词、或点名定理却没给站内链接，直接红。

**但守卫只能拦禁词，拦不住"展开得不够细"。** 2026-11-30 起题解另有验收流程（详见 `docs/HANDOFF.md` §21）：

1. 派**零基础读者 agent** 分组全量审 `:::ans`：规格见 `.tmp/ans-audit-spec.md`，每条问题必须给逐字 `quote` + `why`（我卡在哪）+ `fix`，且每个 `:::ans` 都要有 `ok/thin/broken` 判定（用 workflow 的 schema 校验，少一个就失败）。
2. 修完**换一批新 agent 复验**，不用原班人马自己验自己。
3. **补链接前必须读一眼目标页**：本轮 7 处"假修复"全是"链到 0.2，但 0.2 里没有这条"（$\ln$ 单调性、圆方程、$(a+b)^{3}$、$\cos120°$）。复验时也要真的点开链接看，不能看到"有链接"就放行。
4. 新写的解释文字另派**数学审计**查 `git diff` 的 `+` 行，专抓循环论证、术语说反、公式漏条件——补可读性本身会引入数学错。
5. 自检脚本 `.tmp/ans-lint.mjs`（ans 数量、块配平、禁词、定理链接、行内 `$` 奇偶）；**已反向测试**（故意种一个"易得"进去，它必须红）。

### 第零章：零基础的前置入口

`site.json` 里 p3 的第一个章是 `c-pre`（第零章 开始之前），三节：

- `0.1 符号怎么读`（`/s/0-1-symbols`）：∫、dx、C、d(·)、[F]_a^b、Σ、ξ、n!、o(·)、f^(n)、逻辑记号、希腊字母。
- `0.2 高中基础补丁`（`/s/0-2-basics`）：指数对数、三角与 sec/csc/cot、反三角、√(x²)=|x|、配方因式分解、几何公式、韦达定理、等差求和、分离常数。
- `0.3 定理速查`（`/s/0-3-theorems`）：每个定理的一句话版本（条件 + 结论 + 出处），题解引用的定理都链到这里。

`c-pre` 和 `c6` 一样是参考章，不套"必须先看懂 + 必须入库题目"的守卫。**所有 p3 教学节的先看懂都必须链到 0.1。**

**为什么定这条**：2026-11-23 派了 28 个零基础读者子 agent 逐节通读，27 节 fail。共同的根因不是文风，是**符号和高中前置从没交代**——4.1 让读者"反着背求导表"却没有表也没有链接，5.1 第一屏五个未定义记号，4.3 与 5.3 的 $u$ 顺序互相矛盾。

## 写作约定

- **保姆级、原理优先、禁用比喻。** 不假设读者会去搜索，每个术语首次出现时当场定义。
- 五种内容块（正文里用 `:::kind` 写）：
  `:::problem`（题目卡片，必须带 `id`）、`:::ans`（折叠答案）、`:::trap`（易错）、`:::key`（重点）、`:::conv`（约定）、`:::practice`（实践）。
- 标题层级：正文用 `##`，子标题用 `###`；不要用 `#`（页面标题由 front matter 生成）。
- 题目编号：章节题 `1.5-02`（第 1 章第 5 节第 2 题）；真题 `2025-S3`（2025 年解答题 3）。
- front matter 字段：`title / slug / part / chapter / order / type / minutes / stars / summary / exam / concepts`。
  `type` 取 `section`（默认，进导航）、`home`（首页）、`page`（独立页，如 about）。

## 禁区

- **不改已有 Part / 章 id、不改已有节的 slug**（会打断所有链接）；**新增章/节可以**（只加不改）。2026-11-24 新增了 `c-pre`（第零章），就是按这个做的。
- **不把第一章、第二章的内容提前挪到冲刺层**：冲刺层是模板与真题，学习层是推导，两层职责不同。
- **不在期中范围内写第三章之后的正文**：那属于"期末续学"，只维护路线图。
- **不引入前端框架**：当前是零框架静态站，加 Vue/React 会让构建链变复杂且没必要。
- **不提交 `dist/`、`node_modules/`、`.tmp/`**。
- 不转载其他学校的题目；本校真题可以用，但要保留原件下载链接。

## 已知局限（不要假装解决）

1. 真题只完整转录了 2025–2026 一份；其余三年给逐题考点清单 + 原卷下载（原卷公式是嵌入对象，手工转录有出错风险）。
2. 数值复算对振荡型极限不适用，这类题用界验证，强度弱于解析证明。
3. 难度标注"易 / 中 / 难"是主观判断，参考大纲的难度系数分布，不是官方标注。
4. 站点没有服务端，进度与错题本只存在浏览器 `localStorage`。

## 素材提取工具（在 `.tmp/`，不提交）

如果将来要转录其它年份的真题公式：

```bash
python .tmp/eqdump.py <docx路径>       # 抽出每个 rId 对应的公式图片 + index.json
# 再用 .tmp/montage.ps1 拼成网格图（6 列 × 30 个/张），直接看图转录
```

`.tmp/extract.py` 抽 docx 文本（带 `【EQ:rIdN】` 占位），`.tmp/doc97.py` 抽 Word 97 `.doc`（自写 OLE + 分片表解析器）。
