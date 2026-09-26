---
Created: 2025-10-23
Type: Zettel
aliases:
References:
Links:
  - "[[Matrices]]"
tags:
  - MATH31AH
---
> [!definition] Homogeneous and inhomogeneous systems
> A system is **homogeneous** when every equation has zero on the right-hand
> side; otherwise it is **inhomogeneous**. The solutions of the associated
> homogeneous system form a [[Null Spaces|null space]]. If $v$ is one solution
> of an inhomogeneous system, then every solution has the form $v+w$, where
> $w$ solves the associated homogeneous system.

> [!example] Solving a system by row reduction
> Consider
> $$
> \begin{aligned}
> 2x+y+3z &= 1, \\
> x-y &= 1, \\
> 2x-z &= 1.
> \end{aligned}
> $$
> In matrix form this is
> $$
> \begin{bmatrix}
> 2 & 1 & 3 \\
> 1 & -1 & 0 \\
> 2 & 0 & -1
> \end{bmatrix}
> \begin{bmatrix}x\\y\\z\end{bmatrix}
> =
> \begin{bmatrix}1\\1\\1\end{bmatrix}.
> $$
> Row reduction of the augmented matrix gives
> $$
> \left[
> \begin{array}{ccc|c}
> 2&1&3&1\\
> 1&-1&0&1\\
> 2&0&-1&1
> \end{array}
> \right]
> \sim
> \left[
> \begin{array}{ccc|c}
> 1&0&0&\frac{5}{9}\\
> 0&1&0&-\frac{4}{9}\\
> 0&0&1&\frac{1}{9}
> \end{array}
> \right].
> $$
> Therefore
> $$
> (x,y,z)=\left(\frac59,-\frac49,\frac19\right).
> $$

> [!example] A system with a compatibility condition
> Consider
> $$
> \begin{aligned}
> x_1+x_2 &= a_1, & x_2+x_3 &= a_2,\\
> x_3+x_4 &= a_3, & x_4+x_1 &= a_4.
> \end{aligned}
> $$
> Row reduction produces a final row
> $$
> \left[
> \begin{array}{cccc|c}
> 0&0&0&0&a_4-a_1+a_2-a_3
> \end{array}
> \right].
> $$
> Hence the system is solvable exactly when
> $$
> a_4-a_1+a_2-a_3=0.
> $$

> [!example] Row operations as matrix multiplication
> For
> $$
> A=\begin{bmatrix}2&0&2\\5&1&0\end{bmatrix},
> $$
> the operation $R_2\leftarrow R_2-\frac52R_1$ is left multiplication by
> an elementary matrix:
> $$
> \begin{bmatrix}1&0\\-\frac52&1\end{bmatrix}
> \begin{bmatrix}2&0&2\\5&1&0\end{bmatrix}
> =
> \begin{bmatrix}2&0&2\\0&1&-5\end{bmatrix}.
> $$

> [!example] Computing a matrix inverse
> To compute the inverse of
> $$
> A=\begin{bmatrix}2&3&5\\0&4&1\\0&0&7\end{bmatrix},
> $$
> row-reduce the augmented matrix $[A\mid I]$ until its left side is $I$:
> $$
> \left[
> \begin{array}{ccc|ccc}
> 2&3&5&1&0&0\\
> 0&4&1&0&1&0\\
> 0&0&7&0&0&1
> \end{array}
> \right]
> \sim
> \left[
> \begin{array}{ccc|ccc}
> 1&0&0&\frac12&-\frac38&-\frac{17}{56}\\
> 0&1&0&0&\frac14&-\frac1{28}\\
> 0&0&1&0&0&\frac17
> \end{array}
> \right].
> $$
> Thus
> $$
> A^{-1}=
> \begin{bmatrix}
> \frac12&-\frac38&-\frac{17}{56}\\
> 0&\frac14&-\frac1{28}\\
> 0&0&\frac17
> \end{bmatrix}.
> $$
