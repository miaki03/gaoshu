---
title: 2.6 参数方程求导
slug: 2-6-parametric
part: p2
chapter: c2
order: 6
type: section
stars: 3
minutes: 18
summary: 一个公式加一个"二阶再除一次"。四年里三次出现在解答题里，坑只有一个：二阶导数的分母。
exam: [2022, 2024, 2025]
concepts: [c-parametric, c-second-derivative]
---

## 先看懂：x、y 都由 t 决定时，怎么求 y 对 x 的导数

**读之前**：这一节默认你会四件具体的事：① 查基本求导公式——$(t^{2})'=2t$、$(t^{3})'=3t^{2}$、$(\sin t)'=\cos t$、$(\cos t)'=-\sin t$、$(\cot t)'=-\csc^{2}t$，其中 $\cot t=\dfrac{\cos t}{\sin t}$、$\csc t=\dfrac{1}{\sin t}$（[2.3 求导表](/s/2-3-rules)、[0.2](/s/0-2-basics) 第二节）；② 知道 $f'(x)$ 是导数、$f''(x)$ 是二阶导数（[2.1](/s/2-1-derivative-def)、[2.4](/s/2-4-higher)）；③ 会用链式法则——复合函数求导要乘内层函数的导数（[2.3](/s/2-3-rules)）；④ 会做高中的代数：由 $x=t^{2}$ 解出 $t=\sqrt{x}$，以及 $(\sqrt{x})^{3}=x^{3/2}$（[0.2](/s/0-2-basics) 第一、五、九节）。符号不认识先查 [0.1 符号怎么读](/s/0-1-symbols)；高中知识忘了查 [0.2 高中基础补丁](/s/0-2-basics)。

### 一句话：这节学完你能做什么

给一个用 $t$ 写出来的参数方程（比如 $x=t^{2}$、$y=t^{3}$），你要能先算出 $\dfrac{dy}{dx}$，并且不消掉 $t$ 也能算出 $\dfrac{d^{2}y}{dx^{2}}$，两个都要能代进具体数字。考试里这是 8 分解答题的固定位置：一阶 4 分，二阶 4 分。

### 本节的新符号

| 记号 / 术语 | 怎么读 | 什么意思 |
| --- | --- | --- |
| 参数方程 | — | 两个式子 $x=x(t)$、$y=y(t)$ 一起用，$t$ 每取一值就定出曲线上的一个点 |
| $\begin{cases}\cdots\end{cases}$ | 大括号联立 | 表示里面几个式子**同时**成立，不是分成两个答案 |
| $t$ | 读"t" | 叫**参数**：一个独立的数，先取定它，$x$、$y$ 才跟着定；它不是横坐标 |
| $x(t)$、$y(t)$ | 读"$x$ 关于 $t$ 的函数" | 把横坐标、纵坐标分别写成 $t$ 的式子；$t=2$ 时 $x(2)=4$、$y(2)=8$ |
| $x'(t)$、$y'(t)$ | 读"$x$ 撇 $t$" | 对 $t$ 求一次导；撇挨着谁就是对谁求导 |
| $x''(t)$ | 读"$x$ 两撇 $t$" | $x$ 对 $t$ 求两次导。$x=t^{2}$ 时 $x'=2t$、$x''=2$ |
| $\left(\cdot\right)'_{t}$ | 读"对 $t$ 求导的那个撇" | 下标 $t$ 表示这个撇是对 $t$ 求的，不是对 $x$ 求；$(\cdot)'_{t}$ 与 $\dfrac{d}{dt}(\cdot)$ 是同一个意思 |

$\dfrac{dy}{dx}$ 读"$y$ 对 $x$ 的导数"，就是导数 $y'$，不是 $dy$ 除以 $dx$（[0.1](/s/0-1-symbols) 第三节）；$\dfrac{d^{2}y}{dx^{2}}$ 读"$y$ 对 $x$ 的二阶导数"，是把一阶导数再对 $x$ 求一次导（[2.4](/s/2-4-higher)）。

