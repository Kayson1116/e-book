---
title: 同构与Cayley定理
aliases:
  - Cayley 定理
  - 同构与 Cayley 定理
book: "[[数学基础]]"
part: "[[06 代数结构]]"
tags:
  - 离散数学
  - 同等学力
  - 代数结构
status: 摘录
source: "Thomas W. Judson, Abstract Algebra: Theory and Applications, Section 9.1"
source_url: https://judsonbooks.org/aata-files/aata-html/isomorph-section-definitions.html
license: GFDL 1.2 or later
---

# 同构与Cayley定理

[[06 代数结构|代数结构]] · [[循环群]] · [[Lagrange定理]] · [[正规子群与商群]] · [[来源]]

> [!info] 来源
> 译自 Thomas W. Judson, *Abstract Algebra: Theory and Applications*（2026-08-04 版）, Section 9.1 Definition and Examples。
> 原文：<https://judsonbooks.org/aata-files/aata-html/isomorph-section-definitions.html>
> ©1997–2026 Thomas W. Judson, Robert A. Beezer. Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.2 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is included at <https://judsonbooks.org/aata-files/aata-html/appendix-gfdl.html>. 本页是中文摘译，属于修改版。
> 本页单独使用 GFDL，不并入 Levin 的 CC BY-NC-SA 笔记。

本页给出同构和 Cayley 定理。同态的一般定义在 [[同态与第一同构定理]]。本页没有「变换群」这个术语，也没有单独编号的置换群定义。Cayley 定理说每个群都同构于一个置换群。

## 术语

| 术语 | 英文 | 见于 |
| --- | --- | --- |
| 同构 | isomorphic | 本节开头 |
| 同构映射 | isomorphism | 本节开头 |
| 左正则表示 | left regular representation | 定理 9.1.12 之后 |

## 定义

> [!abstract] 同构
> 群 $(G,\cdot)$ 与 $(H,\circ)$ 同构，是指存在一一到上的映射 $\phi:G\rightarrow H$，并且保持运算：对所有 $a,b\in G$，
>
> $$
> \phi(a\cdot b)=\phi(a)\circ\phi(b).
> $$
>
> 这时写 $G\cong H$。映射 $\phi$ 称为同构。

同构 $g\mapsto\lambda_g$ 称为 $G$ 的左正则表示。$\lambda_g$ 的定义见定理 9.1.12 的证明。

## 例题

> [!example] 例 9.1.1
> 为证明 $\mathbb{Z}_4\cong\langle i\rangle$，定义 $\phi:\mathbb{Z}_4\rightarrow\langle i\rangle$，$\phi(n)=i^n$。它是双射，因为
>
> $$
> \phi(0)=1,\quad \phi(1)=i,\quad \phi(2)=-1,\quad \phi(3)=-i.
> $$
>
> 运算被保持：
>
> $$
> \phi(m+n)=i^{m+n}=i^m i^n=\phi(m)\phi(n).
> $$

> [!example] 例 9.1.2
> 从实数加法群 $(\mathbb{R},+)$ 到正实数乘法群 $(\mathbb{R}^+,\cdot)$ 可以用指数映射定义同构。原书写出
>
> $$
> \phi(x+y)=e^{x+y}=e^x e^y=\phi(x)\phi(y).
> $$
>
> 单射和满射还要用微积分来确认。

> [!example] 例 9.1.3
> 整数同构于 $\mathbb{Q}^\ast$ 中形如 $2^n$ 的元素构成的子群。定义 $\phi:\mathbb{Z}\rightarrow\mathbb{Q}^\ast$，$\phi(n)=2^n$。则
>
> $$
> \phi(m+n)=2^{m+n}=2^m 2^n=\phi(m)\phi(n).
> $$
>
> 按定义，$\phi$ 映到子集 $\{2^n:n\in\mathbb{Z}\}$ 上。为证单射，设 $m\neq n$，并设 $m>n$。若 $\phi(m)=\phi(n)$，则 $2^m=2^n$，即 $2^{m-n}=1$。这不可能，因为 $m-n>0$。

