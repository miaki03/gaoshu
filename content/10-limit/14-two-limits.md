---
title: 1.4 两个重要极限与极限存在准则
slug: 1-4-two-limits
part: p1
chapter: c1
order: 4
type: section
stars: 3
minutes: 22
summary: 第一个重要极限靠"凑"，第二个靠"化 1 加无穷小"，$1^{\infty}$ 型靠取对数。解答题第一题的主武器。
exam: [2022, 2023, 2024, 2025]
concepts: [c-important-limits, c-squeeze, c-one-to-infinity]
---

## 先看懂：两个重要极限为什么分别等于 1 和 e

**读之前**：这一节默认你会四件事：会用 $\lim\limits_{x\to0}$ 和 $\lim\limits_{x\to\infty}$ 这两个记号（$\lim\limits_{x\to0}$ 见 [1.3](/s/1-3-function-limit)；$\lim\limits_{x\to\infty}$ 就是 [1.2](/s/1-2-sequence-limit) 的 $n\to\infty$ 把下标换成 $x$：$x$ 越来越大、没有上界），会算 $\sin 0=0$、$\cos 0=1$，记得 $\tan x=\dfrac{\sin x}{\cos x}$，还会把 $\dfrac{x+2}{x-1}$ 化成 $1+\dfrac{3}{x-1}$（分离常数，见 [0.2](/s/0-2-basics) 第 9.3 节）。符号不认识先查 [0.1 符号怎么读](/s/0-1-symbols)；高中知识忘了查 [0.2 高中基础补丁](/s/0-2-basics)。

### 一句话：这节学完你能做什么

给含 $\sin$、$\tan$ 的 $\dfrac00$ 型极限，或底数趋于 $1$、指数趋于无穷的极限，你要能在两分钟内算出数值，并把凑形状、算指数、写答案、验算这几步写完整，系数一个不漏。

### 本节的新符号

| 记号 / 说法 | 怎么读 | 什么意思 |
| --- | --- | --- |
| $e$ | 读"e"，叫**自然常数**（自然底数） | 一个固定的数，约等于 $2.71828$；就是 $\lim\limits_{n\to\infty}\left(1+\dfrac1n\right)^{n}$ 算出来的数 |
| $\ln x$ | 读"$x$ 的自然对数" | 以 $e$ 为底的对数，回答"$e$ 的几次方等于 $x$"。要用：$\ln e=1$、$\ln1=0$、$\ln(a^{b})=b\ln a$ |
| $\exp(t)$ | 读"exp $t$" | 就是 $e^{t}$，两种写法同义。反过来 $a^{b}=e^{b\ln a}$ |
| $\square$ | 读"方框" | 占位符，代表任何一坨式子；$\square\to0$ 读"方框趋于 0" |
| 无穷小 | 没有专门读法 | 极限为 $0$ 的量，描述"越来越接近 0"的过程，不是"很小的数" |
| $f\sim g$ | 读"$f$ 与 $g$ 等价" | 比值的极限是 $1$（$\lim\dfrac{f}{g}=1$），趋于 0 一样快；只在乘除位置能换 |
| $1^{\infty}$ 型 | 读"1 的无穷次方型" | 底数趋于 $1$、指数趋于无穷的极限；代值只得 $1^{\infty}$，猜不出结果 |
| 夹逼准则 | 没有专门读法 | 一个量被两个都趋于 $A$ 的量夹住，它也只能趋于 $A$ |
| 单调有界 | 没有专门读法 | 单调 = 一直不减或不增；有界 = 值都在两个数之间。两者同时成立，极限一定存在 |

### 核心概念一：第一个重要极限 $\lim\limits_{x\to0}\dfrac{\sin x}{x}=1$

**① 人话。** $x$ 越来越接近 $0$ 时，$\sin x$ 和 $x$ 都接近 $0$，而且几乎一样大；两者一除，比值就靠向 $1$。$\sin$ 后面跟任何趋于 $0$ 的式子都一样。

