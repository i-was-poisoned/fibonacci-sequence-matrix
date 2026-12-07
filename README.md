# fibonacci-sequence-matrix

We know that

```math
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \ldots
```

are the terms of the Fibonacci sequence, denoted by $F_0, F_1, F_2, \ldots, F_n, \ldots$

After the initial terms $F_0 = 0$ and $F_1 = 1$, each term is the sum of the previous two, that is

```math
F_n = F_{n-1} + F_{n-2}, \quad n \geq 2
```

Now, if

```math
Q =
\begin{bmatrix}
F_2 & F_1 \\
F_1 & F_0
\end{bmatrix}
=
\begin{bmatrix}
1 & 1 \\
1 & 0
\end{bmatrix}
```

then

```math
Q^n =
\begin{bmatrix}
F_{n+1} & F_n \\
F_n & F_{n-1}
\end{bmatrix}
```

## Sources and Acknowledgements

- Howard Anton and Chris Rorres, *Elementary Linear Algebra*, used as a linear algebra reference.