> [!example] 例 9.1.4
> $\mathbb{Z}_8$ 与 $\mathbb{Z}_{12}$ 阶不同，不能同构。但是 $U(8)\cong U(12)$。已知
>
> $$
> U(8)=\{1,3,5,7\},\qquad U(12)=\{1,5,7,11\}.
> $$
>
> 一个同构 $\phi:U(8)\rightarrow U(12)$ 是
>
> $$
> 1\mapsto 1,\quad 3\mapsto 5,\quad 5\mapsto 7,\quad 7\mapsto 11.
> $$
>
> 这不是唯一的同构。另一个同构 $\psi$ 可以是 $\psi(1)=1$，$\psi(3)=11$，$\psi(5)=5$，$\psi(7)=7$。这两个群都同构于 $\mathbb{Z}_2\times\mathbb{Z}_2$。原书指向第 3 章例 3.3.5，该例不在本页。

> [!example] 例 9.1.5
> $S_3$ 和 $\mathbb{Z}_6$ 元素个数相同，但应当不同构，因为 $\mathbb{Z}_6$ 交换而 $S_3$ 不交换。设 $\phi:\mathbb{Z}_6\rightarrow S_3$ 是同构。取 $a,b\in S_3$ 使 $ab\neq ba$。因为 $\phi$ 是同构，存在 $m,n\in\mathbb{Z}_6$ 使 $\phi(m)=a$，$\phi(n)=b$。于是
>
> $$
> ab=\phi(m)\phi(n)=\phi(m+n)=\phi(n+m)=\phi(n)\phi(m)=ba,
> $$
>
> 与 $a,b$ 不交换矛盾。

> [!example] 例 9.1.11
> 看群 $\mathbb{Z}_3$。它的 Cayley 表是
>
> | $+$ | $0$ | $1$ | $2$ |
> | --- | --- | --- | --- |
> | $0$ | $0$ | $1$ | $2$ |
> | $1$ | $1$ | $2$ | $0$ |
> | $2$ | $2$ | $0$ | $1$ |
>
> 这张加法表说明 $\mathbb{Z}_3$ 和置换群
>
> $$
> G=\{(0),\ (0\,1\,2),\ (0\,2\,1)\}
> $$
>
> 是同一个群。同构是
>
> $$
> \begin{align*}
> 0 &\mapsto \begin{pmatrix} 0 & 1 & 2 \\ 0 & 1 & 2 \end{pmatrix}=(0),\\
> 1 &\mapsto \begin{pmatrix} 0 & 1 & 2 \\ 1 & 2 & 0 \end{pmatrix}=(0\,1\,2),\\
> 2 &\mapsto \begin{pmatrix} 0 & 1 & 2 \\ 2 & 0 & 1 \end{pmatrix}=(0\,2\,1).
> \end{align*}
> $$

## 命题与定理

> [!abstract] 定理 9.1.6
> 设 $\phi:G\rightarrow H$ 是群同构。则
>
> 1. $\phi^{-1}:H\rightarrow G$ 是同构。
> 2. $|G|=|H|$。
> 3. 若 $G$ 是阿贝尔群，则 $H$ 也是。
> 4. 若 $G$ 是循环群，则 $H$ 也是。
> 5. 若 $G$ 有 $n$ 阶子群，则 $H$ 也有 $n$ 阶子群。

> [!note]- 定理 9.1.6 的证明中原书写出的部分
> (1) 和 (2) 因为 $\phi$ 是双射。(3) 的证明如下。设 $h_1,h_2\in H$。因为 $\phi$ 是满射，存在 $g_1,g_2\in G$ 使 $\phi(g_1)=h_1$，$\phi(g_2)=h_2$。于是
>
> $$
> h_1h_2=\phi(g_1)\phi(g_2)=\phi(g_1g_2)=\phi(g_2g_1)=\phi(g_2)\phi(g_1)=h_2h_1.
> $$
>
> 原书把其余部分留到习题，本页没有写出。

由此可以刻画所有循环群。循环群本身的定义在 [[循环群]]。

> [!abstract] 定理 9.1.7
> 每个无限阶循环群都同构于 $\mathbb{Z}$。

