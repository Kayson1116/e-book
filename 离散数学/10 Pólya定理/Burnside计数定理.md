---
title: Burnside计数定理
book: "[[离散数学]]"
part: "[[10 Pólya定理]]"
tags:
  - 离散数学
  - 同等学力
  - Pólya定理
status: 摘录
source: "Thomas W. Judson, Abstract Algebra: Theory and Applications, Section 14.3"
source_url: https://judsonbooks.org/aata-files/aata-html/actions-section-burnsides-counting-theorem.html
license: GFDL 1.2 or later
---

# Burnside计数定理

[[10 Pólya定理|Pólya 定理]] · [[群]] · [[来源]]

> [!info] 来源
> 译自 Thomas W. Judson, *Abstract Algebra: Theory and Applications*（2026-08-04 版）, Section 14.3 Burnside’s Counting Theorem。
> 原文：<https://judsonbooks.org/aata-files/aata-html/actions-section-burnsides-counting-theorem.html>
> ©1997–2026 Thomas W. Judson, Robert A. Beezer. Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.2 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is included at <https://judsonbooks.org/aata-files/aata-html/appendix-gfdl.html>. 本页是中文摘译，属于修改版。
> 本页单独使用 GFDL，不并入 Levin 的 CC BY-NC-SA 笔记。

群作用在 <https://judsonbooks.org/aata-files/aata-html/actions-section-groups-acting-on-sets.html>。设 $X$ 是集合，$G$ 是群。$G$ 在 $X$ 上的左作用是映射 $G \times X \to X$。$X$ 在这个作用下分成的每一块叫一条轨道。含 $x$ 的轨道记作 $\mathcal{O}_x$。

> [!abstract] 定理 14.3.3 Burnside
> 设有限群 $G$ 作用在集合 $X$ 上，$k$ 是 $X$ 的轨道数。则
>
> $$k = \frac{1}{\lvert G \rvert} \sum_{g \in G} \lvert X_g \rvert.$$

$X_g$ 是被 $g$ 固定的点的集合。原书用正方形顶点的黑白着色说明：旋转之下，有些着色是同一种。定理计算的是可区分的做法有多少种。

这一节没有 Pólya 计数定理，也没有母函数形式和图的计数。
