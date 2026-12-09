---
title: ZFC与无穷公理
book: "[[数学基础]]"
part: "[[03 集合与关系]]"
tags:
  - 离散数学
  - 同等学力
  - 集合与关系
status: 摘录
source: "Mitchel T. Keller and William T. Trotter, Applied Combinatorics, 2017, Section B.19"
source_url: https://www.appliedcombinatorics.org/book/s_background_ZFC.html
license: CC BY-SA 4.0
---

# ZFC与无穷公理

[[03 集合与关系|集合与关系]] · [[集合]] · [[来源]]

> [!info] 来源
> 译自 Mitchel T. Keller, William T. Trotter, *Applied Combinatorics* (2017), Section B.19。
> 原文：<https://www.appliedcombinatorics.org/book/s_background_ZFC.html>
> 许可：[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。有改动：译成中文。
> 本页单独使用 CC BY-SA 4.0，不并入 Levin 的 CC BY-NC-SA 笔记。

原书先指出，用直观的集合来给数系奠基会有危险。它举的例子是：对集合 $X$ 与 $Y$，下面两句在 $X$、$Y$ 有限时等值，在无限时并不等值。

- 存在单射 $f:X\rightarrow Y$。
- 存在满射 $g:Y\rightarrow X$。

在 ZFC 里，「集合」和属于关系 $\in$ 是不加定义的。若 $A$ 与 $B$ 是集合，则 $A\in B$ 与 $A\notin B$ 恰好有一个为真。集合之间还有一个等价关系 $=$。

> [!abstract] 公理 B.52 ZFC
> 外延公理。两个集合相等，当且仅当它们有相同的元素。
>
> 空集公理。存在一个没有元素的集合 $\emptyset$。
>
> 配对公理。若 $x$ 与 $y$ 是集合，则存在一个集合，它的元素恰好是 $x$ 和 $y$，记作 $\{x,y\}$。若 $x=y$，则只写 $\{x\}$。
>
> 并集公理。对任何集合 $x$，存在集合 $y$，使 $y$ 的元素恰好是 $x$ 的元素的元素。
>
> 无穷公理。存在一个集合 $x$，使 $\emptyset\in x$，并且只要 $y\in x$，就有 $\{y,\{y\}\}\in x$。
>
> 幂集公理。每个集合都有幂集。也就是说，对任何集合 $x$，存在集合 $y$，使 $y$ 的元素恰好是 $x$ 的子集。
>
> 正则公理。每个非空集合 $x$ 都含有某个元素 $y$，使 $x$ 与 $y$ 没有公共元素。
>
> 分离公理（子集公理）。给定任何集合和任何命题 $P(x)$，原集合有一个子集，它恰好包含那些使 $P(x)$ 成立的元素 $x$。
>
> 替换公理。给定任何集合和任何映射——形式上是一个命题 $P(x,y)$，并且 $P(x,y_1)$ 与 $P(x,y_2)$ 蕴涵 $y_1=y_2$——存在一个集合，它恰好包含原集合各元素的像。
>
> 选择公理。给定任何一组两两无交的非空集合，至少存在一个集合，它与其中每一个非空集合恰好有一个公共元素。

原书把 Peano 公设列为可以继续查阅的题目，但没有写出这些公设，也没有从无穷公理构造出自然数集合。因此本页只记录无穷公理本身，不补写自然数的构造。
