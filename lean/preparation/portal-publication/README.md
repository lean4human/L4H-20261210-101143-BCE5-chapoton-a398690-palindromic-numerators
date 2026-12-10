# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Chapoton’s palindromic numerator conjecture for OEIS A398690

## Original statement

    For integers $r\ge 3$ and $q\ge 0$, define the simplified Verlinde sum
    
    $$
    A(r,q)=\frac{1}{2q+1}\sum_{j=0}^{2q}(-1)^{rj}
    \left[\sin\left(\frac{(2j+1)2\pi}{8q+4}\right)\right]^{2-r}.
    $$
    
    For every nonnegative integer $n$, form the row generating series
    
    $$
    F_n(z)=\sum_{q\ge 0} A(n+3,q)z^q.
    $$
    
    In OEIS A398690, Chapoton writes this series with denominator $(1-z)^{n+1}$ and conjectures that its numerator is palindromic. Show that there is a real polynomial $R_n(z)$ of degree exactly $n$ satisfying
    
    $$
    (1-z)^{n+1}F_n(z)=R_n(z),
    \qquad
    [z^j]R_n(z)=[z^{n-j}]R_n(z)\quad(0\le j\le n).
    $$

## Source or original work

    F. Chapoton, “Triangle of polynomials related to Verlinde numbers,” The On-Line Encyclopedia of Integer Sequences, A398690, Comments. The entry’s author line is dated 6 August 2026.

## Definitions and assumptions

    Interpret the series identity in $\mathbb{R}[[z]]$. The sine arguments lie in $(0,\pi)$ for $0\le j\le 2q$, so the integer powers in the sum are defined.