**② 严格说法。** 读作"当 $x$ 趋于 $0$ 时，$\sin x$ 除以 $x$ 的极限等于 $1$"。推广：只要 $\square\to0$，就有
$$\lim_{\square\to0}\frac{\sin\square}{\square}=1 .$$
注意它是**比值的极限**，不是 $\sin x=x$：$x=0.1$ 时 $\sin0.1$ 约等于 $0.09983$，但 $\dfrac{\sin0.1}{0.1}$ 约等于 $0.99833$，接近 $1$。证明靠夹逼准则（见核心概念四）。

**③ 为什么需要它。** $\dfrac{\sin x}{x}$ 代 $x=0$ 是 $\dfrac00$，直接代入失效，必须有一个记结果的极限当突破口。没有它，含 $\sin$、$\tan$ 的 $\dfrac00$ 型极限都算不动；后面"凑"的就是这个形状。

### 核心概念二：第二个重要极限与数 $e$

**① 人话。** 底数是 $1$ 加一个越来越小的量，指数是它的倒数、越来越大。底数只比 $1$ 多一点，指数反复放大这一点，结果既不是 $1$ 也不是无穷大，而是一个固定的数，约等于 $2.71828$，记作 $e$。

**② 严格说法。**
$$\lim_{x\to\infty}\left(1+\frac1x\right)^{x}=e,\qquad \lim_{x\to0}(1+x)^{\frac1x}=e .$$
两个是同一个极限：令 $t=\dfrac1x$，则 $x\to\infty$ 时 $t\to0^{+}$、$x=\dfrac1t$，代进去得 $\left(1+\frac1x\right)^{x}=(1+t)^{\frac1t}$，就变成右边那个式子。推广：$\square\to0$ 时 $(1+\square)^{\frac1\square}\to e$。$e$ 不是字母，是具体的数。

**③ 为什么需要它。** $1^{\infty}$ 型是未定式：底数趋于 $1$，指数趋于无穷，看上去像"$1$ 的任何次方都是 $1$"；但底数一直大于 $1$、只是很接近 $1$，被指数一放大，结果可大可小。它给出这类问题的基准答案，$e^{x}$、$\ln x$ 都建在它上面。

### 核心概念三：$1^{\infty}$ 型的算法

**① 人话。** 底数只是趋于 $1$，不等于 $1$，有用的是它跟 $1$ 的差距（底数减 $1$）。把差距和指数乘起来，看乘积停在哪，答案就是 $e$ 的乘积次方。

**② 严格说法。** 把底数记作 $u$、指数记作 $v$，设 $u\to1$、$v\to\infty$，且 $\lim v(u-1)$ 存在，记作 $L$，则
$$\lim u^{v}=e^{L}=\exp(L) .$$
来源：$u^{v}=e^{v\ln u}$，而 $u-1\to0$ 时 $\ln u=\ln\bigl(1+(u-1)\bigr)\sim u-1$（$\ln(1+t)$ 与 $t$ 的比值趋于 $1$，本节题 1.4-03 会算，详见 [1.5 等价无穷小](/s/1-5-infinitesimal)），所以指数上的 $v\ln u$ 可换成 $v(u-1)$。固定三步：第一，底数写成 $1+\square$ 且 $\square\to0$；第二，算 $\lim v\square=L$；第三，写 $e^{L}$——多出来的指数跑到 $e$ 的右上角，这一步用到连续函数求极限可以搬进函数里（1.6 才定义连续）。

**③ 为什么需要它。** 考试里的 $1^{\infty}$ 型，底数通常是多项式分式，先做分离常数写成 $1+\square$（做法见 [0.2](/s/0-2-basics) 第 9.3 节）；代值只得到 $1^{\infty}$，不是个数，猜"是 $1$"或"是无穷"都可能错。算法把问题降成算一个分式极限 $\lim v\square$。

### 核心概念四：两个极限存在准则

**① 人话。** 两种情况不用先算出极限也能断定它存在：被两个都奔向同一个数的量夹住的，只能跟着奔向那个数；一直朝一个方向走又被挡住的数列，一定停在某个数上。

**② 严格说法。** **夹逼准则**：若 $g\le f\le h$，且 $\lim g=\lim h=A$，则 $\lim f=A$。**单调有界准则**：数列单调且有界，则极限存在。

