# Evidence and Proof: Powers of the Fibonacci Matrix Q

This document shows that

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}, \quad n \geq 1
```

First the identity is checked by hand for $n = 1, 2, 3, 4$ (evidence), and then it is proved for every $n \geq 1$ by induction.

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

## Evidence

### n = 1

```math
Q^1 = Q = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

The formula with $n = 1$ gives the same matrix:

```math
\begin{bmatrix} F_{2} & F_{1} \\ F_{1} & F_{0} \end{bmatrix} \quad ✓
```

### n = 2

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

The formula with $n = 2$ gives:

```math
\begin{bmatrix} F_{3} & F_{2} \\ F_{2} & F_{1} \end{bmatrix} \quad ✓
```

### n = 3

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

The formula with $n = 3$ gives:

```math
\begin{bmatrix} F_{4} & F_{3} \\ F_{3} & F_{2} \end{bmatrix} \quad ✓
```

### n = 4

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

The formula with $n = 4$ gives:

```math
\begin{bmatrix} F_{5} & F_{4} \\ F_{4} & F_{3} \end{bmatrix} \quad ✓
```

## Analysis

A crucial step in the calculations above is to compute each power from the previous one rather than from scratch:

```math
Q^n = Q^{n-1}\,Q
```

Since $Q^{n-1}$ is already known, each new power takes a single $2 \times 2$ multiplication by $Q$, which keeps the manual calculations short. The same idea is the core of the proof by induction below: we assume the formula for $Q^n$ and multiply by $Q$ to obtain $Q^{n+1}$.

The evidence shows the pattern holds for $n = 1, 2, 3, 4$, but checking finitely many cases is not a proof. To show it holds for **every** $n \geq 1$, we use induction.

## Proof by Induction

**Base case ($n = 1$).** As shown in the evidence above:

```math
Q^1 = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

which is the formula with $n = 1$. The cases $n = 2, 3, 4$ were also checked above.

**Induction hypothesis.** Assume that for some $n \geq 1$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

**Inductive step.** We want to show that

```math
Q^{n+1} = \begin{bmatrix} F_{n+2} & F_{n+1} \\ F_{n+1} & F_n \end{bmatrix}
```

Using $Q^{n+1} = Q^n\,Q$ and the hypothesis:

```math
Q^{n+1} = Q^n\,Q =
\begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
=
\begin{bmatrix}
F_{n+1} + F_n & F_{n+1} \\
F_n + F_{n-1} & F_n
\end{bmatrix}
```

In the last step we use the very definition of each term of the Fibonacci sequence, $F_k = F_{k-1} + F_{k-2}$:

```math
F_{n+1} + F_n = F_{n+2}, \qquad F_n + F_{n-1} = F_{n+1}
```

Therefore:

```math
Q^{n+1} =
\begin{bmatrix} F_{n+2} & F_{n+1} \\ F_{n+1} & F_n \end{bmatrix}
```

which is the formula for $n + 1$.

**Conclusion.** By induction, for every $n \geq 1$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

∎
