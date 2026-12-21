---
title: 4.2 换元积分法：先凑微分，再三角代换
slug: 4-2-substitution
part: p3
chapter: c4
order: 2
type: section
stars: 3
minutes: 30
summary: 检测题 4-2(1) 是 8 空凑微分加 8 道计算，4-2(2) 是 6 道三角代换。套路只有两个：把 φ'(x)dx 凑成 dφ(x)，或用 x=a sin t 把根号换成三角函数。
concepts: [c-substitution]
---

## 先看懂：把式子里的一坨换成字母，让积分变成表里的样子

**读之前**：这一节默认你会 5 件事：把 $x^{2}$ 求导得 $2x$，会用链式法则（外层导数乘内层导数）（[2.3 求导法则](/s/2-3-rules)）；看懂 $d(3x)=3\,dx$ 这种"求导后补一个 $dx$"的写法（[0.1 符号怎么读](/s/0-1-symbols) 第三节）；认得 4.1 的基本积分表，比如 $\int\dfrac{du}{u}=\ln|u|+C$、$\int e^{u}du=e^{u}+C$（[4.1 不定积分](/s/4-1-antiderivative)；$\ln$ 与 $e$ 见 [0.2 高中基础补丁](/s/0-2-basics) 第一节）；知道 $\sec t=\dfrac{1}{\cos t}$、$\arcsin x$ 是"正弦值等于 $x$ 的那个角"（[0.2](/s/0-2-basics) 第二、三节）；会用降次公式 $\sin^{2}t=\dfrac{1-\cos2t}{2}$ 和倍角公式 $\sin2t=2\sin t\cos t$（[0.2](/s/0-2-basics) 第二节）。符号不认识先查 [0.1 符号怎么读](/s/0-1-symbols)；高中知识忘了查 [0.2 高中基础补丁](/s/0-2-basics)。

### 一句话：这节学完你能做什么

给一个像 $\int x\,e^{x^{2}}dx$、$\int\dfrac{\ln x}{x}dx$ 的积分，你要能指出哪一坨是内层、把它记成 $u$、把剩下的因子收成 $du$，算出结果再换回 $x$；给一个带 $\sqrt{a^{2}-x^{2}}$ 的积分，你要能写出 $x=a\sin t$ 和 $t$ 的范围，把根号去掉、算完再换回 $x$。

### 本节的新符号

| 记号 / 术语 | 怎么读 | 什么意思 |
| --- | --- | --- |
| $\varphi$、$f$ | "斐（fai）"、"f" | 复合函数里，里层（内层）那个函数记作 $\varphi$、$u=\varphi(x)$，外面那一层记作 $f$。例如 $e^{x^{2}}$ 里层是 $x^{2}$，外层是取 $e$ 的幂（[0.1](/s/0-1-symbols) 第八节）。 |
| $d(\cdot)$、$du$ | "d 括号"、"d u" | $d(\text{式子})$ 表示"求导后补一个 $dx$"：$d(\varphi(x))=\varphi'(x)\,dx$；取 $u=\varphi(x)$ 就得 $du=\varphi'(x)\,dx$。例如 $d(3x)=3\,dx$，反过来 $dx=\frac13d(3x)$（[0.1](/s/0-1-symbols) 第三节）。 |
| 第一类换元法（凑微分） | "凑微分" | 把 $\varphi'(x)\,dx$ 整块看成 $d\varphi(x)$，积分变成 $\int f(u)\,du$；写 $u$ 只是给内层起个临时名字，最后要换回来（[0.1](/s/0-1-symbols) 第四节）。 |
| 第二类换元法（三角代换） | "三角代换" | 主动令 $x=a\sin t$、$x=a\tan t$、$x=a\sec t$（$a>0$ 是常数），把根号里的式子凑成整个一个平方、开出来不带加减号；这里真的换了变量，算完必须换回 $x$。 |
| $t$、$t$ 的范围 | "t"、"t 的范围" | 三角代换里替换 $x$ 的那个角，以及随代换写出的 $t$ 的区间；例如 $x=a\sin t$ 时，$t$ 的范围是 $\left[-\dfrac\pi2,\dfrac\pi2\right]$。范围决定开根号时带不带绝对值（[0.2](/s/0-2-basics) 第四节）。 |
| $\sec t$ | "sec t" | 正割，$\sec t=\dfrac{1}{\cos t}$；$t$ 在 $\left(-\dfrac\pi2,\dfrac\pi2\right)$ 里时 $\sec t>0$（[0.2](/s/0-2-basics) 第二节）。 |
| $\arcsin x$、$\arccos x$ | "arc sin x"、"arc cos x" | 已知正弦值或余弦值反求角：$\sin t=x$ 的那个角记作 $\arcsin x$，只在 $\left[-\dfrac\pi2,\dfrac\pi2\right]$ 里取；$\arccos x$ 在 $[0,\pi]$ 里取（[0.2](/s/0-2-basics) 第三节）。 |
| $\arctan x$ | "arc tan x" | 已知正切值反求角：$\tan t=x$ 的那个角记作 $\arctan x$，只在 $\left(-\dfrac\pi2,\dfrac\pi2\right)$ 里取。它在速查表里出现（$t=\arctan\dfrac xa$、$d(\arctan x)=\dfrac{dx}{1+x^{2}}$），导数见 [2.3 求导法则](/s/2-3-rules)，反三角函数的表在 [0.2 高中基础补丁](/s/0-2-basics) 第三节。 |
| $\operatorname{arcsec}$ | "arc sec" | 已知正割值反求角。本节正文只在 4.2-06 的易错提示里出现一次，它是 $t=\arccos\dfrac2x$ 的另一种写法，本站不要求会用。 |
| 降次公式、倍角公式 | "降次"、"倍角" | $\sin^{2}t=\dfrac{1-\cos2t}{2}$ 把平方降成一次，$\sin2t=2\sin t\cos t$ 把二倍角拆开；三角换元算到 $\sin^{2}t$ 时要用（[0.2](/s/0-2-basics) 第二节）。 |

