# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Ulam conjecture on superpolynomial growth of monochromatic union-closed families

## Original statement

    Is it true that for every real $c$ there is a threshold $n_0\in\mathbb N$, which may depend on $c$, such that every natural number $n>n_0$ satisfies
    $$F(n)>n^c\,?$$

## Source or original work

    Erdős and Ulam’s conjecture in Paul Erdős’s 1978 proceedings paper, Section 6, printed page 39. It is one of the two growth comparisons in Erdős Problems 1183.

## Definitions and assumptions

    Let $n\in\mathbb N$ and let $[n]=\{1,\ldots,n\}$, with $[0]=\varnothing$. A two-colouring is any function $\chi:\mathcal P([n])\to\{0,1\}$. The power set includes the empty subset, and constant colourings are allowed.
    
    A family $\mathcal F\subseteq\mathcal P([n])$ is monochromatic if $\chi$ is constant on $\mathcal F$. It is union-closed if $A\cup B\in\mathcal F$ for every $A,B\in\mathcal F$. Let $F(n)$ be the largest integer $m$ such that every two-colouring admits a monochromatic union-closed family of at least $m$ members.
