# Matrice de la suite de Fibonacci

Ce projet étudie un résultat classique d'algèbre linéaire élémentaire : les puissances d'une matrice $Q$ de taille $2 \times 2$ engendrent les nombres de Fibonacci. Il contient :

- l'énoncé de l'identité,
- des calculs à la main pour $n = 1, 2, 3, 4$, à titre de vérification,
- une analyse de la méthode utilisée dans les calculs,
- une démonstration de l'identité pour tout $n \geq 1$ par récurrence.

## La suite de Fibonacci

La suite de Fibonacci est

```math
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \ldots
```

et ses termes sont notés $F_0, F_1, F_2, \ldots, F_n, \ldots$

À partir des termes initiaux $F_0 = 0$ et $F_1 = 1$, chaque terme est la somme des deux précédents, c'est-à-dire

```math
F_n = F_{n-1} + F_{n-2}, \quad n \geq 2
```

## La matrice Q et l'identité

Soit

```math
Q =
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
```

Alors, pour tout $n \geq 1$ :

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

## Vérification : n = 1, 2, 3, 4

Valeurs utilisées :

```math
F_0 = 0, \quad F_1 = 1, \quad F_2 = 1, \quad F_3 = 2, \quad F_4 = 3, \quad F_5 = 5
```

### n = 1

```math
Q^1 = Q = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

C'est exactement la formule pour $n = 1$. ✓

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

## Analyse

Une étape essentielle de ces calculs consiste à obtenir chaque puissance à partir de la précédente, plutôt que de repartir de zéro :

```math
Q^n = Q^{n-1}\,Q
```

Comme $Q^{n-1}$ est déjà connue, chaque nouvelle puissance ne demande qu'une seule multiplication $2 \times 2$ par $Q$, ce qui allège beaucoup les calculs à la main. La démonstration par récurrence repose sur la même idée : on suppose la formule vraie pour $Q^n$ et on multiplie par $Q$ pour obtenir $Q^{n+1}$.

Vérifier quelques cas ne constitue pas une démonstration. Pour prouver que l'identité est vraie pour **tout** $n \geq 1$, on raisonne par récurrence.

## Démonstration par récurrence

### Qu'est-ce qu'une démonstration par récurrence ?

Pour démontrer une propriété $P(n)$ pour tout entier $n \geq 1$ :

1. **Initialisation :** on montre que $P(1)$ est vraie.
2. **Hérédité :** on suppose, comme hypothèse, que $P(n)$ est vraie pour un certain $n \geq 1$, et on en déduit que $P(n+1)$ est vraie aussi.

Ensemble, ces deux étapes montrent que $P(1)$ est vraie, donc $P(2)$ aussi, donc $P(3)$, et ainsi de suite pour tout $n$.

### La démonstration

**Initialisation ($n = 1$).** Comme vu dans la vérification ci-dessus :

```math
Q^1 = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

**Hypothèse de récurrence.** Supposons que, pour un certain $n \geq 1$ :

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

**Hérédité.** En utilisant $Q^{n+1} = Q^n\,Q$ et l'hypothèse :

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

À la dernière étape, on utilise la définition même de chaque terme de la suite de Fibonacci, $F_k = F_{k-1} + F_{k-2}$ :

```math
F_{n+1} + F_n = F_{n+2}, \qquad F_n + F_{n-1} = F_{n+1}
```

Par conséquent :

```math
Q^{n+1} = \begin{bmatrix} F_{n+2} & F_{n+1} \\ F_{n+1} & F_n \end{bmatrix}
```

ce qui est la formule pour $n + 1$. Par récurrence, l'identité est vraie pour tout $n \geq 1$. ∎

## Sources et remerciements

- Howard Anton et Chris Rorres, *Elementary Linear Algebra*, utilisé comme ouvrage de référence en algèbre linéaire.
- J'ai utilisé l'IA pour améliorer le style et la formulation de ce projet, ainsi que pour réaliser les traductions : Claude Opus 5.5 (effort moyen).