### 核心概念一：第一类换元（凑微分）——把链式求导反过来

**① 人话。** 复合函数求导要"外层导数乘内层导数"。反过来看：如果被积式里外层函数和内层函数的导数正好都在，那整块就是一个复合函数求导的结果；把内层整块记成一个字母 $u$，式子就变成基本积分表里查得到的形状。

**② 严格说法。** 把外层函数 $f$ 的原函数记成 $F$（$F'=f$），对 $F(\varphi(x))$ 用链式法则：$\dfrac{d}{dx}F(\varphi(x))=F'(\varphi(x))\varphi'(x)$，两边乘 $dx$，得 $dF(\varphi(x))=f(\varphi(x))\varphi'(x)\,dx$，反过来读就是

$$\int f(\varphi(x))\,\varphi'(x)\,dx=\int f(u)\,du,\qquad u=\varphi(x).$$

左边整块 $\varphi'(x)\,dx$ 就是 $du$；这里 $dx$ 是 [0.1](/s/0-1-symbols) 第四节说的第二层身份（可以参与运算的微分）。认内层的方法：把被积式里最里面那一坨求导，看结果是不是剩下的因子；差一个常数倍就补系数，差的不是常数倍这个方法用不了。算完把 $u$ 换回 $\varphi(x)$，写 $+C$。

**③ 为什么需要它。** 4.1 的表只列了基本积分公式，$\cos 3x$、$x e^{x^{2}}$、$\dfrac{\ln x}{x}$ 都不在表里。不换元就只能回定义硬算；换元后它们分别变成 $\int\cos u\,du$、$\int e^{u}du$、$\int u\,du$，全是表里的一行。检测题 4-2(1) 的 8 道计算全靠这一步。

### 核心概念二：第二类换元（三角代换）——主动换掉 $x$，让根号消失

**① 人话。** 根号里是 $a^{2}-x^{2}$、$a^{2}+x^{2}$、$x^{2}-a^{2}$ 这三种平方和或平方差时，式子里没有现成的内层导数可凑，得主动把 $x$ 换成一个三角函数。换完根号里变成 $\cos^{2}t$、$\sec^{2}t$、$\tan^{2}t$ 这类整个一个平方，开出来不带加减号，根号就没了，剩下 $\sin t$、$\cos t$ 的式子，可以查表。

**② 严格说法。** 靠三个恒等式 $1-\sin^{2}t=\cos^{2}t$、$1+\tan^{2}t=\sec^{2}t$、$\sec^{2}t-1=\tan^{2}t$，三种代换是：

| 根号 | 代换 | 写的范围 | 代换后根号 |
| --- | --- | --- | --- |
| $\sqrt{a^{2}-x^{2}}$ | $x=a\sin t$ | $t$ 的范围是 $\left[-\dfrac\pi2,\dfrac\pi2\right]$，这段 $\cos t\ge0$ | $a\cos t$ |
| $\sqrt{a^{2}+x^{2}}$ | $x=a\tan t$ | $t$ 的范围是 $\left(-\dfrac\pi2,\dfrac\pi2\right)$，这段 $\sec t>0$ | $a\sec t$ |
| $\sqrt{x^{2}-a^{2}}$（只做 $x>a$） | $x=a\sec t$ | $t$ 的范围是 $\left(0,\dfrac\pi2\right)$，这段 $\tan t>0$ | $a\tan t$ |

换完四件事一件不能少：换 $x$、换 $dx$、写出 $t$ 的范围、最后换回 $x$。回代时由 $\sin t=\dfrac xa$ 反解 $t=\arcsin\dfrac xa$，这一步和写的范围对得上才成立：$\arcsin$ 只返回 $\left[-\dfrac\pi2,\dfrac\pi2\right]$ 里的角，而写的范围正是这一段。

**③ 为什么需要它。** 4.1 的表里查不到 $\dfrac{\sqrt{x^{2}-4}}{x}$、$\dfrac{x^{2}}{\sqrt{1-x^{2}}}$ 这两条。代换后它们变成 $\tan^{2}t$、$\sin^{2}t$ 这类，用恒等式和降次公式就能查表积出来。检测题 4-2(2) 的 6 道题全是这个套路；不写 $t$ 的范围，开根号那一步 $\sqrt{a^{2}\cos^{2}t}=a\cos t$ 就没有依据。