### 一、参数方程：点在哪儿由参数决定

**人话**。平时写曲线是 $y=f(x)$：先给横坐标，纵坐标就跟着算出来了。参数方程换一种给法：先给一个数 $t$，它同时决定横坐标和纵坐标。$t$ 取 $2$ 得点 $(4,8)$，取 $3$ 得点 $(9,27)$。$t$ 取得越密，描出的点越多，连起来就是一条曲线。

**严格说法**。设 $x=x(t)$、$y=y(t)$，$t$ 取遍一段范围时，点 $(x(t),y(t))$ 描出的曲线叫参数方程 $\begin{cases}x=x(t)\\ y=y(t)\end{cases}$ 给出的曲线，$t$ 叫**参数**。在 $x'(t)\ne0$ 的范围内 $x$ 与 $t$ 能互相反解，$x$ 定下来 $y$ 就唯一，于是这段曲线是 $y$ 关于 $x$ 的函数。

**为什么需要它**。有些曲线写不成 $y=f(x)$：圆 $x^{2}+y^{2}=1$ 里一个 $x$ 对应两个 $y$，不是函数；椭圆也解不出单个 $y=f(x)$。改成参数方程，圆是 $x=\cos t$、$y=\sin t$，椭圆是 $x=a\cos t$、$y=b\sin t$，都是普通的可求导函数。它的价值就在这儿：**让本来写不成 $y=f(x)$ 的曲线也能求 $y$ 对 $x$ 的导数**，办法是下面两个公式，全程不消 $t$。

### 二、一阶导数：两个变化率相除

**人话**。曲线上的点动起来时，横坐标和纵坐标都跟着同一个参数动。要问"横坐标往前走一点时，纵坐标走得多快"，就该看两件事：参数变一点时横坐标变多少、参数变一点时纵坐标变多少。两个相除，参数的变化在分子分母里抵掉，剩下的就是纵坐标对横坐标的变化率。

