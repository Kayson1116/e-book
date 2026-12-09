---
title: Ramsey数
book: "[[数学基础]]"
part: "[[09 容斥原理和鸽巢原理]]"
tags:
  - 离散数学
  - 同等学力
  - 容斥原理和鸽巢原理
status: 摘录
source: "Mitchel T. Keller and William T. Trotter, Applied Combinatorics, 2017, Sections 4.1, 11.1, 11.2, 11.3, and 11.5"
source_url: https://www.appliedcombinatorics.org/book/s_probmeth_graph-ramsey.html
license: CC BY-SA 4.0
---

# Ramsey数

[[09 容斥原理和鸽巢原理]] · [[容斥与鸽巢]] · [[来源]]

> [!info] 来源
> 译自 Keller and Trotter, *Applied Combinatorics* (2017), Sections 4.1, 11.1, 11.2, 11.3, and 11.5。Levin 的鸽巢原理已写在 [[容斥与鸽巢]]。这里是原书自己的命题，以及由它推广得到的 Ramsey 数。
> 原文：<https://www.appliedcombinatorics.org/book/s_probmeth_graph-ramsey.html>，小 Ramsey 数在 <https://www.appliedcombinatorics.org/book/s_ramsey_small.html>，一般定理在 <https://www.appliedcombinatorics.org/book/s_ramsey_theorem.html>。
> 许可：[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。有改动：译成中文。

$[n]=\{1,2,\ldots,n\}$。$C(X,k)$ 是 $X$ 的全部 $k$ 元子集组成的族，所以 $|C([n],k)|=\binom{n}{k}$。

> [!abstract] 命题 4.1 鸽巢原理
> 若 $f:X\rightarrow Y$ 是函数，并且 $|X|>|Y|$，则存在 $y\in Y$ 和互异的 $x,x'\in X$，使 $f(x)=f(x')=y$。
>
> 原书的口语说法：把 $n+1$ 只鸽子放进 $n$ 个洞，必有两只鸽子在同一个洞里。

第 11.1 节把它写成：若 $t>n(k-1)$，$f:[t]\rightarrow[n]$，则存在 $k$ 元子集 $H\subseteq [t]$ 和 $j\in[n]$，使每个 $i\in H$ 都有 $f(i)=j$。

> [!abstract] 引理 11.1
> 任何至少有六个顶点的图，或者含有一个 3 个顶点的完全子图，或者含有一个 3 个顶点的独立集。

证明。任取顶点 $x$，把其余顶点分成邻点集 $S_1$ 和非邻点集 $S_2$。顶点数至少是 6，所以 $|S_1|\ge 3$ 或 $|S_2|\ge 3$。若 $|S_1|\ge 3$，从中取 $y_1,y_2,y_3$。它们之间只要有一条边，$x$ 和这条边的两端就构成三角形；若一条边都没有，这三个点就是独立集。$|S_2|\ge 3$ 时同样论证。

六这个界是紧的：五个顶点的圈既没有三角形，也没有三个顶点的独立集。原书引理的英文是 “six of more vertices”。

> [!abstract] 定理 11.2 图的 Ramsey 定理
> 若 $m$ 与 $n$ 是正整数，则存在最小的正整数 $R(m,n)$，使任何至少有 $R(m,n)$ 个顶点的图，或者含有 $m$ 个顶点的完全子图，或者含有 $n$ 个顶点的独立集。

原书证明 $R(m,n)$ 存在，并且

$$R(m,n)\le \binom{m+n-2}{m-1}.$$

$m\le 2$ 或 $n\le 2$ 时这是平凡的。然后对 $t=m+n$ 归纳。任取顶点 $x$，把其余顶点分成邻点集 $S_1$ 和非邻点集 $S_2$，再用

$$\binom{m+n-2}{m-1}=\binom{m+n-3}{m-2}+\binom{m+n-3}{n-2}$$

保证两边至少有一边大到可以调用归纳假设。

> [!abstract] 第 11.2 节的已知值
> $R(3,3)=6$，$R(4,4)=18$，并且 $43\le R(5,5)\le 49$。原书引 Erdős 的话说，集中世界上的数学才能也许能算出 $R(5,5)$，而 $R(6,6)$ 的精确值可能超出集体能力。
>
> 图 11.3 在 $3\le m,n\le 9$ 时列出 $R(m,n)$。单独一个数是精确值，两个数是下界和上界。表按 2014 年 1 月 12 日的 Dynamic Survey #DS1 更新。对称的格子原书只印了一次，下面把印出的数按行写出。
>
> $m=3$ 的一行，从 $n=3$ 到 $n=9$：$6$，$9$，$14$，$18$，$23$，$36$，$39$。
>
> $m=4$，从 $n=4$ 起：$18$，$25$，$(36,41)$，$(49,61)$，$(58,84)$，$(73,115)$。
>
> $m=5$，从 $n=5$ 起：$(43,49)$，$(58,87)$，$(80,143)$，$(101,216)$，$(126,316)$。
>
> $m=6$，从 $n=6$ 起：$(102,165)$，$(113,298)$，$(127,495)$，$(169,780)$。
>
> $m=7$，从 $n=7$ 起：$(205,540)$，$(217,1031)$，$(241,1713)$。
>
> $m=8$，从 $n=8$ 起：$(282,1870)$，$(317,3583)$。
>
> $m=9$，$n=9$：$(565,6588)$。

Stirling 近似给出的上界 $R(n,n)\le \binom{2n-2}{n-1}$ 写在 [[组合恒等式与Stirling近似]]。

> [!abstract] 定理 11.6
> 原书页面上的陈述照录如下。设 $r$ 与 $s$ 是正整数，$\mathbf{h}=(h_1,h_2,\ldots,h_r)$ 是一串整数，并且对每个 $i=1,2,\ldots,s$ 都有 $h_i\ge s$。则存在最小的正整数 $R(s:h_1,h_2,\ldots,h_r)$，使得若 $n\ge n_0$，并且 $\phi:C([n],s]\rightarrow [r]$ 是任一函数，则存在整数 $\alpha\in [r]$ 和子集 $H_\alpha\subseteq [n]$，$|H_\alpha|=h_\alpha$，使每个 $S\in C(H_\alpha,s)$ 都满足 $\phi(S)=\alpha$。
>
> 原书没有给出一般情形的证明。它说明 $s=1$ 就是命题 4.1 的鸽巢原理，$s=r=2$ 就是定理 11.2。一般情形需要双重归纳，先对 $r$，再对 $s$。页面上的 $n_0$ 和 $C([n],s]$ 按 HTML 原文保留，原书没有在这一节另外定义 $n_0$。