### 一个算到底的例子：$\displaystyle\int\dfrac{2x}{1+x^{2}}\,dx$

1. 认内层：最里面那一坨是 $1+x^{2}$，记 $u=1+x^{2}$。
2. 算 $du$：$du=(1+x^{2})'dx=2x\,dx$；被积式里正好有 $2x\,dx$，整块就是 $du$。
3. 换进去：$\displaystyle\int\dfrac{2x}{1+x^{2}}dx=\int\dfrac{du}{u}$。
4. 查表：$\displaystyle\int\dfrac{du}{u}=\ln|u|+C$；换回 $u=1+x^{2}$，因为 $1+x^{2}>0$，绝对值可以直接写成括号：$\ln(1+x^{2})+C$。
5. 验算：严格验算是把结果求导化简回被积函数（链式法则见 [2.3](/s/2-3-rules)）：$\left[\ln(1+x^{2})\right]'=\dfrac{1}{1+x^{2}}\cdot2x=\dfrac{2x}{1+x^{2}}$，回到了被积函数。再用具体数字核对：$x=1$ 处被积函数值是 $\dfrac{2}{1+1}=1$；让 $x$ 从 $1$ 挪到 $1.001$，$\ln(1+1.001^{2})=\ln2.002001\approx0.694147$，而 $\ln2\approx0.693147$，差 $0.001000$，除以挪的 $0.001$ 得 $1.000$，对上了。

### 容易误解的三处

- 很多人以为第一类换元"不许出现 $u$、变量必须一直是 $x$"；其实是：不写 $u$、只把 $dx$ 凑成 $d\varphi(x)$ 能做，写成 $u=\varphi(x)$ 也能做，两种都对，只是最后都要换回 $x$、写 $+C$。
- 很多人以为三角代换做完"换 $x$、换 $dx$、换回 $x$"三件事就够了；其实是四件事，还要写出 $t$ 的范围——范围保证 $\cos t\ge0$，开根号才能直接写 $\sqrt{a^{2}\cos^{2}t}=a\cos t$。
- 很多人以为 $d(3x)$ 就等于 $dx$，于是把 $\int\cos 3x\,dx$ 写成 $\sin 3x+C$；其实是 $d(3x)=3\,dx$，$dx=\frac13d(3x)$，答案是 $\frac13\sin 3x+C$，求导验算 $\left(\frac13\sin 3x\right)'=\frac13\cos 3x\cdot3=\cos 3x$。

## 这节怎么用

检测题 4-2 分两张卷子，共三类题。**先做，做不动再看下面的讲解。**

| 题号 | 题型 | 考什么 | 对照题 |
| --- | --- | --- | --- |
| 4-2(1) 一、1–8 | 填空 | 认出 $\varphi'(x)dx=d\varphi(x)$，把系数补齐 | 4.2-01 |
| 4-2(1) 二、1–8 | 计算 | 凑完微分直接套 4.1 的基本积分表 | 4.2-02、4.2-03 |
| 4-2(2) 一、1–6 | 计算 | 三角代换去掉根号，结果回代成 $x$ | 4.2-04、4.2-05、4.2-06 |

两类方法的名字要分清：**第一类换元法**（凑微分）改的是"微分的形式"，变量一直是 $x$；**第二类换元法**（三角代换）真的换掉了变量，最后必须换回来。

上一节：[4.1 不定积分](/s/4-1-antiderivative)给了表，这一节学怎么把式子变成表里的形状。

## 一、凑微分：把 $\varphi'(x)dx$ 看成 $d\varphi(x)$

起点是复合函数求导的逆运算：复合函数求导就是"外层导数乘内层导数"，里层那个函数记作 $\varphi$、外层记作 $f$（忘了就回 [2.3 求导法则](/s/2-3-rules) 查链式法则）。把 $f$ 的原函数记成 $F$（$F'=f$），复合函数 $F(\varphi(x))$ 求导是
$$\frac{d}{dx}F(\varphi(x))=f(\varphi(x))\,\varphi'(x).$$
这里 $d(\cdot)$ 的意思是"对括号里的式子求导、再补一个 $dx$"，所以 $d(3x)=(3x)'dx=3\,dx$，反过来 $dx=\dfrac13d(3x)$；$dx$ 能像数一样乘除，是因为它是 [0.1 符号怎么读](/s/0-1-symbols) 第三、四节说的可以参与运算的微分（来历见 [2.8 微分](/s/2-8-differential)）。两边同时乘 $dx$，就得到微分形式
$$dF(\varphi(x))=f(\varphi(x))\,\varphi'(x)\,dx .$$
反过来用：**看到 $f(\varphi(x))\varphi'(x)dx$，就等于看到 $F(\varphi(x))$ 的微分 $dF(\varphi(x))$。** 于是

$$\int f(\varphi(x))\,\varphi'(x)\,dx=\int f(u)\,du,\qquad u=\varphi(x).$$

