---
title: Skolem标准形
book: "[[数学基础]]"
part: "[[02 谓词逻辑]]"
tags:
  - 离散数学
  - 同等学力
  - 谓词逻辑
status: 摘录
source: "The Open Logic Project, The Open Logic Text, Complete Build, revision 3aacf4a (2026-11-16), Problem 16.7"
source_url: https://openlogicproject.org/
license: CC BY 4.0
---

# Skolem标准形

[[02 谓词逻辑|谓词逻辑]] · [[前束范式与量词等值]] · [[来源]]

> [!info] 来源
> 译自 *The Open Logic Text*, Complete Build, revision 3aacf4a（2026-11-16）, Problem 16.7。
> 原文：<https://openlogicproject.org/>
> 许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。有改动：译成中文。
> 本页单独使用 CC BY 4.0。原书只陈述了下面这一种情形，没有给出任意公式的 Skolem 化步骤。

> [!abstract] 问题 16.7
> 设 $f$ 是一个不出现在 $\varphi(x,y)$ 里的函数符号。证明：存在结构 $M$ 使
>
> $$M \models \forall x \exists y\, \varphi(x,y)$$
>
> 当且仅当存在结构 $M'$ 使
>
> $$M' \models \forall x\, \varphi(x, f(x)).$$
>
> 原书接着说：这个问题是所谓 Skolem 定理的一个特殊情形；$\forall x\, \varphi(x, f(x))$ 叫作 $\forall x \exists y\, \varphi(x,y)$ 的一个 Skolem 标准形。

原书没有在这一处写出证明，也没有定义一般公式的 Skolem 标准形。谓词逻辑的归结规则同样只在讨论推演系统时被点名，没有给出消解步骤，本页不补写。
