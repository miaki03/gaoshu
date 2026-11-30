---
title: 0.2 高中基础补丁：三角、对数、配方、几何公式
slug: 0-2-basics
part: p3
chapter: c-pre
order: 2
type: section
stars: 2
minutes: 25
summary: 高数默认你会、但高中过去太久可能忘了的东西：指数对数运算法则、sec/csc/cot 是什么、反三角函数的定义域值域、绝对值与开根号、配方与因式分解、面积体积公式、常用不等式。
concepts: []
---

## 这一页怎么用

高数不讲这些，但从第一章到第五章一直在用。忘了就查，不用从头背。

**判断要不要看**：如果你看到 $\ln(1+x)\sim x$ 知道是怎么来的、看到 $\sqrt{x^{2}}$ 敢直接写成 $|x|$、看到 $\sec x$ 知道它等于 $1/\cos x$，这一页基本可以跳过，只查最后两节的几何公式和不等式。

## 一、指数与对数

### 指数

$$a^{m}a^{n}=a^{m+n},\qquad \frac{a^{m}}{a^{n}}=a^{m-n},\qquad (a^{m})^{n}=a^{mn},\qquad a^{0}=1$$

负指数和分数指数：

$$a^{-n}=\frac{1}{a^{n}},\qquad a^{1/n}=\sqrt[n]{a}$$

例如 $2^{-3}=\dfrac18$，$8^{1/3}=2$。

**自然底数 $e$**：一个特定的常数，$e\approx2.71828$。它特殊在 $(e^{x})'=e^{x}$——导数等于自己，这是第四章、第五章反复用它的原因。

$e^{0}=1$。

### 对数

$\ln x$ 读"$x$ 的自然对数"，意思是"$e$ 的几次方等于 $x$"。所以：

$$\ln 1=0,\qquad \ln e=1,\qquad e^{\ln x}=x\ (x>0),\qquad \ln(e^{x})=x$$

**运算律**（这一组必须会，第三章第四章天天用）：

$$\ln(ab)=\ln a+\ln b,\qquad \ln\frac{a}{b}=\ln a-\ln b,\qquad \ln(a^{b})=b\ln a$$

第三条是"取对数把指数搬下来"，3.2 的 $1^{\infty}$ 型、2.7 的对数求导法全靠它。

$$\ln(a^{b})=b\ln a$$

**常用近似**（由导数推出，见 [3.3](/s/3-3-taylor)）：$x\to0$ 时

$$\ln(1+x)\sim x,\qquad e^{x}-1\sim x$$

:::trap
$\ln(a+b)\ne\ln a+\ln b$。对数和加法**没有**分配律，这是最常见的错。
:::

## 二、三角函数

### 定义

在直角三角形里（角 $t$ 的对边记作"对"、邻边"邻"、斜边"斜"）：

$$\sin t=\frac{\text{对}}{\text{斜}},\qquad \cos t=\frac{\text{邻}}{\text{斜}},\qquad \tan t=\frac{\text{对}}{\text{邻}}=\frac{\sin t}{\cos t}$$

### 三个"没见过"的函数

教材里还有三个，其实就是取倒数：

$$\sec t=\frac{1}{\cos t},\qquad \csc t=\frac{1}{\sin t},\qquad \cot t=\frac{1}{\tan t}=\frac{\cos t}{\sin t}$$

读法：$\sec$ 读"sec"，$\csc$ 读"csc（西克）"，$\cot$ 读"cot"。**它们的导数在 [2.3](/s/2-3-rules) 的求导表里**，这里只要知道它们是什么。

### 特殊角

| $t$ | $0$ | $\dfrac{\pi}{6}$ | $\dfrac{\pi}{4}$ | $\dfrac{\pi}{3}$ | $\dfrac{\pi}{2}$ |
| --- | --- | --- | --- | --- | --- |
| $\sin t$ | $0$ | $\dfrac12$ | $\dfrac{\sqrt2}{2}$ | $\dfrac{\sqrt3}{2}$ | $1$ |
| $\cos t$ | $1$ | $\dfrac{\sqrt3}{2}$ | $\dfrac{\sqrt2}{2}$ | $\dfrac12$ | $0$ |
| $\tan t$ | $0$ | $\dfrac{\sqrt3}{3}$ | $1$ | $\sqrt3$ | 不存在 |

### 恒等式

$$\sin^{2}t+\cos^{2}t=1,\qquad 1+\tan^{2}t=\sec^{2}t$$

**倍角**：

$$\sin 2t=2\sin t\cos t,\qquad \cos 2t=\cos^{2}t-\sin^{2}t=1-2\sin^{2}t=2\cos^{2}t-1$$