**③ 为什么需要它。** $\sin n$、$\cos n$（$n\to\infty$）或 $\sin\dfrac1x$（$x\to0$）这类来回摆的有界量本身没有极限，直接算算不出来；乘上无穷小后被夹住，乘积极限才是 $0$。第一个重要极限本身也是夹逼证出来的，没有它连 $\dfrac{\sin x}{x}\to1$ 都没依据。

### 一个算到底的例子：$\lim\limits_{x\to0}(1+2x)^{\frac1x}$

**第 0 步：先代值看型。** 代 $x=0$：底数是 $1$，指数 $\dfrac1x$ 趋于无穷，是 $1^{\infty}$ 型，不能直接代。

**第 1 步：把底数写成 $1+\square$。** $1+2x$ 已经是这个形状，$\square=2x$；$x\to0$ 时 $2x\to0$，符合要求。

**第 2 步：凑出 $(1+\square)^{\frac1\square}$。** 原来的指数是 $\dfrac1x$，而 $\dfrac1\square=\dfrac{1}{2x}$，差一个 $2$。用指数运算律 $(a^{b})^{c}=a^{bc}$ 把差的 $2$ 提到外面：
$$(1+2x)^{\frac1x}=\left[(1+2x)^{\frac{1}{2x}}\right]^{2}.$$
核对：里面指数 $\dfrac{1}{2x}$ 乘外面的 $2$ 得 $\dfrac1x$，和原来一样。

**第 3 步：算 $L$。** 这里 $u=1+2x$，$v=\dfrac1x$，
$$v\square=\frac1x\cdot2x=2,$$
所以 $L=2$，答案 $e^{2}$。

**第 4 步：验算。** $e^{2}$ 约等于 $7.389$。取 $x=0.01$，$(1.02)^{100}$ 约等于 $7.245$；取 $x=0.001$，$(1.002)^{1000}$ 约等于 $7.374$，越来越靠近 $7.389$，答案对。

### 容易误解的三处

- 很多人以为 $\lim\limits_{x\to0}\dfrac{\sin x}{x}=1$ 是说"$\sin x$ 可以换成 $x$"，其实它说的是**比值的极限**：$\sin0.1$ 约等于 $0.09983$；而且分子分母必须是同一坨 $\square$，所以 $\dfrac{\sin3x}{x}$ 要先补成 $\dfrac{\sin3x}{3x}\cdot3$，答案才是 $3$。
- 很多人以为 $1^{\infty}$ 型就等于 $1$（因为 $1$ 的任何次方都是 $1$），其实底数只是越来越接近 $1$、从来不是 $1$，指数同时在变大，结果要算 $\lim v(u-1)$ 才知道，可能是 $e^{2}$。
- 很多人以为 $e$ 像 $a$、$b$ 那样只是个字母，$\ln x$ 是"$\ln$ 乘 $x$"，其实 $e$ 是一个具体的数（约等于 $2.71828$），$\ln x$ 是函数名，读"$x$ 的自然对数"。

## 锚点结果

三个数，先自己算：

1. $\lim\limits_{x\to0}\dfrac{\tan x}{x}=1$
2. $\lim\limits_{x\to0}(1+2x)^{\frac1x}=e^{2}$
3. $\lim\limits_{x\to\infty}\left(\dfrac{x+2}{x-1}\right)^{x}=e^{3}$

三条都能在 20 秒内做出来，说明这两个重要极限到手了。做不出来看下面的"凑"的写法——**这两个极限的考法百分之百是"凑"，不是直接套**。

## 机制

### 第一个重要极限：$\sin$ 与自变量之比

$$
\lim_{x\to0}\frac{\sin x}{x}=1
$$

为什么成立（不要求会证，但知道来源能防止套错）：在 $0<x<\dfrac{\pi}{2}$ 时有

$$\sin x<x<\tan x .$$

三边同除 $\sin x$（正数，不等号方向不变）得

$$1<\frac{x}{\sin x}<\frac{1}{\cos x} .$$