右边直接查 4.1 的基本表。所以凑微分的全部工作只有一件：**认出 $\varphi$ 是谁，把 $\varphi'(x)dx$ 收成 $du$。**

:::key
怎么认 $\varphi$：把被积式里"最里面那一坨"拿出来求导，看它的导数（差一个常数倍）是不是剩下的因子。

| 被积式 | 拿谁求导 | 结果 |
| --- | --- | --- |
| $x\,e^{x^{2}}$ | $u=x^{2}$，$u'=2x$ | 剩下的 $x$ 正好差个 $2$ |
| $\dfrac{\ln x}{x}$ | $u=\ln x$，$u'=\dfrac1x$ | 剩下的 $\dfrac1x$ 正好 |
| $\cos 3x$ | $u=3x$，$u'=3$ | 只剩常数，补 $\dfrac13$ |

导数差一个常数，就把那个常数除过去；差的不是常数，这个方法用不了。
:::

:::problem id=4.2-01 level=易 source="本校检测题 4-2(1) 一、1 同类"
填空：$\displaystyle\int\cos 3x\,dx=$ ______。

:::ans
**答案：$\dfrac13\sin 3x+C$。**

因为是 $3x$ 而不是 $x$，先把 $3x$ 当成 $u$。先把 $d(\cdot)$ 这个记号说清楚：$d(\cdot)$ 就是"对括号里的式子求导、再补一个 $dx$"，所以 $d(3x)=(3x)'\,dx=3\,dx$；两边除以 $3$，得 $dx=\dfrac13d(3x)$（记号的完整解释见 [0.1 符号怎么读](/s/0-1-symbols)，$d$ 的来历见 [2.8 微分](/s/2-8-differential)）。把这句代进去：

$$\int\cos 3x\,dx=\frac13\int\cos(3x)\,d(3x)=\frac13\int\cos u\,du=\frac13\sin u+C=\frac13\sin 3x+C .$$

**验算**：$\left(\dfrac13\sin 3x\right)'=\dfrac13\cos 3x\cdot 3=\cos 3x$，对上了。

:::trap
这类填空**几乎全部错在系数上**。规律是 $dx=\dfrac1a\,d(ax)$——里面乘了几倍，外面就除几倍。$\int\cos 3x\,dx$ 是 $\frac13$，$\int e^{2x}dx$ 是 $\frac12$，$\int\sin 5x\,dx$ 是 $-\frac15\cos 5x$。**先补系数，再积分，最后验算求导。**验算要用的求导公式（$(\sin u)'=\cos u$、链式法则、乘积法则）忘了就回 [2.3 求导法则](/s/2-3-rules) 查。
:::
:::
:::

:::problem id=4.2-02 level=中 source="本校检测题 4-2(1) 二、1 同类"
计算 $\displaystyle\int x\,e^{x^{2}}dx$。

:::ans
**第一步：定 $u$。** 最里面的是 $x^{2}$，取 $u=x^{2}$，则 $du=2x\,dx$，即 $x\,dx=\dfrac12du$。

**第二步：换进去。**
$$\int x e^{x^{2}}dx=\int e^{x^{2}}\cdot x\,dx=\int e^{u}\cdot\frac12du=\frac12\int e^{u}du=\frac12e^{u}+C .$$

**第三步：换回 $x$。**
$$\int x e^{x^{2}}dx=\frac12e^{x^{2}}+C .$$

**验算**：$\left(\dfrac12e^{x^{2}}\right)'=\dfrac12e^{x^{2}}\cdot 2x=x e^{x^{2}}$，对上了。

:::key
这类题的写法固定成三行：**取 $u$ → 换完积分 → 换回 $x$**。第三步不能省：不定积分的答案必须是 $x$ 的函数，写成 $\frac12e^{u}+C$ 会被判错。
:::
:::
:::

:::problem id=4.2-03 level=中 source="本校检测题 4-2(1) 二、2 同类"
计算 $\displaystyle\int\frac{\ln x}{x}\,dx$。

:::ans
**第一步：定 $u$。** 取 $u=\ln x$，则 $du=\dfrac1x dx$。被积式里正好有一个 $\dfrac{dx}{x}$。

**第二步：换进去。**
$$\int\frac{\ln x}{x}dx=\int\ln x\cdot\frac{dx}{x}=\int u\,du=\frac{u^{2}}{2}+C .$$

**第三步：换回 $x$。**
$$\int\frac{\ln x}{x}dx=\frac12(\ln x)^{2}+C .$$

**验算**：$\left(\dfrac12(\ln x)^{2}\right)'=\dfrac12\cdot 2\ln x\cdot\dfrac1x=\dfrac{\ln x}{x}$，对上了。

:::practice
$\dfrac{dx}{x}=d(\ln x)$ 这一条要背成条件反射。凡是"分母有一个 $x$、分子是 $\ln x$ 的函数"，都先用它。同一招还能处理 $\int\dfrac{dx}{x\ln x}=\ln\lvert\ln x\rvert+C$、$\int\dfrac{\ln^{3}x}{x}dx=\dfrac{(\ln x)^4}{4}+C$。
:::
:::
:::

