---
title: Lagrange定理
aliases:
  - Lagrange 定理
book: "[[数学基础]]"
part: "[[06 代数结构]]"
tags:
  - 离散数学
  - 同等学力
  - 代数结构
status: 摘录
source: "Thomas W. Judson, Abstract Algebra: Theory and Applications, Section 6.2"
source_url: https://judsonbooks.org/aata-files/aata-html/cosets-section-lagranges-theorem.html
license: GFDL 1.2 or later
---

# Lagrange定理

[[06 代数结构|代数结构]] · [[陪集]] · [[同构与Cayley定理]] · [[来源]]

> [!info] 来源
> 译自 Thomas W. Judson, *Abstract Algebra: Theory and Applications*（2026-08-04 版）, Section 6.2 Lagrange’s Theorem。
> 原文：<https://judsonbooks.org/aata-files/aata-html/cosets-section-lagranges-theorem.html>
> ©1997–2026 Thomas W. Judson, Robert A. Beezer. Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.2 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is included at <https://judsonbooks.org/aata-files/aata-html/appendix-gfdl.html>. 本页是中文摘译，属于修改版。
> 本页单独使用 GFDL，不并入 Levin 的 CC BY-NC-SA 笔记。

指数 $[G:H]$ 的定义在 [[陪集]]。本页没有单独编号的例题。

## 命题与定理

> [!abstract] 命题 6.2.1
> 设 $H$ 是 $G$ 的子群，$g\in G$。定义 $\phi:H\rightarrow gH$，$\phi(h)=gh$。则 $\phi$ 是双射，因此 $H$ 与 $gH$ 的元素个数相同。

> [!note]- 命题 6.2.1 的证明
> 先证单射。若 $\phi(h_1)=\phi(h_2)$，则 $gh_1=gh_2$。由左消去律，$h_1=h_2$。满射是直接的：$gH$ 的每个元素都是某个 $h\in H$ 的 $gh$，而 $\phi(h)=gh$。

> [!abstract] 定理 6.2.2 Lagrange
> 设 $G$ 是有限群，$H$ 是 $G$ 的子群。则 $|G|/|H|=[G:H]$ 是 $H$ 在 $G$ 中不同左陪集的个数。特别地，$H$ 的元素个数整除 $G$ 的元素个数。

> [!note]- 定理 6.2.2 的证明
> $G$ 被划分成 $[G:H]$ 个不同的左陪集。每个左陪集有 $|H|$ 个元素，所以 $|G|=[G:H]\,|H|$。

> [!abstract] 推论 6.2.3
> 设 $G$ 是有限群，$g\in G$。则 $g$ 的阶整除 $G$ 的元素个数。

> [!abstract] 推论 6.2.4
> 设 $|G|=p$，$p$ 是素数。则 $G$ 是循环群，并且每个 $g\in G$、$g\neq e$ 都是生成元。

> [!note]- 推论 6.2.4 的证明
> 取 $g\in G$ 且 $g\neq e$。由推论 6.2.3，$g$ 的阶整除群的阶。$|\langle g \rangle|>1$，所以这个阶只能是 $p$。因此 $g$ 生成 $G$。

推论 6.2.4 说明，素数阶 $p$ 的群应当和 $\mathbb{Z}_p$ 看起来一样。同构的说法在 [[同构与Cayley定理]] 的推论 9.1.9。

> [!abstract] 推论 6.2.5
> 设 $H,K$ 是有限群 $G$ 的子群，并且 $G\supset H\supset K$。则
>
> $$
> [G:K]=[G:H][H:K].
> $$

> [!note]- 推论 6.2.5 的证明
> $$
> [G:K]=\frac{|G|}{|K|}=\frac{|G|}{|H|}\cdot\frac{|H|}{|K|}=[G:H][H:K].
> $$

> [!warning] 注记 6.2.6 Lagrange 定理的逆不成立
> $A_4$ 的阶是 $12$，但可以证明它没有 $6$ 阶子群。按 Lagrange 定理，$12$ 阶群的子群的阶只能是 $1,2,3,4,6$。这并不保证每种阶的子群都存在。证明 $A_4$ 没有 $6$ 阶子群时，原书先假定有这样的子群 $H$，再推出矛盾。$A_4$ 有八个 $3$-循环，所以 $H$ 必须含一个 $3$-循环。下面的命题说明：只要含一个 $3$-循环，$H$ 的元素就会多于六个。

> [!abstract] 命题 6.2.7
> $A_4$ 没有 $6$ 阶子群。

> [!note]- 命题 6.2.7 的证明
> 设 $H$ 是 $6$ 阶子群。则 $[A_4:H]=2$，所以只有两个陪集。其中一个就是 $H$ 本身，左右陪集必须重合，因此对每个 $g\in A_4$ 都有 $gH=Hg$，也就是 $gHg^{-1}=H$。
>
> $A_4$ 有八个 $3$-循环，至少一个在 $H$ 中。不失一般性，设 $(1\,2\,3)\in H$。则 $(1\,2\,3)^{-1}=(1\,3\,2)$ 也在 $H$ 中。对所有 $g\in A_4$ 和 $h\in H$ 都有 $ghg^{-1}\in H$，并且
>
> $$
> \begin{align*}
> (1\,2\,4)(1\,2\,3)(1\,2\,4)^{-1}
> &= (1\,2\,4)(1\,2\,3)(1\,4\,2)=(2\,4\,3),\\
> (2\,4\,3)(1\,2\,3)(2\,4\,3)^{-1}
> &= (2\,4\,3)(1\,2\,3)(2\,3\,4)=(1\,4\,2).
> \end{align*}
> $$
>
> 因此 $H$ 至少含下面七个元素：
>
> $$
> (1),\ (1\,2\,3),\ (1\,3\,2),\ (2\,4\,3),\ (2\,3\,4),\ (1\,4\,2),\ (1\,2\,4).
> $$
>
> 这里 $(2\,4\,3)^{-1}=(2\,3\,4)$，$(1\,4\,2)^{-1}=(1\,2\,4)$。所以 $A_4$ 没有 $6$ 阶子群。

关于等长的循环，还可以再说一条。

> [!abstract] 定理 6.2.8
> $S_n$ 中两个循环 $\tau$ 和 $\mu$ 长度相同，当且仅当存在 $\sigma\in S_n$ 使 $\mu=\sigma\tau\sigma^{-1}$。

> [!note]- 定理 6.2.8 的证明
> 设
>
> $$
> \tau=(a_1,a_2,\ldots,a_k),\qquad \mu=(b_1,b_2,\ldots,b_k).
> $$
>
> 定义置换 $\sigma$，使 $\sigma(a_1)=b_1$，$\sigma(a_2)=b_2$，一直到 $\sigma(a_k)=b_k$。则 $\mu=\sigma\tau\sigma^{-1}$。
>
> 反过来，设 $\tau=(a_1,a_2,\ldots,a_k)$ 是 $k$-循环，$\sigma\in S_n$。若 $\sigma(a_i)=b$，并且 $\sigma(a_{(i \bmod k)+1})=b'$，则 $\mu(b)=b'$。于是
>
> $$
> \mu=(\sigma(a_1),\sigma(a_2),\ldots,\sigma(a_k)).
> $$
>
> $\sigma$ 是双射，所以 $\mu$ 是与 $\tau$ 等长的循环。

## 习题

> [!info] 习题
> 本页没有习题。
