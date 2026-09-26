---
Created: 2025-12-02
Type: Zettel
aliases:
References:
Links:
  - "[[Eigenbasis]]"
tags:
  - MATH31AH
---
> [!definition] Diagonalizable matrix
> A matrix $A\in M_n(\mathbb R)$ is **diagonalizable** if there is an
> invertible matrix $S\in M_n(\mathbb R)$ such that
> $$
> S^{-1}AS=D,
> $$
> where $D$ is a [[Special matrices|diagonal matrix]].

> [!theorem] Eigenbasis criterion
> A matrix $A\in M_n(\mathbb R)$ is diagonalizable if and only if
> $\mathbb R^n$ has a basis consisting of eigenvectors of $A$.

> [!proof] Why an eigenbasis diagonalizes a matrix
> Let $B=(v_1,\ldots,v_n)$ be an [[Eigenbasis|eigenbasis]] with
> $Av_j=\lambda_jv_j$. The matrix of $A$ with respect to $B$ is
> $$
> \begin{aligned}
> [A]_B
>   &= \begin{bmatrix}
>      [Av_1]_B & \cdots & [Av_n]_B
>      \end{bmatrix} \\
>   &= \begin{bmatrix}
>      [\lambda_1v_1]_B & \cdots & [\lambda_nv_n]_B
>      \end{bmatrix} \\
>   &= \operatorname{diag}(\lambda_1,\ldots,\lambda_n).
> \end{aligned}
> $$
> If
> $$
> S=\begin{bmatrix}v_1&\cdots&v_n\end{bmatrix},
> $$
> then $S$ is invertible and
> $$
> S^{-1}AS
> =\operatorname{diag}(\lambda_1,\ldots,\lambda_n).
> $$

> [!example] Finding the eigenvalues
> Let
> $$
> A=\begin{bmatrix}
> 1&-1&0\\
> -1&2&-1\\
> 0&-1&1
> \end{bmatrix}.
> $$
> Its characteristic polynomial factors as
> $$
> \begin{aligned}
> \det(A-xI_3)
>   &= \det\begin{bmatrix}
>      1-x&-1&0\\
>      -1&2-x&-1\\
>      0&-1&1-x
>      \end{bmatrix} \\
>   &= (1-x)\bigl((2-x)(1-x)-2\bigr) \\
>   &= -x(1-x)(3-x).
> \end{aligned}
> $$
> Thus the eigenvalues are $0$, $1$, and $3$. Because they are distinct,
> their associated eigenvectors are linearly independent, so $A$ is
> diagonalizable.
