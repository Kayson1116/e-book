---
title: 错排与Catalan数
book: "[[数学基础]]"
part: "[[08 母函数与递推关系]]"
tags:
  - 离散数学
  - 同等学力
  - 母函数与递推关系
status: 摘录
source: "Mitchel T. Keller and William T. Trotter, Applied Combinatorics, 2017, Sections 7.4 and 2.5"
source_url: https://www.appliedcombinatorics.org/book/s_inclusion-exclusion_derangements.html
license: CC BY-SA 4.0
---

# 错排与Catalan数

[[08 母函数与递推关系]] · [[指数型母函数与整数拆分]] · [[来源]]

> [!info] 来源
> 译自 Keller and Trotter, *Applied Combinatorics* (2017), Section 7.4 与 Example 2.28。
> 原文：<https://www.appliedcombinatorics.org/book/s_inclusion-exclusion_derangements.html>，Catalan 数在 <https://www.appliedcombinatorics.org/book/s_strings_bin-coeff.html>。
> 许可：[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。有改动：译成中文。
> 错排用到的一般容斥公式写在 [[容斥原理]]。原书没有 Stirling 数。

## 错排

设 $X$ 是 $[n]$ 上的全部排列。排列 $\sigma$ 是错排，是指对所有 $i=1,2,\ldots,n$ 都有 $\sigma(i)\ne i$。

原书的例子：$\sigma(1)=2,\sigma(2)=4,\sigma(3)=1,\sigma(4)=3$ 是错排；$\tau(1)=2,\tau(2)=4,\tau(3)=3,\tau(4)=1$ 不是，因为 $\tau(3)=3$。

令 $P_i$ 表示 $\sigma(i)=i$。错排就是哪个 $P_i$ 都不满足的那些排列。

> [!abstract] 引理 7.10
> 对每个 $S\subseteq [n]$，$N(S)$ 只依赖于 $|S|$。若 $|S|=k$，则
>
> $$N(S)=(n-k)!.$$
>
> 证明：$i\in S$ 时 $\sigma(i)$ 已经固定为 $i$，其余 $n-k$ 个位置可以任意排列。

> [!abstract] 定理 7.11
> $[n]$ 的错排个数 $d_n$ 满足
>
> $$d_n=\sum_{k=0}^{n}(-1)^k\binom{n}{k}(n-k)!.$$

原书算出

$$d_5=\binom{5}{0}5!-\binom{5}{1}4!+\binom{5}{2}3!-\binom{5}{3}2!+\binom{5}{4}1!-\binom{5}{5}0!=120-120+60-20+5-1=44.$$

> [!abstract] 定理 7.12
> $$\lim_{n\rightarrow\infty}\frac{d_n}{n!}=\frac{1}{e}.$$
>
> 等价的说法是：$[n]$ 的排列里，错排所占的比例在 $n$ 增大时趋向 $1/e$。

证明先化简

$$\frac{d_n}{n!}=\sum_{k=0}^{n}(-1)^k\frac{1}{k!},$$

再用 $e^x=\sum_{k=0}^{\infty} x^k/k!$，代入 $x=-1$。

原书把这个问题讲成帽子问题：100 位客人寄存礼帽，侍者随机发还。所有人都没有拿到自己帽子的概率非常接近 $1/e$。

> [!example] 例 7.13
> 100 顶帽子里恰好 40 位客人拿到自己的帽子，方法数是 $\binom{100}{60}d_{60}$。先选出那 60 位拿错帽子的人，再把他们的帽子错排；其余 40 顶只有一种发法。

## Catalan 数

> [!example] 例 2.27
> 从 $(m,n)$ 到 $(p,q)$ 的格路径个数是 $\binom{(p-m)+(q-n)}{p-m}$。格路径是只向右、向上的路径，也就是字母表 $\{H,V\}$ 上的串。

> [!example] 例 2.28
> 设 $n$ 是非负整数。从 $(0,0)$ 到 $(n,n)$、并且从不走到对角线 $y=x$ 上方的格路径个数是 Catalan 数
>
> $$C(n)=\frac{1}{n+1}\binom{2n}{n}.$$

设 $\mathcal{P}$ 是从 $(0,0)$ 到 $(n,n)$ 的全部格路径，则 $|\mathcal{P}|=\binom{2n}{n}$。一条路径是好的，是指任何一个前缀里 $V$ 的个数都不超过 $H$ 的个数；否则是坏的。原书的例子：$HHVHVVHHHVHVVV$ 是到 $(7,7)$ 的好路径，$HVHVHHVVVHVHHV$ 是坏的，因为走了 9 步之后有 5 个 $V$ 和 4 个 $H$。

对坏路径 $s$，设 $i$ 是使前 $i$ 位里 $V$ 多于 $H$ 的最小整数。$i$ 必是奇数，写成 $i=2j+1$，则前 $i$ 位里有 $j$ 个 $H$ 和 $j+1$ 个 $V$。把后面的 $H$ 与 $V$ 对换，得到从 $(0,0)$ 到 $(n-1,n+1)$ 的路径。这个对应是坏路径与这种路径之间的双射，后者有 $\binom{2n}{n-1}$ 条。所以

$$C(n)=\binom{2n}{n}-\binom{2n}{n-1}=\frac{1}{n+1}\binom{2n}{n}.$$
