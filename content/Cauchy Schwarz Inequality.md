---
Created: 2025-11-04
Type: Zettel
aliases:
References:
Links:
  - "[[Dot product]]"
tags:
  - MATH31AH
---
> [!theorem] Cauchy–Schwarz inequality
> Let $v,w \in \mathbb{R}^n$. Then
> $$
> \lvert \langle v,w\rangle \rvert
> \leq \lVert v\rVert\,\lVert w\rVert.
> $$
> Equality holds if and only if $v$ and $w$ are linearly dependent.

- In other words, the [[Dot product|dot product]] of two vectors will always be less than or equal to the magnitudes of the two vectors
	- The only case where they are equal is when the vectors are linearly dependent, or when the angle between them either 0 or 180.

> [!remark] Geometric interpretation
> For nonzero vectors $v$ and $w$, Cauchy–Schwarz implies
> $$
> -1 \leq
> \frac{\langle v,w\rangle}{\lVert v\rVert\,\lVert w\rVert}
> \leq 1.
> $$
> Consequently, the angle $\theta$ between the vectors is defined by
> $$
> \cos\theta
> = \frac{\langle v,w\rangle}{\lVert v\rVert\,\lVert w\rVert}.
> $$

- This remark relates to another definition of the dot product
	- We know the dot product can also be defined as: $v \cdot w = \lVert v \rVert \lVert w \rVert\cos \theta$, where $\theta$ is the angle between vectors

> [!proof] Proof
> If $w=0$, the result is immediate. Assume $w\neq0$ and consider, for $t\in\mathbb R$,
> $$
> \begin{aligned}
> 0 \leq \lVert v-tw\rVert^2
>   &= \langle v-tw,v-tw\rangle \\
>   &= \lVert v\rVert^2
>      -2t\langle v,w\rangle
>      +t^2\lVert w\rVert^2.
> \end{aligned}
> $$
> This quadratic is nonnegative for every $t$, so its discriminant is nonpositive:
> $$
> \begin{aligned}
> 4\lvert\langle v,w\rangle\rvert^2
>   -4\lVert v\rVert^2\lVert w\rVert^2 &\leq 0, \\
> \lvert\langle v,w\rangle\rvert
>   &\leq \lVert v\rVert\,\lVert w\rVert.
> \end{aligned}
> $$
> Equality holds exactly when the quadratic has a root—that is, when
> $v=tw$ for some $t\in\mathbb R$. Thus equality holds exactly when $v$ and
> $w$ are linearly dependent.