## 二、第二类换元：三角代换去根号

凑微分只能处理"导数已经藏在式子里"的情形。遇到 $\sqrt{a^{2}-x^{2}}$ 这种根号，式子里没有现成的导数可凑，这时换成**三角函数**，让根号整体变成单项式。

先把正割说清楚：$\sec t=\dfrac{1}{\cos t}$，也就是"余弦的倒数"（$\csc t=\dfrac{1}{\sin t}$、$\cot t=\dfrac{1}{\tan t}$ 同理；符号表见 [0.2 高中基础补丁](/s/0-2-basics)）。下面所有 $\sec$ 都按这个理解。

原理是三个恒等式：

$$1-\sin^{2}t=\cos^{2}t,\qquad 1+\tan^{2}t=\sec^{2}t,\qquad \sec^{2}t-1=\tan^{2}t .$$

| 根式 | 代换 | 代换后根号变成 | 规定范围 |
| --- | --- | --- | --- |
| $\sqrt{a^{2}-x^{2}}$ | $x=a\sin t$ | $\sqrt{a^{2}\cos^{2}t}=a\cos t$ | $t\in\left[-\frac\pi2,\frac\pi2\right]$ |
| $\sqrt{a^{2}+x^{2}}$ | $x=a\tan t$ | $\sqrt{a^{2}\sec^{2}t}=a\sec t$ | $t\in\left(-\frac\pi2,\frac\pi2\right)$ |
| $\sqrt{x^{2}-a^{2}}$ | $x=a\sec t$（只处理 $x>a$） | $\sqrt{a^{2}\tan^{2}t}=a\tan t$ | $t\in\left(0,\frac\pi2\right)$，此处 $\tan t>0$ |

四件事必须做全：**换 $x$、换 $dx$、写清 $t$ 的范围、最后换回 $x$**。

答题时那句"设 $x=a\sin t$"要**把范围一起写出来**：设 $x=a\sin t$，$t\in\left[-\frac\pi2,\frac\pi2\right]$。范围不只是为了让 $x$ 和 $t$ 一一对应、能从 $\sin t=\dfrac xa$ 反解出 $t$，更关键的是它保证 $\cos t\ge0$，开根号时才能直接写 $\sqrt{a^{2}-x^{2}}=a\cos t$ 而不带绝对值。只写"设 $x=a\sin t$"、不写范围，这一步就没有依据。

:::key
**这不是我的要求，是原卷的格式。** 检测题 4-2(2) 每道计算题的解答都写成"令 $x=\square$（$\square$），则 $dx=\cdots$"——**括号里印的就是 $t$ 的范围**。也就是说写范围本身就是得分点，不是可写可不写的补充说明。
:::

:::trap
三个最常见的错：① 换了 $x$ 忘了换 $dx$（$dx=a\cos t\,dt$ 不能丢）；② 结果停在 $t$ 上，没换回 $x$；③ 回代时把 $\sin t=x$ 直接写成 $t=x$。回代的正确做法是用恒等式反解：$\sin t=\dfrac xa$ 得 $t=\arcsin\dfrac xa$，$\cos t=\dfrac{\sqrt{a^{2}-x^{2}}}{a}$。（$\arcsin$ = **已知正弦值反求角**，它只返回 $\left[-\frac\pi2,\frac\pi2\right]$ 里的那个角；正因为第一步把 $t$ 圈在这个范围里，才能这样直接反解。反三角函数的表在 [0.2 高中基础补丁](/s/0-2-basics)。）
:::

:::problem id=4.2-04 level=难 source="本校检测题 4-2(2) 一、1 同类"
计算 $\displaystyle\int\frac{x^{2}}{\sqrt{1-x^{2}}}\,dx$。

:::ans
**第一步：代换。** 出现 $\sqrt{1-x^{2}}$，取 $x=\sin t$，$t\in\left[-\dfrac\pi2,\dfrac\pi2\right]$（写出来，它保证 $\cos t\ge0$），则 $dx=\cos t\,dt$，且 $\sqrt{1-x^{2}}=\cos t$。

**第二步：换进去并化简。**
$$\int\frac{x^{2}}{\sqrt{1-x^{2}}}dx=\int\frac{\sin^{2}t}{\cos t}\cdot\cos t\,dt=\int\sin^{2}t\,dt .$$

**第三步：降次。** 用降次公式 $\sin^{2}t=\dfrac{1-\cos 2t}{2}$（降次公式、下一步的倍角公式 $\sin 2t=2\sin t\cos t$ 都是高中的三角变形，忘了回 [0.2 高中基础补丁](/s/0-2-basics) 第二节查）：
$$\int\sin^{2}t\,dt=\frac12\int(1-\cos 2t)dt=\frac t2-\frac{\sin 2t}{4}+C .$$

