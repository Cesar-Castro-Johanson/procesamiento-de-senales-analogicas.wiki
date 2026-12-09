# Cap. 10 · 1. Respuesta al impulso y respuesta de estado cero

← [Índice del Cap. 10](C10-Indice) | [Siguiente: Estabilidad BIBO →](C10-2-Estabilidad-BIBO)

## Idea central

En el [Capítulo 9](C09-3-El-impulso) vimos que la respuesta de estado cero de un sistema LTI es

> $$y(t) = h(t) \ast f(t)$$
>
> donde $h(t)$ es la **respuesta al impulso**, es decir, la salida cuando la entrada es $\delta(t)$.

```mermaid
flowchart LR
    A["f(t) ↔ F(ω)"] --> B["Sistema LTI<br/>h(t) ↔ H(ω)"] --> C["y(t) = h(t) ∗ f(t)<br/>Y(ω) = H(ω)·F(ω)"]
```

Este capítulo muestra que la fórmula de convolución es **más general** que $Y = HF$: vale aunque $H(\omega)$ no exista. Además, con $h(t)$ se responden dos preguntas clave sobre un sistema: ¿es **estable**? ¿es **causal**?

## ¿Cómo se mide h(t) en el laboratorio?

**Método 1: pulsos cada vez más angostos.** Como $\delta = \lim p_\epsilon$ (pulsos de área 1 y ancho $\epsilon$), se aplican pulsos $p_\epsilon(t)$ cada vez más angostos y altos, y se observa en el osciloscopio $p_\epsilon \ast h$. Cuando la salida deja de cambiar, eso es $h(t)$.

**Método 2: derivar la respuesta al escalón.** Se aplica un escalón $u(t)$ y se mide la **respuesta al escalón** $g(t) = h(t) \ast u(t)$. Por la propiedad de la derivada de la convolución:

> $$\frac{dg}{dt} = h(t) \ast \frac{du}{dt} = h(t) \ast \delta(t) = h(t)$$

![Dos métodos para medir h(t)](Capitulo-10/images/fig01_medir_h.svg)

> **Ejemplo 1.** En el laboratorio se mide la respuesta al escalón $g(t) = (1 - e^{-2t})u(t)$.
>
> $$h(t) = \frac{dg}{dt} = 2e^{-2t}u(t) + (1 - e^{-2t})\delta(t) = 2e^{-2t}u(t)$$
>
> El término con $\delta$ se anula porque $1 - e^{0} = 0$ (propiedad de muestreo). Como $h$ no contiene impulsos, el método 1 también funciona: las salidas convergen a $h$, como en la figura. Su respuesta en frecuencia es $H(\omega) = \dfrac{2}{2 + j\omega}$: un pasabajos.

> **Ejemplo 2 (cuando el método 1 falla).** La respuesta al escalón medida es $g(t) = 2e^{-3t}u(t)$: salta a 2 y decae.
>
> $$h(t) = \frac{dg}{dt} = -6e^{-3t}u(t) + 2e^{-3t}\delta(t) = 2\,\delta(t) - 6e^{-3t}u(t)$$
>
> $h$ contiene un **impulso**. Con el método 1, la salida incluye el término $2p_\epsilon(t)$, que se hace cada vez más alto y angosto y nunca converge. El método 2 sí funciona. Además, $H(\omega) = 2 - \dfrac{6}{3 + j\omega} = \dfrac{j2\omega}{3 + j\omega}$: un pasaaltos, que deja pasar los cambios bruscos (de ahí el impulso).

> **Ejemplo 3 (usar la invariancia en el tiempo).** Un sistema LTI responde a la entrada $2u(t + 1)$ con $4\big(1 - e^{-(t+1)}\big)u(t + 1)$. ¿Qué responde a $f(t) = u(t) - u(t - 2)$?
>
> - Por invariancia, la respuesta a $2u(t)$ es $4(1 - e^{-t})u(t)$; por linealidad, $g(t) = 2(1 - e^{-t})u(t)$.
> - Por lo tanto, $h(t) = g'(t) = 2e^{-t}u(t)$.
> - Y $y(t) = g(t) - g(t - 2) = 2(1 - e^{-t})u(t) - 2\big(1 - e^{-(t - 2)}\big)u(t - 2)$.