**降次**（把平方降成一次，4.2 的三角换元一定要用）：

$$\sin^{2}t=\frac{1-\cos 2t}{2},\qquad \cos^{2}t=\frac{1+\cos 2t}{2}$$

**万能的两条界**：对任意实数 $t$，

$$|\sin t|\le1,\qquad |\cos t|\le1$$

夹逼、放缩、证明题里最常用的就是这两条。

## 三、反三角函数

反三角函数是"已知三角函数值，反求角"。因为三角函数的图像是来回摆的，所以必须**先限定取值范围**才能有唯一的反函数。

| 记号 | 定义域 | 值域 | 意思 |
| --- | --- | --- | --- |
| $\arcsin x$ | $[-1,1]$ | $\left[-\dfrac{\pi}{2},\dfrac{\pi}{2}\right]$ | 正弦值等于 $x$ 的那个角，角在 $-90°$ 到 $90°$ 之间 |
| $\arccos x$ | $[-1,1]$ | $[0,\pi]$ | 余弦值等于 $x$ 的那个角，角在 $0°$ 到 $180°$ 之间 |
| $\arctan x$ | $\mathbb{R}$ | $\left(-\dfrac{\pi}{2},\dfrac{\pi}{2}\right)$ | 正切值等于 $x$ 的那个角，角在 $-90°$ 到 $90°$ 之间 |

读法：$\arcsin$ 读"arc sin"，$\arctan$ 读"arc tan"。

**要记住的具体值**：

$$\arcsin 1=\frac{\pi}{2},\quad \arcsin 0=0,\quad \arccos 1=0,\quad \arccos 0=\frac{\pi}{2},\quad \arctan 1=\frac{\pi}{4},\quad \arctan 0=0$$

**奇偶性**：$\arcsin(-x)=-\arcsin x$，$\arctan(-x)=-\arctan x$（都是奇函数）；$\arccos(-x)=\pi-\arccos x$。

**导数**（[2.3](/s/2-3-rules) 的求导表里也有，3.1 的证明题要用）：

$$(\arcsin x)'=\frac{1}{\sqrt{1-x^{2}}},\qquad (\arccos x)'=-\frac{1}{\sqrt{1-x^{2}}},\qquad (\arctan x)'=\frac{1}{1+x^{2}}$$

:::trap
$\arctan x+\arctan\dfrac1x$ 在 $x>0$ 时等于 $\dfrac{\pi}{2}$，但 $x<0$ 时等于 $-\dfrac{\pi}{2}$。**不能只记 $\frac{\pi}{2}$**——[3.1](/s/3-1-mvt) 的恒等式题就考这个分段。
:::

## 四、绝对值与根号

$$|x|=\begin{cases}x, & x\ge0\\ -x, & x<0\end{cases}$$

几何意思：$x$ 到 $0$ 的距离，所以永远 $\ge0$。$|x-3|$ 是 "$x$ 到 $3$ 的距离"。

**常用性质**：

$$|ab|=|a||b|,\qquad \left|\frac{a}{b}\right|=\frac{|a|}{|b|},\qquad |a+b|\le|a|+|b|$$

**最重要的一条**：

$$\sqrt{x^{2}}=|x|,\qquad \text{不是 } x$$

因为根号的结果约定是非负的。例如 $\sqrt{(-3)^{2}}=\sqrt9=3=|-\!3|$。

:::key
开根号时，**先算出根号里面的式子是正是负**，再决定去不去绝对值。三角换元里"写 $t$ 的范围"就是干这件事——范围保证了 $\cos t\ge0$，所以 $\sqrt{a^{2}\cos^{2}t}=a\cos t$ 可以直接去掉绝对值。
:::

## 五、代数变形四招

高数里"算不出来"多半是变形没想到，不是定理不会。

### 5.1 配方

$$x^{2}+bx+c=\left(x+\frac b2\right)^{2}+c-\frac{b^{2}}{4}$$

标准例子：$\dfrac{1}{x^{2}+2x+2}=\dfrac{1}{(x+1)^{2}+1}$，这样才能凑成 $\arctan$ 的形式。

### 5.2 因式分解

- 提公因式：$x^{3}-x=x(x^{2}-1)$
- 平方差：$a^{2}-b^{2}=(a-b)(a+b)$
- 立方差：$a^{3}-b^{3}=(a-b)(a^{2}+ab+b^{2})$，特别地 $x^{3}-1=(x-1)(x^{2}+x+1)$
- 十字相乘：$x^{2}-5x+6=(x-2)(x-3)$

### 5.3 分子分母同次就先做除法