两边当 $x\to0^+$ 时都趋于 $1$，由夹逼准则得 $\dfrac{x}{\sin x}\to1$，取倒数即 $\dfrac{\sin x}{x}\to1$。左侧同理（$\sin$ 是奇函数、$\cos$ 是偶函数）。

**推广形式**：只要 $\square\to0$，就有 $\dfrac{\sin \square}{\square}\to1$。$\square$ 可以是 $3x$、$x^2$、$\ln(1+x)$ 等任何趋于 $0$ 的表达式。

这就是"凑"的含义：把式子改造成 $\dfrac{\sin\square}{\square}$ 的形状，再确认 $\square\to0$。

$$\lim_{x\to0}\frac{\sin 3x}{x}=\lim_{x\to0}\frac{\sin 3x}{3x}\cdot 3=1\cdot 3=3$$

<!-- ex: 1.4-e2 -->

$$\lim_{x\to0}\frac{\tan x}{x}=\lim_{x\to0}\frac{\sin x}{x}\cdot\frac{1}{\cos x}=1\cdot1=1$$

:::trap
"凑"的时候**乘进去多少就要除出来多少**，不能凭空变系数。$\dfrac{\sin 3x}{x}$ 里为了凑出 $3x$，分子分母同乘 $3$，所以结果带一个 $3$。漏掉这个 $3$ 是这类题最普遍的错。
:::

### 第二个重要极限：$(1+\text{无穷小})^{\text{无穷大}}$

$$
\lim_{x\to\infty}\left(1+\frac1x\right)^{x}=e
\qquad\Longleftrightarrow\qquad
\lim_{x\to0}(1+x)^{\frac1x}=e
$$

两者是同一个极限（令 $t=\frac1x$ 互换，推导见上面「先看懂」的核心概念二）。**它的一般形状是 $1^{\infty}$ 型**：底数趋于 $1$，指数趋于 $\infty$。

**推广**：只要 $\square\to0$，就有 $(1+\square)^{\frac1\square}\to e$。

$$\lim_{x\to0}(1+2x)^{\frac1x}=\lim_{x\to0}\left[(1+2x)^{\frac{1}{2x}}\right]^{2}=e^{2}$$

<!-- ex: 1.4-e1 -->

方括号内是 $(1+\square)^{1/\square}$ 的形状（$\square=2x$），整体再取 $2$ 次方。

### $1^{\infty}$ 型的通用算法

设 $u\to1$，$v\to\infty$，且 $v(u-1)$ 的极限**存在**（这一步必须真能算出来，否则公式不能用），则

$$
\lim u^{v}=\exp\!\left(\lim v\,(u-1)\right)
$$

**为什么**：写 $u^{v}=e^{v\ln u}$，而 $\ln u=\ln\big(1+(u-1)\big)\sim u-1$（即 [1.5](/s/1-5-infinitesimal) 要证的 $\ln(1+t)\sim t$，这里 $t=u-1\to0$），所以 $v\ln u\sim v(u-1)$。指数上换成等价的 $v(u-1)$ 不影响极限（指数函数的连续性）。

**固定三步**：

1. 把底数写成 $1+\square$ 的形状（$\square\to0$）；
2. 算出 $v\cdot\square$ 的极限，记为 $L$；
3. 答案是 $e^{L}$。

例：$\left(\dfrac{x+2}{x-1}\right)^{x}$，先做除法：

$$\frac{x+2}{x-1}=1+\frac{3}{x-1},$$

所以 $\square=\dfrac{3}{x-1}$，$v=x$，于是

$$L=\lim_{x\to\infty}x\cdot\frac{3}{x-1}=3,\qquad \text{原式}=e^{3}.$$

:::trap
三个典型错：<br>① 把 $\square$ 找错（写成 $\frac3x$ 而不是 $\frac3{x-1}$，结果碰巧对但过程错）；<br>② 忘了 $e$ 的底；<br>③ 把 $v$ 当成 $x-1$ 后忘了它趋于无穷。<br>最稳的写法是**先做除法把分子降成常数**，再套公式。
:::

### 极限存在准则（考试只用两条）

| 准则 | 条件 | 结论 |
| --- | --- | --- |
| 夹逼准则 | $g\le f\le h$，且 $\lim g=\lim h=A$ | $\lim f=A$ |
| 单调有界准则 | 单调 + 有界 | 极限存在 |

