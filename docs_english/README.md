# Fibonacci Sequence Matrix

This project studies a classic result from elementary linear algebra: the powers of a $2 \times 2$ matrix $Q$ produce the Fibonacci numbers. It contains:

- the statement of the identity,
- hand calculations for $n = 1, 2, 3, 4$ as evidence,
- an analysis of the method used in the calculations,
- a proof of the identity for every $n \geq 1$ by induction.

## The Fibonacci Sequence

The Fibonacci sequence is

```math
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \ldots
```

and its terms are denoted by $F_0, F_1, F_2, \ldots, F_n, \ldots$

After the initial terms $F_0 = 0$ and $F_1 = 1$, each term is the sum of the previous two, that is

```math
F_n = F_{n-1} + F_{n-2}, \quad n \geq 2
```

## The Matrix Q and the Identity

Let

```math
Q =
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
```

Then, for every $n \geq 1$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

## Evidence: n = 1, 2, 3, 4

Values used:

```math
F_0 = 0, \quad F_1 = 1, \quad F_2 = 1, \quad F_3 = 2, \quad F_4 = 3, \quad F_5 = 5
```

### n = 1

```math
Q^1 = Q = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

This is exactly the formula with $n = 1$. ✓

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

```math
=
\begin{bmatrix}
1\cdot1 + 1\cdot1 & 1\cdot1 + 1\cdot0 \\
1\cdot1 + 0\cdot1 & 1\cdot1 + 0\cdot0
\end{bmatrix}
=
\begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}
=
\begin{bmatrix} F_3 & F_2 \\ F_2 & F_1 \end{bmatrix}
\quad ✓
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

```math
=
\begin{bmatrix}
2\cdot1 + 1\cdot1 & 2\cdot1 + 1\cdot0 \\
1\cdot1 + 1\cdot1 & 1\cdot1 + 1\cdot0
\end{bmatrix}
=
\begin{bmatrix} 3 & 2 \\ 2 & 1 \end{bmatrix}
=
\begin{bmatrix} F_4 & F_3 \\ F_3 & F_2 \end{bmatrix}
\quad ✓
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

```math
=
\begin{bmatrix}
3\cdot1 + 2\cdot1 & 3\cdot1 + 2\cdot0 \\
2\cdot1 + 1\cdot1 & 2\cdot1 + 1\cdot0
\end{bmatrix}
=
\begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix}
=
\begin{bmatrix} F_5 & F_4 \\ F_4 & F_3 \end{bmatrix}
\quad ✓
```

## Analysis

A crucial step in these calculations is to compute each power from the previous one rather than from scratch:

```math
Q^n = Q^{n-1}\,Q
```

Since $Q^{n-1}$ is already known, each new power takes a single $2 \times 2$ multiplication by $Q$, which keeps the manual calculations short. The proof by induction uses the same idea: it assumes the formula for $Q^n$ and multiplies by $Q$ to obtain $Q^{n+1}$.

Checking a few cases is evidence, not a proof. To show that the identity holds for **every** $n \geq 1$, we use induction.

## Proof by Induction

### What a proof by induction is

To prove a statement $P(n)$ for every integer $n \geq 1$:

1. **Base case:** show that $P(1)$ is true.
2. **Inductive step:** assume, as a hypothesis, that $P(n)$ is true for some $n \geq 1$, and use that assumption to show that $P(n+1)$ is also true.

Together, these mean $P(1)$ is true, so $P(2)$ is true, so $P(3)$ is true, and so on for every $n$.

### The proof

**Base case ($n = 1$).** As shown in the evidence above:

```math
Q^1 = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

**Induction hypothesis.** Assume that for some $n \geq 1$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

**Inductive step.** Using $Q^{n+1} = Q^n\,Q$ and the hypothesis:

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
Q^{n+1} = \begin{bmatrix} F_{n+2} & F_{n+1} \\ F_{n+1} & F_n \end{bmatrix}
```

which is the formula for $n + 1$. By induction, the identity holds for every $n \geq 1$. ∎

## Sources and Acknowledgements

- Howard Anton and Chris Rorres, *Elementary Linear Algebra*, used as a linear algebra reference.
- I used AI to improve the writing style and wording of this project and to produce the translations: Claude Opus 5.5 (medium effort).
