# Evidence: $Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}$ for $n = 1, 2, 3, 4$

The cases below check the identity numerically for small $n$.
They are evidence, not a proof.

## Fibonacci values used

```math
F_0 = 0, \quad F_1 = 1, \quad F_2 = 1, \quad F_3 = 2, \quad F_4 = 3, \quad F_5 = 5
```

```math
Q =
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
```

## n = 1

```math
Q^1 = Q = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

The formula with $n = 1$ gives $\begin{bmatrix} F_{2} & F_{1} \\ F_{1} & F_{0} \end{bmatrix}$, the same matrix. ✓

## n = 2

```math
Q^2 = Q\,Q =
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix}
F_2F_2 + F_1F_1 & F_2F_1 + F_1F_0 \\
F_1F_2 + F_0F_1 & F_1F_1 + F_0F_0
\end{bmatrix}
```

Substituting the values:

```math
Q^2 =
\begin{bmatrix}
1\cdot1 + 1\cdot1 & 1\cdot1 + 1\cdot0 \\
1\cdot1 + 0\cdot1 & 1\cdot1 + 0\cdot0
\end{bmatrix}
=
\begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}
=
\begin{bmatrix} F_3 & F_2 \\ F_2 & F_1 \end{bmatrix}
```

The formula with $n = 2$ gives $\begin{bmatrix} F_{3} & F_{2} \\ F_{2} & F_{1} \end{bmatrix}$. ✓

## n = 3

```math
Q^3 = Q^2\,Q =
\begin{bmatrix} F_3 & F_2 \\ F_2 & F_1 \end{bmatrix}
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix}
F_3F_2 + F_2F_1 & F_3F_1 + F_2F_0 \\
F_2F_2 + F_1F_1 & F_2F_1 + F_1F_0
\end{bmatrix}
```

Substituting the values:

```math
Q^3 =
\begin{bmatrix}
2\cdot1 + 1\cdot1 & 2\cdot1 + 1\cdot0 \\
1\cdot1 + 1\cdot1 & 1\cdot1 + 1\cdot0
\end{bmatrix}
=
\begin{bmatrix} 3 & 2 \\ 2 & 1 \end{bmatrix}
=
\begin{bmatrix} F_4 & F_3 \\ F_3 & F_2 \end{bmatrix}
```

The formula with $n = 3$ gives $\begin{bmatrix} F_{4} & F_{3} \\ F_{3} & F_{2} \end{bmatrix}$. ✓

## n = 4

```math
Q^4 = Q^3\,Q =
\begin{bmatrix} F_4 & F_3 \\ F_3 & F_2 \end{bmatrix}
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix}
F_4F_2 + F_3F_1 & F_4F_1 + F_3F_0 \\
F_3F_2 + F_2F_1 & F_3F_1 + F_2F_0
\end{bmatrix}
```

Substituting the values:

```math
Q^4 =
\begin{bmatrix}
3\cdot1 + 2\cdot1 & 3\cdot1 + 2\cdot0 \\
2\cdot1 + 1\cdot1 & 2\cdot1 + 1\cdot0
\end{bmatrix}
=
\begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix}
=
\begin{bmatrix} F_5 & F_4 \\ F_4 & F_3 \end{bmatrix}
```

The formula with $n = 4$ gives $\begin{bmatrix} F_{5} & F_{4} \\ F_{4} & F_{3} \end{bmatrix}$. ✓

## Conclusion

For $n = 1, 2, 3, 4$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

The entry in position (2,2) is $F_{n-1}$, not $F_0$ as printed in the 11th edition
(for example, $Q^2$ has $1 = F_1$ there).