夹逼的典型场景：$\sin$、$\cos$、$(-1)^n$ 这类**有界但震荡**的量乘上一个无穷小。

$$\lim_{x\to0}x\sin\frac1x=0$$

<!-- ex: 1.4-e3 -->

理由：$\left\lvert x\sin\frac1x\right\rvert\le\lvert x\rvert\to0$。"无穷小 × 有界量 = 无穷小"这句话在 2025–2026 的解答题第 5 题里直接是得分点。

## 速查

### 由两个重要极限导出的常用结果（$x\to0$）

| 极限 | 值 |
| --- | --- |
| $\lim\dfrac{\sin ax}{x}$ | $a$ |
| $\lim\dfrac{\sin ax}{\sin bx}$ | $\dfrac{a}{b}$ |
| $\lim\dfrac{\tan x}{x}$ | $1$ |
| $\lim\dfrac{\arcsin x}{x}$ | $1$ |
| $\lim\dfrac{\arctan x}{x}$ | $1$ |
| $\lim(1+ax)^{\frac bx}$ | $e^{ab}$ |

$x\to\infty$ 时还有一条，注意它的极限过程是 $x\to\infty$（上表都是 $x\to0$）：

| 极限 | 值 |
| --- | --- |
| $\lim\limits_{x\to\infty}\left(1+\dfrac{a}{x}\right)^{bx}$ | $e^{ab}$ |

### $1^{\infty}$ 型速判

| 见到 | 动作 |
| --- | --- |
| 底数 $\to1$，指数 $\to\infty$ | 取 $e^{\lim v(u-1)}$ |
| 底数形如 $\dfrac{\text{多项式}}{\text{多项式}}$ | 先做除法变成 $1+\dfrac{c}{x+\cdots}$ |
| 见到 $(\cos x)^{1/x^{2}}$ 这种式子（底数 $\cos x$、指数 $\dfrac{1}{x^{2}}$） | 先写 $\cos x=1+(\cos x-1)$，$\square=\cos x-1\sim-\frac{x^2}{2}$ |

## 题

:::problem id=1.4-01 level=中 source="本站自编"
求 $\lim\limits_{x\to\infty}\left(\dfrac{x+2}{x-1}\right)^{x}$。

:::ans
第一步：把分子凑成分母的倍数，也就是分离常数（高中分式变形）。因为 $x+2=(x-1)+3$，所以

$$\frac{x+2}{x-1}=\frac{(x-1)+3}{x-1}=1+\frac{3}{x-1}.$$

这样底数就写成了 $1+\square$ 的形状，其中 $\square=\dfrac{3}{x-1}\to0$；指数 $v=x\to\infty$。底数趋于 $1$、指数趋于无穷大，这就是 $1^{\infty}$ 型。

$1^{\infty}$ 型有固定算法，它背后就是[第二个重要极限](/s/0-3-theorems)（0.3 定理速查里列了这一条）：把底数写成 $1+\square$ 后，先算 $L=\lim v\square$——也就是"指数 × $\square$"，这里 $\square$ 就是"底数 $-1$"——答案是 $e^{L}$。

第二步，算指数上的极限：

$$L=\lim_{x\to\infty}x\cdot\frac{3}{x-1}=\lim_{x\to\infty}\frac{3x}{x-1}=3 ,$$

最后一步是把分子分母同除以 $x$：$\dfrac{3x}{x-1}=\dfrac{3}{1-\frac1x}$，而 $\dfrac1x\to0$，所以它趋于 $\dfrac{3}{1-0}=3$。

于是原式 $=e^{L}=e^{3}$。

**验算**：用很大的数代入（比如 $x=10^{8}$），得 $\left(\dfrac{x+2}{x-1}\right)^{x}\approx20.0855$；而 $e^{3}\approx20.0855$，两者对得上。
:::
:::

:::problem id=1.4-02 level=易 source="本站自编"
求 $\lim\limits_{x\to0}\dfrac{\sin 3x}{\sin 2x}$。

