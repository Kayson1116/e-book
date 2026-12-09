---
title: 组合恒等式与Stirling近似
book: "[[数学基础]]"
part: "[[07 排列与组合]]"
tags:
  - 离散数学
  - 同等学力
  - 排列与组合
status: 摘录
source: "Mitchel T. Keller and William T. Trotter, Applied Combinatorics, 2017, Sections 2.4, 2.6, and 11.3"
source_url: https://www.appliedcombinatorics.org/book/s_strings_comb-proof.html
license: CC BY-SA 4.0
---

# 组合恒等式与Stirling近似

[[07 排列与组合|排列与组合]] · [[加法乘法与排列组合]] · [[来源]]

> [!info] 来源
> 译自 Keller and Trotter, *Applied Combinatorics* (2017), Sections 2.4, 2.6, and 11.3。加法原理、乘法原理、排列、组合和多重集，Levin 已写在 [[加法乘法与排列组合]]。
> 原文：<https://www.appliedcombinatorics.org/book/s_strings_comb-proof.html>，二项式定理在 <https://www.appliedcombinatorics.org/book/s_strings_binom-thm.html>，Stirling 近似在 <https://www.appliedcombinatorics.org/book/s_ramsey_estimatesize.html>。
> 许可：[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。有改动：译成中文。
> 原书没有排列的生成算法，也没有组合的生成算法。

## 组合意义

> [!example] 例 2.13
> 用图 2.14 说明
>
> $$1+2+3+\cdots+n=\frac{n(n+1)}{2}.$$
>
> 解答。$(n+1)\times(n+1)$ 的点阵共有 $(n+1)^2$ 个点，主对角线上有 $n+1$ 个。对角线上下两部分同样大，每一部分有 $S(n)=1+2+\cdots+n$ 个点。所以
>
> $$S(n)=\frac{(n+1)^2-(n+1)}{2}.$$
>
> 右边化简后就是所给的公式。

> [!example] 例 2.15
> $$1+3+5+\cdots+(2n-1)=n^2.$$
>
> 解答。左边是前 $n$ 个奇数之和。图 2.16 表明它等于 $n^2$。

> [!example] 例 2.17
> $$\binom{n}{0}+\binom{n}{1}+\cdots+\binom{n}{n}=2^n.$$
>
> 解答。两边都数长度为 $n$ 的位串。左边先按其中 $0$ 的个数分组。

> [!example] 例 2.18
> 设 $0\le k<n$。则
>
> $$\binom{n}{k+1}=\binom{k}{k}+\binom{k+1}{k}+\cdots+\binom{n-1}{k}.$$
>
> 解答。两边都数长度为 $n$、恰有 $k+1$ 个 $1$ 的位串。右边按最后一个 $1$ 的位置分组。若最后一个 $1$ 在第 $k+5$ 位，则其余 $k$ 个 $1$ 在前面 $k+4$ 个位置里，有 $\binom{k+4}{k}$ 个这样的串。$k=1$ 时，这就是前若干个正整数之和的公式。

> [!example] 例 2.19
> $$3^n=\binom{n}{0}2^0+\binom{n}{1}2^1+\cdots+\binom{n}{n}2^n.$$
>
> 解答。两边都数长度为 $n$ 的 $\{0,1,2\}$-串。右边先按那些不是 $2$ 的位置分组。若有 6 个位置不是 $2$，先用 $\binom{n}{6}$ 选出它们，再各填 $0$ 或 $1$，有 $2^6$ 种填法。

> [!example] 例 2.20
> $$\binom{2n}{n}=\binom{n}{0}^2+\binom{n}{1}^2+\cdots+\binom{n}{n}^2.$$
>
> 解答。两边都数长度为 $2n$、一半的位是 $0$ 的位串。右边按前 $n$ 位里 $1$ 的个数分组，并用 $\binom{n}{k}=\binom{n}{n-k}$。

> [!abstract] 定理 2.30 二项式定理
> 设 $x$、$y$ 是实数，并且 $x$、$y$、$x+y$ 都不为零。则对每个非负整数 $n$，
>
> $$(x+y)^n=\sum_{i=0}^{n}\binom{n}{i}x^{n-i}y^{i}.$$
>
> 证明把 $(x+y)^n$ 看成 $n$ 个因子的乘积。展开式的每一项都是从每个因子里取 $x$ 或取 $y$。若 $x$ 取了 $n-i$ 次、$y$ 取了 $i$ 次，得到 $x^{n-i}y^{i}$，这样的项有 $\binom{n}{i}$ 个。

> [!example] 例 2.31
> $(2x-3y)^{13}$ 中 $x^5 y^8$ 的系数是 $\binom{13}{5}2^{5}(-3)^8$。

## Stirling 近似

> [!abstract] Stirling 近似
> 原书第 11.3 节写出
>
> $$n!\approx \sqrt{2\pi n}\left(\frac{n}{e}\right)^n\left(1+\frac{1}{12n}+\frac{1}{288n^2}-\frac{139}{51840n^3}+O\left(\frac{1}{n^4}\right)\right).$$
>
> 通常只用第一项：
>
> $$n!\approx \sqrt{2\pi n}\left(\frac{n}{e}\right)^n.$$
>
> 原书说证明可以在几乎任何一本高等微积分书里找到，这一节没有给出证明。

原书用它和 Ramsey 定理证明里的二项式系数得到上界

$$R(n,n)\le \binom{2n-2}{n-1}\approx \frac{2^{2n}}{4\sqrt{\pi n}}.$$

$R(n,n)$ 的定义在 [[Ramsey数]]。
