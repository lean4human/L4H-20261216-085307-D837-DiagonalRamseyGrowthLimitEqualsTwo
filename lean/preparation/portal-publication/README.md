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