**第四步：回代。** 用倍角公式 $\sin 2t=2\sin t\cos t$，把 $\dfrac{\sin 2t}{4}$ 写回 $x$：
$$\frac{\sin 2t}{4}=\frac{2\sin t\cos t}{4}=\frac12 x\sqrt{1-x^{2}} .$$
再由 $\sin t=x$ 得 $t=\arcsin x$（$\arcsin$ 返回的正是 $\left[-\frac\pi2,\frac\pi2\right]$ 里的角，跟第一步写死的范围一致，所以这样反解成立），于是
$$\int\frac{x^{2}}{\sqrt{1-x^{2}}}dx=\frac12\arcsin x-\frac12x\sqrt{1-x^{2}}+C .$$

**验算**：对上式求导，
$$\frac{1}{2\sqrt{1-x^{2}}}-\frac12\left(\sqrt{1-x^{2}}-\frac{x^{2}}{\sqrt{1-x^{2}}}\right)=\frac{1}{2\sqrt{1-x^{2}}}-\frac{1-2x^{2}}{2\sqrt{1-x^{2}}}=\frac{x^{2}}{\sqrt{1-x^{2}}} .$$
对上了。

（这里用了 $(\arcsin x)'=\dfrac{1}{\sqrt{1-x^{2}}}$、乘积法则和链式法则，公式都在 [2.3 求导法则](/s/2-3-rules)。）

:::key
回代的固定动作：**先算 $\sin t$、$\cos t$、$\tan t$ 各等于 $x$ 的什么，再代进结果。** 这里是 $\sin t=x$、$\cos t=\sqrt{1-x^{2}}$、$t=\arcsin x$。三个一起列出来，就不会漏。
:::
:::
:::

:::problem id=4.2-05 level=中 source="本校检测题 4-2(2) 一、2 同类"
计算 $\displaystyle\int\frac{dx}{(1+x^{2})^{3/2}}$。

:::ans
**第一步：代换。** 出现 $\sqrt{1+x^{2}}$ 的幂，取 $x=\tan t$，$t\in\left(-\dfrac\pi2,\dfrac\pi2\right)$（保证 $\sec t>0$），则 $dx=\sec^{2}t\,dt$，且 $(1+x^{2})^{3/2}=\sec^{3}t$。

**第二步：换进去。**
$$\int\frac{dx}{(1+x^{2})^{3/2}}=\int\frac{\sec^{2}t}{\sec^{3}t}dt=\int\frac{1}{\sec t}dt=\int\cos t\,dt=\sin t+C .$$

根号的 $3$ 次幂和 $dx$ 带来的 $\sec^{2}t$ 刚好约掉两层，只剩 $\cos t$。

**第三步：回代。** $\tan t=x$ 就是说 $\tan t=\dfrac{x}{1}$：画直角三角形，对边取 $x$、邻边取 $1$。勾股定理说的是"直角三角形两条直角边的平方和等于斜边的平方"，所以斜边 $=\sqrt{x^{2}+1^{2}}=\sqrt{1+x^{2}}$。而 $\sin t$ 等于对边比斜边，即 $\sin t=\dfrac{x}{\sqrt{1+x^{2}}}$。所以
$$\int\frac{dx}{(1+x^{2})^{3/2}}=\frac{x}{\sqrt{1+x^{2}}}+C .$$

**验算**：这里用了商法则和链式法则（[2.3 求导法则](/s/2-3-rules)）：$\left(\dfrac{x}{\sqrt{1+x^{2}}}\right)'=\dfrac{\sqrt{1+x^{2}}-x\cdot\frac{x}{\sqrt{1+x^{2}}}}{1+x^{2}}=\dfrac{1}{(1+x^{2})^{3/2}}$，对上了。

:::key
含 $1+x^{2}$ 的题用 $x=\tan t$，原因是 $1+\tan^{2}t=\sec^{2}t$ 能把"$1+$ 平方"直接压成一项，而 $\sec$ 的倒数就是 $\cos$，好积。看到 $\dfrac{1}{(1+x^{2})^{n}}$ 或 $\sqrt{1+x^{2}}$，就是这条路。
:::
:::
:::

:::problem id=4.2-06 level=难 source="本校检测题 4-2(2) 一、3 同类"
计算 $\displaystyle\int\frac{\sqrt{x^{2}-4}}{x}\,dx$（$x>2$）。

:::ans
**第一步：代换。** 出现 $\sqrt{x^{2}-4}$，$a=2$，取 $x=2\sec t$，$t\in\left(0,\dfrac\pi2\right)$（$x>2$，保证 $\tan t>0$），则 $dx=2\sec t\tan t\,dt$，且 $\sqrt{x^{2}-4}=2\tan t$。

**第二步：换进去。**
$$\int\frac{\sqrt{x^{2}-4}}{x}dx=\int\frac{2\tan t}{2\sec t}\cdot 2\sec t\tan t\,dt=2\int\tan^{2}t\,dt .$$

**第三步：用 $\tan^{2}t=\sec^{2}t-1$，再查表。**
$$2\int\tan^{2}t\,dt=2\int(\sec^{2}t-1)dt=2(\tan t-t)+C .$$