$$\frac{x^{2}}{1+x^{2}}=\frac{(1+x^{2})-1}{1+x^{2}}=1-\frac{1}{1+x^{2}}$$

看到分子分母**次数一样**，第一反应就是拆成"常数 + 真分式"（[4.3](/s/4-3-parts) 的 4.3-05 就用这招起手）。

### 5.4 拆项与有理化

$$\frac{1}{x(x+1)}=\frac1x-\frac{1}{x+1}$$

$$\frac{1}{\sqrt a-\sqrt b}=\frac{\sqrt a+\sqrt b}{a-b}\quad(\text{分子分母同乘 }\sqrt a+\sqrt b)$$

## 六、几何公式（第五章应用题直接用）

| 图形 | 面积 / 体积 |
| --- | --- |
| 圆 | 面积 $\pi r^{2}$，周长 $2\pi r$ |
| 半圆 | 面积 $\dfrac12\pi r^{2}$，弧长 $\pi r$ |
| 正三角形（边长 $a$） | 面积 $\dfrac{\sqrt3}{4}a^{2}$，高 $\dfrac{\sqrt3}{2}a$ |
| 球 | 体积 $\dfrac43\pi r^{3}$ |
| 圆锥 | 体积 $\dfrac13\pi r^{2}h$（$r$ 底半径，$h$ 高） |
| 圆柱 | 体积 $\pi r^{2}h$，侧面积 $2\pi rh$ |

**旋转体**：平面图形绕一条轴转一圈扫出的立体。绕 $x$ 轴转时，垂直于 $x$ 轴的截面是一个**圆盘**，半径就是曲线到轴的距离（[5.4](/s/5-4-applications)）。

## 七、常用不等式

$$|\sin x|\le1,\qquad |\cos x|\le1$$

$$e^{x}\ge1+x\quad(\text{等号只在 }x=0\text{ 成立}),\qquad \ln(1+x)\le x\quad(x>-1)$$

**平方永远非负**：$(x-y)^{2}\ge0$ 拆开就得到 $2xy\le x^{2}+y^{2}$（题目里常用来放缩）。

**三角不等式**：$|a+b|\le|a|+|b|$（见第四节）。

## 八、阶乘与多项式

**阶乘**：$n!=1\cdot2\cdot3\cdots n$，约定 $0!=1$。$1!=1$，$2!=2$，$3!=6$，$4!=24$，$5!=120$。

**多项式**：最高次是 $n$ 次的多项式，叫 $n$ 次多项式。两条常用结论：

- $n$ 次多项式求导一次，得到的是 $n-1$ 次多项式。所以三次多项式求导是二次的。
- **$n$ 次方程最多有 $n$ 个实根**。二次方程最多两个，三次最多三个。

二次方程 $ax^{2}+bx+c=0$ 的求根公式：

$$x=\frac{-b\pm\sqrt{b^{2}-4ac}}{2a}$$

判别式 $b^{2}-4ac>0$ 两个不等实根，$=0$ 一个重根，$<0$ 没有实根。

## 速查

| 要用的 | 结论 |
| --- | --- |
| 对数运算 | $\ln(ab)=\ln a+\ln b$，$\ln(a^{b})=b\ln a$，$\ln1=0$ |
| 指数 | $e^{0}=1$，$e^{\ln x}=x$，$(e^{x})'=e^{x}$ |
| 三角倒三角 | $\sec t=1/\cos t$，$\csc t=1/\sin t$，$\cot t=1/\tan t$ |
| 三角恒等式 | $\sin^{2}+\cos^{2}=1$，$\sin2t=2\sin t\cos t$，$\cos2t=1-2\sin^{2}t$ |
| 降次 | $\sin^{2}t=\frac{1-\cos2t}{2}$，$\cos^{2}t=\frac{1+\cos2t}{2}$ |
| 三角界 | $|\sin t|\le1$，$|\cos t|\le1$ |
| 反三角 | $\arctan1=\frac\pi4$，$(\arctan x)'=\frac{1}{1+x^{2}}$ |
| 绝对值 | $\sqrt{x^{2}}=|x|$，$|a+b|\le|a|+|b|$ |
| 配方 | $x^{2}+bx+c=(x+\frac b2)^{2}+c-\frac{b^{2}}{4}$ |
| 同次拆项 | $\frac{x^{2}}{1+x^{2}}=1-\frac{1}{1+x^{2}}$ |
| 几何 | 圆 $\pi r^{2}$，球 $\frac43\pi r^{3}$，圆锥 $\frac13\pi r^{2}h$ |

回到 [0.1 符号怎么读](/s/0-1-symbols)，或者直接去 [期末总览](/s/roadmap) 开始学第三章。
