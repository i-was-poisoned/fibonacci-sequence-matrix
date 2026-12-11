# Matriz de la sucesión de Fibonacci

Este proyecto estudia un resultado clásico del álgebra lineal elemental: las potencias de una matriz $Q$ de $2 \times 2$ generan los números de Fibonacci. Contiene:

- el enunciado de la identidad,
- cálculos a mano para $n = 1, 2, 3, 4$ como evidencia,
- un análisis del método utilizado en los cálculos,
- una demostración de la identidad para todo $n \geq 1$ por inducción.

## La sucesión de Fibonacci

La sucesión de Fibonacci es

```math
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \ldots
```

y sus términos se denotan por $F_0, F_1, F_2, \ldots, F_n, \ldots$

A partir de los términos iniciales $F_0 = 0$ y $F_1 = 1$, cada término es la suma de los dos anteriores, es decir,

```math
F_n = F_{n-1} + F_{n-2}, \quad n \geq 2
```

## La matriz Q y la identidad

Sea

```math
Q =
\begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
=
\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}
```

Entonces, para todo $n \geq 1$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

## Evidencia: n = 1, 2, 3, 4

Valores utilizados:

```math
F_0 = 0, \quad F_1 = 1, \quad F_2 = 1, \quad F_3 = 2, \quad F_4 = 3, \quad F_5 = 5
```

### n = 1

```math
Q^1 = Q = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

Es exactamente la fórmula con $n = 1$. ✓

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

## Análisis

Un paso fundamental en estos cálculos es obtener cada potencia a partir de la anterior, en lugar de empezar desde cero:

```math
Q^n = Q^{n-1}\,Q
```

Como $Q^{n-1}$ ya es conocida, cada nueva potencia requiere una sola multiplicación de $2 \times 2$ por $Q$, lo que simplifica mucho los cálculos a mano. La demostración por inducción se basa en la misma idea: se supone la fórmula para $Q^n$ y se multiplica por $Q$ para obtener $Q^{n+1}$.

Comprobar algunos casos es evidencia, no una demostración. Para probar que la identidad se cumple para **todo** $n \geq 1$, se utiliza la inducción.

## Demostración por inducción

### Qué es una demostración por inducción

Para demostrar una propiedad $P(n)$ para todo entero $n \geq 1$:

1. **Caso base:** se demuestra que $P(1)$ es verdadera.
2. **Paso inductivo:** se supone, como hipótesis, que $P(n)$ es verdadera para algún $n \geq 1$, y a partir de ello se demuestra que $P(n+1)$ también lo es.

Juntos, estos dos pasos implican que $P(1)$ es verdadera, luego $P(2)$ también, luego $P(3)$, y así sucesivamente para todo $n$.

### La demostración

**Caso base ($n = 1$).** Como se mostró en la evidencia anterior:

```math
Q^1 = \begin{bmatrix} F_2 & F_1 \\ F_1 & F_0 \end{bmatrix}
```

**Hipótesis de inducción.** Supongamos que, para algún $n \geq 1$:

```math
Q^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}
```

**Paso inductivo.** Usando $Q^{n+1} = Q^n\,Q$ y la hipótesis:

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

En el último paso se utiliza la propia definición de cada término de la sucesión de Fibonacci, $F_k = F_{k-1} + F_{k-2}$:

```math
F_{n+1} + F_n = F_{n+2}, \qquad F_n + F_{n-1} = F_{n+1}
```

Por lo tanto:

```math
Q^{n+1} = \begin{bmatrix} F_{n+2} & F_{n+1} \\ F_{n+1} & F_n \end{bmatrix}
```

que es la fórmula para $n + 1$. Por inducción, la identidad se cumple para todo $n \geq 1$. ∎

## Fuentes y agradecimientos

- Howard Anton y Chris Rorres, *Elementary Linear Algebra*, utilizado como referencia de álgebra lineal.
- Utilicé IA para mejorar el estilo y la redacción de este proyecto y para elaborar las traducciones: Claude Opus 5.5 (esfuerzo medio).