:::ans
思路：上下各自凑成 $\dfrac{\sin\square}{\square}$ 的形状。用[第一个重要极限](/s/0-3-theorems)：当 $\square\to0$ 时 $\dfrac{\sin\square}{\square}\to1$——也就是说，$\sin$ 一个趋于 $0$ 的角再除以这个角本身，比值趋于 $1$。

把分子分母各自乘上缺的系数（乘进去多少就要除回来多少）：

$$\frac{\sin 3x}{\sin 2x}=\frac{\dfrac{\sin 3x}{3x}\cdot 3x}{\dfrac{\sin 2x}{2x}\cdot 2x}=\frac{\dfrac{\sin 3x}{3x}}{\dfrac{\sin 2x}{2x}}\cdot\frac{3x}{2x}.$$

当 $x\to0$ 时 $3x\to0$，由第一个重要极限得 $\dfrac{\sin 3x}{3x}\to1$；又因为 $2x\to0$，同样由第一个重要极限得 $\dfrac{\sin 2x}{2x}\to1$。另外 $\dfrac{3x}{2x}=\dfrac32$（$x\ne0$，可以约掉）。

分子、分母的极限都是 $1$（分母的极限不为 $0$），所以极限的商等于商的极限：

$$\lim_{x\to0}\frac{\sin 3x}{\sin 2x}=\frac{1}{1}\cdot\frac32=\frac32 .$$

:::trap
不要写成 $\dfrac{3x}{2x}$ 就直接得 $\dfrac32$ 而不说明理由——过程分要的是"两个重要极限各用一次"。在解答题里要把 $\dfrac{\sin3x}{3x}\to1$ 写出来。
:::
:::
:::

:::problem id=1.4-03 level=中 source="本站自编"
求 $\lim\limits_{x\to0}\dfrac{\ln(1+x)}{x}$。

:::ans
用的工具是[第二个重要极限](/s/0-3-theorems)：$\lim\limits_{x\to0}(1+x)^{\frac1x}=e$——底数 $1+x$ 趋于 $1$、指数 $\frac1x$ 趋于无穷大时，这个极限等于 $e$。

第一步，用对数运算律 $\dfrac1x\ln(1+x)=\ln(1+x)^{\frac1x}$（这是高中的 $b\ln a=\ln a^b$），把分式变成"$\ln$ 一个幂"：

$$\frac{\ln(1+x)}{x}=\frac1x\ln(1+x)=\ln(1+x)^{\frac1x}.$$

注意 $\ln(1+x)^{\frac1x}$ 的意思是 $\ln\left[(1+x)^{\frac1x}\right]$：幂写在对数符号的右上方，表示先算里面的幂，再对结果取对数。

第二步，把 $\lim$ 搬进 $\ln$ 里面。依据是：$\ln$ 在正数处连续（连续的定义见 [1.6 连续性](/s/1-6-continuity)），而连续函数求极限时极限号可以搬进函数里面，即 $\lim\ln u=\ln(\lim u)$。这里被取对数的那一串 $(1+x)^{\frac1x}\to e>0$，条件满足，所以

$$\lim_{x\to0}\frac{\ln(1+x)}{x}=\lim_{x\to0}\ln(1+x)^{\frac1x}=\ln\left[\lim_{x\to0}(1+x)^{\frac1x}\right]=\ln e=1 .$$

最后一步用了 $\ln e=1$：$\ln$ 就是以 $e$ 为底的对数，$e$ 的一次方等于 $e$，所以它的对数是 $1$。

**顺带**：由此就得到 1.5 节要用的等价无穷小 $\ln(1+x)\sim x$。记号 $\sim$ 读作"等价于"，意思是两者之比趋于 $1$；本节刚算的正是 $\dfrac{\ln(1+x)}{x}\to1$，所以它们等价（详见 [1.5 等价无穷小](/s/1-5-infinitesimal)）。
:::
:::

:::key
解答题第 1 题（8 分）几乎一定是这一节的方法：要么"凑"第一个重要极限，要么把 $1^{\infty}$ 化成 $e^{\lim v(u-1)}$。**两个都写熟练，这 8 分就是稳的。**
:::