**第四步：回代。** 先由 $x=2\sec t$ 得 $\sec t=\dfrac x2$，再由 $1+\tan^{2}t=\sec^{2}t$ 得 $\tan^{2}t=\dfrac{x^{2}-4}{4}$；$t\in\left(0,\dfrac\pi2\right)$ 时 $\tan t>0$，所以取正号得 $\tan t=\dfrac{\sqrt{x^{2}-4}}{2}$，即 $2\tan t=\sqrt{x^{2}-4}$。反过来 $\cos t=\dfrac{1}{\sec t}=\dfrac2x$，由 $\cos$ 的值反求角得 $t=\arccos\dfrac2x$（$\arccos$ = 已知余弦值反求角，见 [0.2 高中基础补丁](/s/0-2-basics)）。于是
$$\int\frac{\sqrt{x^{2}-4}}{x}dx=\sqrt{x^{2}-4}-2\arccos\frac2x+C .$$

**验算**：严格验算要把结果求导、化简回被积函数；这里只代 $x=3$ 比两个数字，是为了省算，别当成通用做法。两项分别求导：$\left(\sqrt{x^{2}-4}\right)'=\dfrac{x}{\sqrt{x^{2}-4}}$，$\left(-2\arccos\dfrac2x\right)'=-\dfrac{4}{x\sqrt{x^{2}-4}}$（链式法则和反三角函数的导数都在 [2.3 求导法则](/s/2-3-rules)）。在 $x=3$ 处，结果求导为 $\dfrac{3}{\sqrt5}-\dfrac{4}{3\sqrt5}=\dfrac{5}{3\sqrt5}=\dfrac{\sqrt5}{3}$，而被积函数 $\dfrac{\sqrt{9-4}}{3}=\dfrac{\sqrt5}{3}$，对上了。

:::trap
在 $x>2$ 的范围内，$t$ 就是一个角：$\operatorname{arcsec}\dfrac x2$（"已知正割值反求角"，本站不要求会用）和 $\arccos\dfrac2x$ 写的是同一个角，**答题写 $\arccos\dfrac2x$ 就行**；若题目允许 $x<-2$，答案要分两支（这是 sec 代换最容易漏的地方），但**要保证定义域写得出来**：$\arccos\dfrac2x$ 只要求 $\left\lvert\dfrac2x\right\rvert\le1$，定义域好讨论。

回代的顺序固定：先由 $\tan t=\dfrac{\sqrt{x^{2}-4}}{2}$ 把 $2\tan t$ 换回 $\sqrt{x^{2}-4}$，再由 $\sec t=\dfrac x2$ 把 $t$ 换回 $\arccos\dfrac2x$。**先换函数值，再换角**，顺序反了容易把两个混在一起。
:::
:::
:::

## 三、根式代换：把根式整体令成 $t$

三角代换去的是"平方和/平方差"型根号（$\sqrt{a^{2}-x^{2}}$ 等）。如果式子里是**一次根式**（$\sqrt{x}$、$\sqrt{ax+b}$ 这种），做法更简单：**把整个根式令成 $t$**。

**四步**：

1. 令 $t=\sqrt{ax+b}$（或 $t=\sqrt{x}$）；
2. 两边平方反解 $x=\dfrac{t^{2}-b}{a}$；
3. 由第 2 步求 $dx=\dfrac{2t}{a}\,dt$；
4. 代进积分化成 $t$ 的有理式，积完把 $t$ 换回根式。

**例 1：$\displaystyle\int\frac{dx}{1+\sqrt{x}}$。** 令 $t=\sqrt{x}$，则 $x=t^{2}$、$dx=2t\,dt$：

$$\int\frac{dx}{1+\sqrt{x}}=\int\frac{2t}{1+t}\,dt=2\int\left(1-\frac{1}{1+t}\right)dt=2\left(t-\ln\lvert1+t\rvert\right)+C=2\left(\sqrt{x}-\ln(1+\sqrt{x})\right)+C .$$

（$\frac{t}{1+t}=1-\frac{1}{1+t}$ 是假分式拆项，见 [4.1](/s/4-1-antiderivative)；$t\ge0$ 时 $1+t>0$，绝对值可去掉。）

<!-- ex: 4.2-e1 -->

**例 2：$\displaystyle\int\frac{dx}{1+\sqrt{x+1}}$。** 令 $t=\sqrt{x+1}$，则 $x=t^{2}-1$、$dx=2t\,dt$，同样化成 $2\int\dfrac{t}{1+t}dt=2\left(t-\ln(1+t)\right)+C$，回代 $t=\sqrt{x+1}$。

<!-- ex: 4.2-e2 -->

**什么时候用**：式子里只有一次根式、凑微分又凑不出内层导数时。高次根（$\sqrt[3]{x}$）同理，令 $t=\sqrt[3]{x}$、$x=t^{3}$。真题里考过：2025A-C9、2024B-S3（完整解答见真题页）。

:::trap
① 回代别停在 $t$；② $dx$ 跟着换（$t=\sqrt x$ 时 $dx=2t\,dt$，不是 $dt$）；③ 拆假分式时符号别丢（$\frac{t}{1+t}=1-\frac{1}{1+t}$）。
:::