## La convolución vale siempre (aunque no exista H(ω))

La fórmula $y = h \ast f$ se puede deducir **solo** en el dominio del tiempo, sin Fourier:

| Paso | Entrada → salida | Propiedad usada |
|---|---|---|
| 1 | $\delta(t) \rightarrow h(t)$ | definición de $h$ |
| 2 | $\delta(t - \tau) \rightarrow h(t - \tau)$ | invariancia en el tiempo |
| 3 | $\int f(\tau)\delta(t - \tau)d\tau \rightarrow \int f(\tau)h(t - \tau)d\tau$ | linealidad (superposición) |
| 4 | $f(t) \rightarrow f(t) \ast h(t)$ | $f \ast \delta = f$ |

Por eso $y = h \ast f$ es válida para **todo** sistema LTI, siempre que la integral converja, incluso si la transformada de $h$ no existe.

> **Ejemplo 4.** Un sistema LTI tiene $h(t) = e^{0{,}5t}u(t)$, que crece sin límite y no tiene transformada de Fourier. Con la entrada $f(t) = u(t)$:
>
> $$y(t) = h \ast u = \int_0^t e^{0{,}5\tau}d\tau = 2\left(e^{0{,}5t} - 1\right)u(t)$$
>
> Con Fourier no se podría calcular. Nota que la salida crece sin límite aunque la entrada esté acotada; esto lleva a la [estabilidad BIBO](C10-2-Estabilidad-BIBO).

## ¿Es LTI? Cómo reconocerlo

Un sistema es LTI (en estado cero) si y solo si su salida se puede escribir como $y = h \ast f$ con un $h$ que **no depende** de la entrada. Si no, falla la linealidad, la invariancia en el tiempo o ambas.

| Sistema | ¿Lineal? | ¿Invariante? | Comentario |
|---|---|---|---|
| $y = 3f(t - 2)$ | sí | sí | LTI: $h = 3\delta(t - 2)$ |
| $y = \int_{-\infty}^{t}f(\tau)d\tau$ | sí | sí | LTI: $h = u(t)$ (integrador) |
| $y = f(t) + 1$ | **no** | sí | con entrada cero sale 1 ≠ 0 |
| $y = t\,f(t)$ | sí | **no** | retrasar $f$ no retrasa igual la salida |
| $y = \lvert f(t - 1)\rvert$ | **no** | sí | no hay superposición: $\lvert f_1 + f_2\rvert \neq \lvert f_1\rvert + \lvert f_2\rvert$ en general |

**Prueba de invariancia:** se aplica $f_1(t) = f(t - t_o)$ y se compara $y_1(t)$ con $y(t - t_o)$.

- Para $y = t\,f(t)$: $y_1 = t\,f(t - t_o)$, pero $y(t - t_o) = (t - t_o)f(t - t_o)$. Son distintas, así que el sistema **varía** en el tiempo.

> **Ejemplo 5 (con observaciones).** Un sistema responde a cierta entrada $f(t)$ con $2\Delta(t)$, y a $f(t - 3)$ con $\Delta(t - 3)$. **No** es invariante: si lo fuera, la segunda salida sería $2\Delta(t - 3)$. Por lo tanto, no es LTI. Con solo dos observaciones no se puede saber si es lineal.

## De h(t) a H(ω)

Con $f = e^{j\omega t}$ en la convolución:

$$y(t) = \int h(\tau)e^{j\omega(t - \tau)}d\tau = e^{j\omega t}\int h(\tau)e^{-j\omega\tau}d\tau = H(\omega)\,e^{j\omega t}, \qquad H(\omega) = \int_{-\infty}^{\infty}h(\tau)e^{-j\omega\tau}d\tau$$

La respuesta en frecuencia es la **transformada de Fourier de** $h(t)$. Existe si esa integral converge:

- $h = 3e^{-4t}u(t)$: $H(\omega) = \dfrac{3}{4 + j\omega}$ ✔.
- $h = t\,u(t)$ o $h = \cos(2t)u(t)$: la integral no converge y $H(\omega)$ no existe. Para estos sistemas se usa la **transformada de Laplace** (Capítulo 11).

---

← [Índice del Cap. 10](C10-Indice) | [Siguiente: Estabilidad BIBO →](C10-2-Estabilidad-BIBO)