> [!note]- 定理 9.1.7 的证明
> 设 $G$ 是无限阶循环群，$a$ 是生成元。定义 $\phi:\mathbb{Z}\rightarrow G$，$n\mapsto a^n$。则
>
> $$
> \phi(m+n)=a^{m+n}=a^ma^n=\phi(m)\phi(n).
> $$
>
> 为证单射，设 $m\neq n$，并设 $m>n$。若 $a^m=a^n$，则 $a^{m-n}=e$ 且 $m-n>0$，与 $a$ 的阶无限矛盾。满射是因为 $G$ 的每个元素都可写成某个 $a^n$，而 $\phi(n)=a^n$。

> [!abstract] 定理 9.1.8
> 若 $G$ 是 $n$ 阶循环群，则 $G$ 同构于 $\mathbb{Z}_n$。

原书说 $\phi:\mathbb{Z}_n\rightarrow G$，$k\mapsto a^k$（$0\le k<n$，$a$ 是生成元）是同构，并把证明放在章末习题。本页没有写出证明。

> [!abstract] 推论 9.1.9
> 若 $|G|=p$，$p$ 是素数，则 $G$ 同构于 $\mathbb{Z}_p$。

证明直接用推论 6.2.4，见 [[Lagrange定理]]。

> [!abstract] 定理 9.1.10
> 群的同构成所有群这个类上的等价关系。

原书把证明留作习题，本页没有写出证明。因此分类所有群的目标可以改成：在同构意义下分类所有群。两个同构的群看成同一个。

### Cayley 定理

Cayley 证明：若 $G$ 是群，则它同构于某个集合上的一个置换群，所以每个群都是置换群。这是表示定理。表示理论的目的，是把要研究的群 $G$ 同构地放进一个已经很清楚的群，例如置换群或矩阵群。

> [!abstract] 定理 9.1.12 Cayley
> 每个群都同构于一个置换群。

> [!note]- 定理 9.1.12 的证明
> 设 $G$ 是群。要对某个置换群 $\overline{G}$ 找出与 $G$ 的同构。对每个 $g\in G$，定义 $\lambda_g:G\rightarrow G$，$\lambda_g(a)=ga$。
>
> $\lambda_g$ 是 $G$ 的一个置换。若 $\lambda_g(a)=\lambda_g(b)$，则 $ga=gb$，所以 $a=b$，单射成立。对满射，给定 $a\in G$，取 $b=g^{-1}a$，则 $\lambda_g(b)=a$。
>
> 令 $\overline{G}=\{\lambda_g:g\in G\}$。函数复合下它封闭：
>
> $$
> (\lambda_g\circ\lambda_h)(a)=\lambda_g(ha)=gha=\lambda_{gh}(a).
> $$
>
> 并且 $\lambda_e(a)=ea=a$，
>
> $$
> (\lambda_{g^{-1}}\circ\lambda_g)(a)=\lambda_{g^{-1}}(ga)=g^{-1}ga=a=\lambda_e(a).
> $$
>
> 定义 $\phi:G\rightarrow\overline{G}$，$g\mapsto\lambda_g$。运算被保持：
>
> $$
> \phi(gh)=\lambda_{gh}=\lambda_g\lambda_h=\phi(g)\phi(h).
> $$
>
> 若 $\phi(g)(a)=\phi(h)(a)$，则 $ga=ha$，所以 $g=h$，$\phi$ 是单射。对任意 $\lambda_g\in\overline{G}$ 都有 $\phi(g)=\lambda_g$，所以 $\phi$ 是满射。

## 历史注记

小节 9.1.2。Arthur Cayley 1821 年生于英格兰，幼年有很长一段时间在俄国，父亲在那里经商。他在剑桥受教育，获得数学 Smith 奖第一名。成年后长期做律师，25 岁进入法律界之前，二十岁出头已经写过几篇论文。执业期间他继续做数学，这一时期写了三百多篇论文，其中包括他最好的一部分工作。1863 年他离开法律界，到剑桥任教授。他在群论、几何和线性代数等领域共写了九百多篇论文。他的法律知识对剑桥很有用，参与起草了大学的许多章程。Cayley 也是推动剑桥招收女生的人之一。

## 习题

> [!info] 习题
> 本页没有习题。定理 9.1.6 的其余部分、定理 9.1.8 是同构的证明，以及定理 9.1.10 的证明，原书都留作习题，页上没有解答，这里不补。