## 速查

### 常见凑微分对照表

表里"凑成"那一列全是 $d(\cdot)$ 记号：$d(\cdot)$ 就是"对括号里的式子求导、再补一个 $dx$"，所以 $d(x^{2})=2x\,dx$、$x\,dx=\dfrac12d(x^{2})$（见 [0.1 符号怎么读](/s/0-1-symbols)、[2.8 微分](/s/2-8-differential)）。

| 遇到这个 | 凑成 | 典型题 |
| --- | --- | --- |
| $dx$ | $\dfrac1a\,d(ax+b)$ | $\int\cos 3x\,dx$、$\int e^{2x}dx$ |
| $x\,dx$ | $\dfrac12d(x^{2})$ | $\int x e^{x^{2}}dx$ |
| $x^{2}dx$ | $\dfrac13d(x^{3})$ | $\int x^{2}e^{x^{3}}dx$ |
| $\dfrac{dx}{x}$ | $d(\ln\lvert x\rvert)$ | $\int\dfrac{\ln x}{x}dx$ |
| $\dfrac{dx}{x^{2}}$ | $-d\left(\dfrac1x\right)$ | $\int e^{1/x}\dfrac{dx}{x^{2}}$ |
| $\dfrac{dx}{\sqrt{x}}$ | $2\,d(\sqrt{x})$ | $\int\dfrac{e^{\sqrt x}}{\sqrt x}dx$ |
| $e^{x}dx$ | $d(e^{x})$ | $\int\dfrac{e^{x}}{1+e^{x}}dx$ |
| $\cos x\,dx$ | $d(\sin x)$ | $\int\sin^{3}x\cos x\,dx$ |
| $\sin x\,dx$ | $-d(\cos x)$ | $\int\cos^{3}x\sin x\,dx$ |
| $\sec^{2}x\,dx$ | $d(\tan x)$ | $\int e^{\tan x}\sec^{2}x\,dx$ |
| $\dfrac{dx}{1+x^{2}}$ | $d(\arctan x)$ | $\int\dfrac{\arctan x}{1+x^{2}}dx$ |
| $\dfrac{dx}{\sqrt{1-x^{2}}}$ | $d(\arcsin x)$ | $\int\dfrac{\arcsin x}{\sqrt{1-x^{2}}}dx$ |

### 三种三角代换与回代

| 根式 | 代换 | $dx$ | 根号化简成 | 回代三件 |
| --- | --- | --- | --- | --- |
| $\sqrt{a^{2}-x^{2}}$ | $x=a\sin t$ | $a\cos t\,dt$ | $a\cos t$ | $\sin t=\dfrac xa$，$\cos t=\dfrac{\sqrt{a^{2}-x^{2}}}{a}$，$t=\arcsin\dfrac xa$ |
| $\sqrt{a^{2}+x^{2}}$ | $x=a\tan t$ | $a\sec^{2}t\,dt$ | $a\sec t$ | $\tan t=\dfrac xa$，$\sec t=\dfrac{\sqrt{a^{2}+x^{2}}}{a}$，$t=\arctan\dfrac xa$ |
| $\sqrt{x^{2}-a^{2}}$ | $x=a\sec t$（只处理 $x>a$） | $a\sec t\tan t\,dt$ | $a\tan t$ | $\sec t=\dfrac xa$，$\tan t=\dfrac{\sqrt{x^{2}-a^{2}}}{a}$，$t=\arccos\dfrac ax$（$x>a$ 时成立） |

### 两种换元法怎么选

| 被积式里有什么 | 用哪种 | 第一步 |
| --- | --- | --- |
| 某一坨的导数也在式子里（$x e^{x^{2}}$、$\frac{\ln x}{x}$） | 第一类：凑微分 | 取最里面那一坨为 $u$，算 $du$ |
| 只有常数因子差一点（$\cos 3x$） | 第一类：凑微分 | 补系数 $\dfrac1a$ |
| $\sqrt{a^{2}-x^{2}}$ | 第二类：$x=a\sin t$ | 换 $x$、换 $dx$、去根号 |
| $\sqrt{a^{2}+x^{2}}$ 或 $1+x^{2}$ 的幂 | 第二类：$x=a\tan t$ | 同上 |
| $\sqrt{x^{2}-a^{2}}$ | 第二类：$x=a\sec t$ | 同上 |
| 一次根式 $\sqrt{x}$、$\sqrt{ax+b}$ | 第三类：根式代换 | 令 $t=$ 根式整体，反解 $x$、换 $dx$ |

## 作业对应

检测题 **4-2(1)** 的 8 空与 8 道计算全做，**4-2(2)** 的 6 道三角代换全做。

练习顺序：先做 4-2(1) 的填空（练"补系数"），再做计算（练"三行写法"），最后做 4-2(2)（练"换、积、回代"）。回代那一步单独拿一张纸，把每题的 $\sin t$、$\cos t$、$\tan t$、$t$ 都写出来一遍。

上一节：[4.1 不定积分](/s/4-1-antiderivative)。下一节：[4.3 分部积分法](/s/4-3-parts)。