**严格说法**。$$\frac{dy}{dx}=\frac{y'(t)}{x'(t)}\qquad(x'(t)\ne0).$$

来历两行：先由链式法则，把 $y$ 看成 $x$ 的函数、$x$ 看成 $t$ 的函数，有

$$\frac{dy}{dt}=\frac{dy}{dx}\cdot\frac{dx}{dt};$$

再两边同时除以 $\dfrac{dx}{dt}\ne0$，得到 $\dfrac{dy}{dx}=\dfrac{dy/dt}{dx/dt}$。

**为什么需要它**。不消掉 $t$ 就能求导。消参常做不到：圆、椭圆的 $y$ 关于 $x$ 的式子里带根号，求导还要分段；而参数方程只要求两个关于 $t$ 的导数再相除，一步就得。

### 三、二阶导数：再对 x 求一次导，又要再除一次

**人话**。一阶导算出来还带着参数，不是最终答案。二阶导是把一阶导再对横坐标求一次导。手上只有参数，这一步分两个动作：先对参数求一次导，得到"参数变一点，斜率变多少"；再除以横坐标对参数的导数，把它换算成"横坐标变一点，斜率变多少"。分母是横坐标的一阶导，原样抄一遍。

**严格说法**。$$\frac{d^{2}y}{dx^{2}}=\frac{\dfrac{d}{dt}\left(\dfrac{dy}{dx}\right)}{x'(t)}.$$

来历两行：$\dfrac{d}{dx}\left(\dfrac{dy}{dx}\right)=\dfrac{d}{dt}\left(\dfrac{dy}{dx}\right)\cdot\dfrac{dt}{dx}$，而由反函数求导，$\dfrac{dt}{dx}=\dfrac{1}{dx/dt}=\dfrac{1}{x'(t)}$（[2.3](/s/2-3-rules) 反函数的导数）。分母出现 $x'(t)$ 是这两步推出来的，不是背的。

**为什么需要它**。二阶导数看的是"一阶导数自己在增还是在减"，后面判断函数在哪里有峰、哪里是谷（[3.4](/s/3-4-extrema)）、曲线朝哪一边弯（[3.5](/s/3-5-concavity)），都要用它；参数方程下没有 $y$ 关于 $x$ 的显式式子，这个公式是唯一能算出它的路。也是 8 分题里最容易丢的那 4 分：分母写成 $x''(t)$ 或 $(x'(t))^{2}$，这步就错了。

### 一个算到底的例子

$x=t^{2}$、$y=t^{3}$，求 $t=2$ 处的 $\dfrac{dy}{dx}$ 与 $\dfrac{d^{2}y}{dx^{2}}$。

第一步，定出 $t=2$ 对应的点：$x=2^{2}=4$，$y=2^{3}=8$，点是 $(4,8)$。

第二步，算两个导数：$x'(t)=2t$，在 $t=2$ 处 $x'(2)=4$；$y'(t)=3t^{2}$，在 $t=2$ 处 $y'(2)=3\cdot4=12$。

第三步，一阶导：$\dfrac{dy}{dx}=\dfrac{y'(2)}{x'(2)}=\dfrac{12}{4}=3$。即这个点上横坐标加 $1$，纵坐标大约加 $3$。

第四步，二阶导。不能只用 $t=2$ 这一点的数，要先把一阶导写成含 $t$ 的式子：在一般点 $t$ 处，$\dfrac{dy}{dx}=\dfrac{3t^{2}}{2t}=\dfrac{3t}{2}$（$t\ne0$）。再对 $t$ 求导：$\dfrac{d}{dt}\left(\dfrac{3t}{2}\right)=\dfrac{3}{2}$。最后除以 $x'(2)=4$：

$$\frac{d^{2}y}{dx^{2}}=\frac{\frac{3}{2}}{4}=\frac{3}{8}=0.375.$$

第五步，退回去用 $y=f(x)$ 验算。由 $x=t^{2}$ 解出 $t=\sqrt{x}$（只在 $t>0$ 时成立，$t=2$ 满足）；代回 $y=t^{3}=(\sqrt{x})^{3}=x^{3/2}$。用幂函数求导公式 $(x^{n})'=nx^{n-1}$（[2.3](/s/2-3-rules) 求导表）：$y'=\dfrac{3}{2}x^{1/2}$，在 $x=4$ 处是 $\dfrac{3}{2}\cdot2=3$，与第三步一致；$y''=\dfrac{3}{2}\cdot\dfrac{1}{2}x^{-1/2}=\dfrac{3}{4\sqrt{x}}$，在 $x=4$ 处是 $\dfrac{3}{4\cdot2}=\dfrac{3}{8}$，与第四步一致。

### 容易误解的三处

1. 很多人以为参数方程里的 $t$ 是横坐标，其实是 $t$ 单独当参数，横坐标是 $x(t)$、纵坐标是 $y(t)$，点要写成 $(x(t),y(t))$。
2. 很多人以为二阶导的分母是 $x''(t)$，其实是 $x'(t)$ 原样抄一遍——$x''(t)$ 是横坐标对参数求两次导，跟分母不是一回事。
3. 很多人以为二阶导就是把 $\dfrac{dy}{dx}$ 对 $t$ 求一次导就完了，其实那只是分子，还要再除以 $x'(t)$；漏掉这一步，答案就多乘了一个 $x'(t)$。

## 锚点结果

（$t$ 是**参数**，不是横坐标：$t$ 每取一个值，就定出曲线上的一个点 $(x(t),y(t))$，定义见上面「先看懂」第一节。这里 $\dfrac{dy}{dx}$ 就是导数 $y'$（[2.1](/s/2-1-derivative-def)），$\dfrac{d^{2}y}{dx^{2}}$ 是二阶导数（[2.4](/s/2-4-higher)）；本节算的 $x'(t)$、$y'(t)$ 都是对 $t$ 求导。）

$$\begin{cases}x=t^{2}\\ y=t^{3}\end{cases}
\qquad\Longrightarrow\qquad
\frac{dy}{dx}=\frac{3t}{2},\quad
\frac{d^{2}y}{dx^{2}}=\frac{3}{4t}$$

一阶是一步；二阶的关键在分母：它除的是 $x'(t)=2t$，**不是** $x''(t)=2$。

这一步四年里被踩了无数次，也是本节全部的技术含量。

## 机制

### 一阶导数

$$\frac{dy}{dx}=\frac{\dfrac{dy}{dt}}{\dfrac{dx}{dt}}=\frac{y'(t)}{x'(t)}$$

**为什么**：由链式法则（复合函数求导要乘内层函数的导数，见 [2.3](/s/2-3-rules)）：把 $y$ 看成 $x$ 的函数、$x$ 看成 $t$ 的函数，得 $\dfrac{dy}{dt}=\dfrac{dy}{dx}\cdot\dfrac{dx}{dt}$，两边除以 $\dfrac{dx}{dt}$ 即可（要求 $x'(t)\neq0$）。

### 二阶导数

$$\frac{d^{2}y}{dx^{2}}=\frac{\dfrac{d}{dt}\left(\dfrac{dy}{dx}\right)}{x'(t)}$$

**为什么**：二阶导数是"对 $x$ 再求一次导"，即 $\dfrac{d}{dx}\left(\dfrac{dy}{dx}\right)$。但手上的表达式是 $t$ 的函数，对 $x$ 求导要先对 $t$ 求导再乘 $\dfrac{dt}{dx}$：

$$\frac{d}{dx}\left(\frac{dy}{dx}\right)=\frac{d}{dt}\left(\frac{dy}{dx}\right)\cdot\frac{dt}{dx}=\frac{\dfrac{d}{dt}\left(\dfrac{dy}{dx}\right)}{\dfrac{dx}{dt}} .$$

其中 $\dfrac{dt}{dx}=\dfrac{1}{dx/dt}$ 由反函数求导得到（[2.3](/s/2-3-rules) 反函数的导数）。分母出现的是 $\dfrac{dx}{dt}=x'(t)$，这是推导的直接结果。

:::trap
三个典型错，全都出在分母上：<br>① 除 $x''(t)$（本应是 $x'(t)$；$x''(t)$ 是 $x$ 对 $t$ 求两次导）；<br>② 除 $(x'(t))^2$（那是 $\dfrac{d^2y/dt^2}{(dx/dt)^2}$ 的形式，其中 $d^2y/dt^2$ 是 $y$ 对 $t$ 求两次导，不对）；<br>③ 忘了除，直接把 $\dfrac{d}{dt}\left(\dfrac{dy}{dx}\right)$ 当答案。<br>**记法：分子对 $t$ 求导一次，分母抄一遍 $x'(t)$。**
:::

### 完整算一遍

$x=t^{2}$，$y=t^{3}$：

$$\frac{dx}{dt}=2t,\qquad\frac{dy}{dt}=3t^{2},$$

$$\frac{dy}{dx}=\frac{3t^{2}}{2t}=\frac{3t}{2}\quad(t\neq0).$$

再对 $t$ 求导：$\dfrac{d}{dt}\left(\dfrac{3t}{2}\right)=\dfrac32$。除以 $x'(t)=2t$：

$$\frac{d^{2}y}{dx^{2}}=\frac{\frac32}{2t}=\frac{3}{4t} .$$

**验算**（这会让你相信它）：由 $x=t^2$ 解出 $t=\sqrt x$（只在 $t>0$ 时成立），代回 $y=t^3$ 得 $y=(\sqrt x)^3=x^{3/2}$。用[2.3 求导表](/s/2-3-rules)里的幂函数公式 $(x^{n})'=nx^{n-1}$ 求导：

$$y'=\frac32x^{1/2},\qquad y''=\frac32\cdot\frac12x^{-1/2}=\frac{3}{4\sqrt x} .$$

把 $x=t^2$ 代入：$\dfrac{3}{4t}$ ✓ 与上面一致。

<!-- ex: 2.6-e1 -->

## 速查

### 公式

| 阶数 | 公式 |
| --- | --- |
| 一阶 | $\dfrac{dy}{dx}=\dfrac{y'(t)}{x'(t)}$ |
| 二阶 | $\dfrac{d^{2}y}{dx^{2}}=\dfrac{\left(\dfrac{dy}{dx}\right)'_t}{x'(t)}$ |

（$(\cdot)'_t$ 的下标 $t$ 表示这个撇是对 $t$ 求的，和 $\dfrac{d}{dt}(\cdot)$ 是同一个意思；见上面符号表。）

### 三类常见参数方程

| 形式 | $x'$ | $y'$ | $\dfrac{dy}{dx}$ |
| --- | --- | --- | --- |
| $x=t^{2},y=t^{3}$ | $2t$ | $3t^{2}$ | $\dfrac{3t}{2}$ |
| $x=a\cos t,y=a\sin t$（圆） | $-a\sin t$ | $a\cos t$ | $-\cot t$ |
| $x=a\cos t,y=b\sin t$（椭圆） | $-a\sin t$ | $b\cos t$ | $-\dfrac{b}{a}\cot t$ |
| $x=t-\sin t,y=1-\cos t$（摆线） | $1-\cos t$ | $\sin t$ | $\dfrac{\sin t}{1-\cos t}$ |

（$\cot t=\dfrac{\cos t}{\sin t}$、$\csc t=\dfrac{1}{\sin t}$，定义见 [0.2 高中基础补丁](/s/0-2-basics)、求导公式见 [2.3 求导表](/s/2-3-rules)。）

（圆：由 $\cos^{2}t+\sin^{2}t=1$ 消去 $t$ 得 $x^{2}+y^{2}=a^{2}$；椭圆同理，$\dfrac{x^{2}}{a^{2}}+\dfrac{y^{2}}{b^{2}}=1$；摆线是轮子边缘一点滚动时画出的轨迹。）

### 二阶的分母到底是什么

| 你算出的 $x'(t)$ | 二阶分母 |
| --- | --- |
| $2t$ | $2t$ |
| $-a\sin t$ | $-a\sin t$ |
| $1-\cos t$ | $1-\cos t$ |

一句话：**分母就是 $x'(t)$ 本身，原样抄一遍。**

## 题

:::problem id=2.6-01 level=易 source="本站自编"
设 $\begin{cases}x=t^{2}\\ y=t^{3}\end{cases}$，求 $\dfrac{dy}{dx}$ 在 $t=2$ 处的值。

:::ans
先分别对 $t$ 求导（两条都是[2.3 求导表](/s/2-3-rules)里的公式：$(t^{2})'=2t$，$(t^{3})'=3t^{2}$）：

$$\frac{dx}{dt}=2t,\qquad\frac{dy}{dt}=3t^{2}.$$

套一阶公式：

$$\frac{dy}{dx}=\frac{y'(t)}{x'(t)}=\frac{3t^{2}}{2t}=\frac{3t}{2}\quad(t\neq0).$$

代入 $t=2$：$\dfrac{dy}{dx}=\dfrac{3\cdot2}{2}=3$。

**换一种算法复核**（把参数 $t$ 消掉）：由 $x=t^{2}$ 解出 $t=\sqrt x$（这里 $t>0$），代回 $y=t^{3}$ 得 $y=(\sqrt x)^{3}=x^{3/2}$。再对 $x$ 求导，用幂函数公式 $y'=\dfrac32x^{1/2}$（见[2.3 求导表](/s/2-3-rules)）。$t=2$ 时 $x=t^{2}=4$，代入得 $y'=\dfrac32\cdot4^{1/2}=\dfrac32\cdot2=3$，与上面一致。
:::
:::

:::problem id=2.6-02 level=难 source="本站自编"
同上参数方程，求 $\dfrac{d^{2}y}{dx^{2}}$ 在 $t=2$ 处的值。

:::ans
上一题已经算出 $\dfrac{dy}{dx}=\dfrac{3t}{2}$。二阶导数是"对 $x$ 再求一次导"，所以要把 $\dfrac{dy}{dx}$ 先对 $t$ 求导、**再除以** $x'(t)=2t$（分母是 $x'(t)$，不是 $x''(t)=2$）：

$$\frac{d}{dt}\left(\frac{3t}{2}\right)=\frac32,\qquad \frac{d^{2}y}{dx^{2}}=\frac{\frac32}{x'(t)}=\frac{\frac32}{2t}=\frac{3}{4t}.$$

代入 $t=2$：$\dfrac{3}{4\cdot2}=\dfrac{3}{8}=0.375$。

**换一种算法复核**（把参数 $t$ 消掉，直接对 $x$ 求两次导）：上一题已得 $y=x^{3/2}$，所以 $y'=\dfrac32x^{1/2}$，再求一次导 $y''=\dfrac32\cdot\dfrac12x^{-1/2}=\dfrac{3}{4\sqrt x}$。$t=2$ 时 $x=4$，代入得 $y''=\dfrac{3}{4\sqrt4}=\dfrac{3}{8}=0.375$，与上面一致。
:::
:::

:::problem id=2.6-03 level=中 source="2024–2025 期中 · 解答题 4 同类"
设 $\begin{cases}x=a\cos t\\ y=b\sin t\end{cases}$（$a,b>0$），求 $\dfrac{dy}{dx}$ 与 $\dfrac{d^{2}y}{dx^{2}}$。

:::ans
先分别对 $t$ 求导。两条都是[2.3 求导表](/s/2-3-rules)里的公式：$(a\cos t)'=-a\sin t$，$(b\sin t)'=b\cos t$。

$$\frac{dx}{dt}=-a\sin t,\qquad\frac{dy}{dt}=b\cos t,$$

套一阶公式，并把 $\cot t=\dfrac{\cos t}{\sin t}$ 写开：

$$\frac{dy}{dx}=\frac{b\cos t}{-a\sin t}=-\frac{b}{a}\cdot\frac{\cos t}{\sin t}=-\frac{b}{a}\cot t .$$

再对 $t$ 求导。这里用 $(\cot t)'=-\dfrac{1}{\sin^{2}t}=-\csc^{2}t$（$\csc t$ 就是 $\dfrac{1}{\sin t}$，见[2.3 求导表](/s/2-3-rules)），所以

$$\frac{d}{dt}\left(-\frac ba\cot t\right)=-\frac ba\cdot\left(-\csc^{2}t\right)=\frac{b}{a}\csc^{2}t .$$

二阶 = 上面这个结果除以 $x'(t)=-a\sin t$：

$$\frac{d^{2}y}{dx^{2}}=\frac{\frac{b}{a}\csc^{2}t}{-a\sin t}.$$

把 $\csc^{2}t=\dfrac{1}{\sin^{2}t}$ 代进去，再并到同一个分式里：

$$\frac{d^{2}y}{dx^{2}}=\frac{\frac{b}{a}\cdot\frac{1}{\sin^{2}t}}{-a\sin t}=-\frac{b}{a^{2}}\cdot\frac{1}{\sin^{2}t\cdot\sin t}=-\frac{b}{a^{2}}\cdot\frac{1}{\sin^{3}t} .$$

:::trap
$\cot t$ 的导数是 $-\csc^2 t$，外面还有一个 $-\dfrac ba$，两个负号相乘变成正。这类双重符号是此题的主要失分点：**先写清每层的符号，最后再合并**。
:::
:::
:::

:::key
参数方程求导是解答题第 4 题（8 分）：一阶 4 分、二阶 4 分。**哪怕二阶算错，一阶写对也有 4 分** —— 所以永远先把一阶写完整。
:::
