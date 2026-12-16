# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the diagonal Ramsey growth limit equal to two?

## Original statement

    For each positive integer $k$, let $R(k,k)$ be the least positive integer $n$ such that every red–blue colouring of the edges of the complete graph $K_n$ contains a monochromatic copy of $K_k$. Do the real $k$th roots of these diagonal Ramsey numbers converge to two? Equivalently, does
    $$\lim_{k\to\infty} R(k,k)^{1/k}=2$$
    hold?
    
    Immediately after equation (2), Erdős proposes two as a possible limit. In the same paragraph he also asks whether the limit exists and asks separately for its value without specifying one. The existence question is Lean4Human problem AA4B.

## Source or original work

    Paul Erdős, Problems and results in combinatorial analysis and graph theory, Discrete Mathematics 72 (1988), 81–92. Section 4, printed page 83, the question immediately after equation (2).

## Definitions and assumptions

    The index $k$ runs through the positive integers. Every edge receives exactly one of two colours, and the roots and limit are taken in the real numbers.

## Source attribution

Authors: Paul Erdős

Location: Section 4, printed page 83, the question immediately after equation (2) asking whether the limit equals two.

Paul Erdős posed the specific question in the cited 1988 paper. Guantao Chen, Qiong Fan and Chunxiang Wang give a later upper bound in Theorem 1 of their 2026 preprint.

Previous manuscript commit: `1d3f61d3577db33abb89d0cc2895e15bbd5252b6`

## 中文题名

对角拉姆齐数的增长极限是否等于二？

## 中文题面

对每个正整数 $k$，令 $R(k,k)$ 为满足以下性质的最小正整数 $n$：无论怎样将完全图 $K_n$ 的每条边染成红色或蓝色，总能找到一个所有边同色的 $K_k$。这些对角拉姆齐数的实数 $k$ 次方根是否收敛到二？也就是说，下面的等式是否成立？
$$\lim_{k\to\infty} R(k,k)^{1/k}=2$$

Erdős 在式（2）后直接提出二这个可能的极限值。同一段还问极限是否存在，并单独要求确定极限值，该求值问题未预设答案。存在性子问是 Lean4Human 的 AA4B 题。

## 中文假设

下标 $k$ 遍历正整数。每条边恰好染成两种颜色中的一种，方根和极限均在实数中取。
