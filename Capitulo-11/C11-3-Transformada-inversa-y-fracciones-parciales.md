# Cap. 11 · 3. Transformada inversa y fracciones parciales

← [Anterior: Propiedades](C11-2-Propiedades-de-Laplace) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Análisis de circuitos en el dominio s →](C11-4-Analisis-de-circuitos-en-s)

## La idea

Cada transformada $\hat H(s)$ corresponde a **una única** señal causal $h(t)$, su **transformada inversa**. Existe una fórmula integral en el plano complejo, pero casi nunca se usa: en circuitos, las transformadas son **funciones racionales**,

$$\hat H(s) = \frac{B(s)}{P(s)} = \frac{B(s)}{(s - p_1)(s - p_2)\cdots(s - p_n)}$$

y se invierten así:

1. Si hace falta, se convierte en **propia**: grado de $B$ < grado de $P$.
2. Se escribe como suma de términos simples, $\frac{K}{s - p}$ y $\frac{K}{(s - p)^2}$, …: la **expansión en fracciones parciales** (PFE).
3. Se lee cada término en la tabla.

| Tipo de polos | $\hat H(s)$ | PFE | $h(t)$ |
|---|---|---|---|
| Reales distintos | $\frac{s + 5}{(s + 1)(s + 3)}$ | $\frac{2}{s + 1} - \frac{1}{s + 3}$ | $(2e^{-t} - e^{-3t})u(t)$ |
| Repetido | $\frac{s + 3}{(s + 2)^2}$ | $\frac{1}{(s + 2)^2} + \frac{1}{s + 2}$ | $(t + 1)e^{-2t}u(t)$ |
| Complejos conjugados | $\frac{2s}{s^2 + 9}$ | $\frac{1}{s + j3} + \frac{1}{s - j3}$ | $2\cos(3t)u(t)$ |
| Mixtos | $\frac{2s + 4}{s^2(s + 4)}$ | $\frac{1}{s^2} + \frac{1/4}{s} - \frac{1/4}{s + 4}$ | $\left(t + \frac14 - \frac14e^{-4t}\right)u(t)$ |

## Polos distintos: el método de "tapar" (cover-up)

Para $\dfrac{B(s)}{(s - p_1)\cdots(s - p_n)} = \dfrac{K_1}{s - p_1} + \cdots + \dfrac{K_n}{s - p_n}$, cada coeficiente es

> $$K_i = \left.(s - p_i)\hat H(s)\right\rvert_{s = p_i}$$
>
> En la práctica: se **tapa** con el pulgar el factor $(s - p_i)$ del denominador y se evalúa el resto en $s = p_i$.

> **Ejemplo 1.** $\hat H(s) = \dfrac{s + 5}{(s + 1)(s + 3)}$.
>
> - $K_1$: tapando $(s + 1)$ y evaluando en $s = -1$: $\dfrac{-1 + 5}{-1 + 3} = 2$.
> - $K_2$: tapando $(s + 3)$ y evaluando en $s = -3$: $\dfrac{-3 + 5}{-3 + 1} = -1$.
>
> $$h(t) = \left(2e^{-t} - e^{-3t}\right)u(t)$$

> **Ejemplo 2 (polos complejos con cover-up).** $\hat H(s) = \dfrac{2s}{s^2 + 9} = \dfrac{2s}{(s + j3)(s - j3)}$.
>
> - En $s = -j3$: $K_1 = \dfrac{2(-j3)}{-j3 - j3} = 1$.
> - En $s = j3$: $K_2 = \dfrac{2(j3)}{j3 + j3} = 1$.
>
> $$h(t) = \left(e^{-j3t} + e^{j3t}\right)u(t) = 2\cos(3t)u(t)$$
>
> Para polos complejos, los coeficientes salen **conjugados** entre sí, y la suma siempre es real.

> **Ejemplo 3 (completar el cuadrado: más rápido).** $\hat H(s) = \dfrac{s + 3}{s^2 + 4s + 13}$. Como $s^2 + 4s + 13 = (s + 2)^2 + 9$:
>
> $$\hat H(s) = \frac{(s + 2) + 1}{(s + 2)^2 + 3^2} = \frac{s + 2}{(s + 2)^2 + 3^2} + \frac13\cdot\frac{3}{(s + 2)^2 + 3^2}$$
>
> Con los pares 6 y 12 de la tabla ($\alpha = 2$, $\omega_d = 3$):
>
> $$h(t) = e^{-2t}\left[\cos(3t) + \frac13\sin(3t)\right]u(t)$$

## Polos repetidos

Un polo de multiplicidad $r$ necesita $r$ términos: $\frac{K_1}{(s - p)^r} + \frac{K_2}{(s - p)^{r - 1}} + \cdots + \frac{K_r}{s - p}$.

- El coeficiente de la **potencia más alta** sale con cover-up (tapando todo el factor $(s - p)^r$).
- Los demás se obtienen evaluando la igualdad en valores convenientes de $s$, o con el comportamiento para $s \to \infty$.

> **Ejemplo 4.** $\hat H(s) = \dfrac{s + 3}{(s + 2)^2} = \dfrac{K_1}{(s + 2)^2} + \dfrac{K_2}{s + 2}$.
>
> - Cover-up: $K_1 = (s + 3)\big\rvert_{s = -2} = 1$.
> - Evaluando en $s = 0$: $\frac34 = \frac14 + \frac{K_2}{2}$, así que $K_2 = 1$.
>
> $$h(t) = \left(t\,e^{-2t} + e^{-2t}\right)u(t) = (t + 1)e^{-2t}u(t)$$

> **Ejemplo 5 (mixto).** $\hat H(s) = \dfrac{2s + 4}{s^2(s + 4)} = \dfrac{A}{s^2} + \dfrac{B}{s} + \dfrac{C}{s + 4}$.
>
> - $A$ (tapando $s^2$, en $s = 0$): $\frac{4}{4} = 1$.
> - $C$ (tapando $s + 4$, en $s = -4$): $\frac{-8 + 4}{16} = -\frac14$.
> - $B$: para $s \to \infty$, $s\hat H(s) \to 0$, y en la PFE $s\hat H \to B + C$. Entonces $B = -C = \frac14$.
>
> $$h(t) = \left(t + \frac14 - \frac14e^{-4t}\right)u(t)$$
>
> El polo doble en $s = 0$ produce una **rampa**: el sistema es inestable.

## Funciones impropias

Si el grado del numerador es **mayor o igual** que el del denominador, primero se divide (o se suma y resta) para separar una parte polinómica, que da impulsos y sus derivadas.

> **Ejemplo 6.** $\hat F(s) = \dfrac{s^2 + 4s + 5}{s^2 + 3s + 2}$.
>
> $$\hat F(s) = 1 + \frac{s + 3}{(s + 1)(s + 2)} = 1 + \frac{2}{s + 1} - \frac{1}{s + 2}$$
>
> $$f(t) = \delta(t) + \left(2e^{-t} - e^{-2t}\right)u(t)$$

> **Ejemplo 7.** $\hat G(s) = \dfrac{s^2}{s^2 + 1} = 1 - \dfrac{1}{s^2 + 1}$, así que $g(t) = \delta(t) - \sin(t)\,u(t)$.

> 💡 **Para comprobar con software:** en Python, `sympy.apart(F, s)` da la PFE y `sympy.inverse_laplace_transform(F, s, t)` la transformada inversa. Todas las respuestas de esta página se verificaron así.

---

← [Anterior: Propiedades](C11-2-Propiedades-de-Laplace) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Análisis de circuitos en el dominio s →](C11-4-Analisis-de-circuitos-en-s)
