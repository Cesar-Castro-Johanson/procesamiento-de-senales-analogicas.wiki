# Cap. 9 · 1. Convolución

← [Índice del Cap. 9](C09-Indice) | [Siguiente: Convolución gráfica →](C09-2-Convolucion-grafica)

## Una mirada en el dominio del tiempo

Desde el Capítulo 5 describimos los sistemas LTI **en frecuencia**: cada cosinusoide de la entrada se escala con $\lvert H(\omega)\rvert$ y se desfasa con $\angle H(\omega)$. Este capítulo presenta la descripción equivalente **en el tiempo**: la salida es un **promedio ponderado** de los valores presentes y pasados de la entrada.

![Un pasabajos como promedio ponderado](Capitulo-09/images/fig01_promedio_ponderado.svg)

La salida del pasabajos $H(\omega) = \frac{1}{1 + j\omega}$ es una versión "planchada" de la entrada. Cada valor de $y(t)$ es un promedio de la entrada reciente, con pesos dados por una función $h(t)$: la **respuesta al impulso** del sistema, que es la transformada inversa de $H(\omega)$.

## Definición

La **convolución** de $h(t)$ y $f(t)$ es

> $$y(t) = h(t) \ast f(t) \equiv \int_{-\infty}^{\infty} h(\tau)\,f(t - \tau)\,d\tau$$

**Interpretación.** Por ejemplo, en $t = 2$:

$$y(2) = \int_{-\infty}^{\infty}h(\tau)f(2 - \tau)\,d\tau$$

Es una suma ponderada de los valores de $f$: $f(2)$ con peso $h(0)$, $f(1)$ con peso $h(1)$, $f(0)$ con peso $h(2)$, etc. Los valores $\tau > 0$ corresponden al **pasado** de la entrada y los $\tau < 0$ al **futuro**.

## La propiedad clave: convolución en el tiempo ↔ producto en frecuencia

> $$h(t) \ast f(t) \;\leftrightarrow\; H(\omega)F(\omega) \qquad\qquad f(t)\,g(t) \;\leftrightarrow\; \frac{1}{2\pi}F(\omega) \ast G(\omega)$$

**Demostración** (de la primera): se transforma la integral, se intercambia el orden de integración y se usa el desplazamiento en el tiempo:

$$\int\left[\int h(\tau)f(t - \tau)d\tau\right]e^{-j\omega t}dt = \int h(\tau)\Big[F(\omega)e^{-j\omega\tau}\Big]d\tau = F(\omega)H(\omega)$$

**Consecuencia:** como $Y(\omega) = H(\omega)F(\omega)$ ([Capítulo 7](C07-5-Respuesta-LTI-a-senales-de-energia)), la respuesta de estado cero de un sistema LTI es

> $$y(t) = h(t) \ast f(t), \qquad h(t) \leftrightarrow H(\omega)$$

Ahora hay **dos caminos** para obtener la salida:

```mermaid
flowchart LR
    F["f(t)"] -->|"transformar"| FW["F(ω)"]
    FW -->|"× H(ω)"| YW["Y(ω)"]
    YW -->|"antitransformar"| Y["y(t)"]
    F -->|"convolución con h(t)"| Y
```

## Propiedades de la convolución

| Propiedad | Enunciado |
|---|---|
| Conmutativa | $h \ast f = f \ast h$ |
| Distributiva | $f \ast (g + h) = f \ast g + f \ast h$ |
| Asociativa | $f \ast (g \ast h) = (f \ast g) \ast h$ |
| Desplazamiento | si $h \ast f = y$, entonces $h(t - t_o) \ast f(t) = h(t) \ast f(t - t_o) = y(t - t_o)$ |
| Derivada | si $h \ast f = y$, entonces $\frac{dh}{dt} \ast f = h \ast \frac{df}{dt} = \frac{dy}{dt}$ |
| Inversión | si $h \ast f = y$, entonces $h(-t) \ast f(-t) = y(-t)$ |
| Inicio | si $h$ empieza en $t_{sh}$ y $f$ en $t_{sf}$, $y$ empieza en $t_{sh} + t_{sf}$ |
| Fin | si $h$ termina en $t_{eh}$ y $f$ en $t_{ef}$, $y$ termina en $t_{eh} + t_{ef}$ |
| Ancho | $T_y = T_h + T_f$ (si ambas tienen ancho finito) |

Las tres primeras se demuestran fácilmente con la propiedad de Fourier: por ejemplo, $H(\omega)F(\omega) = F(\omega)H(\omega)$ implica que la convolución es conmutativa.

## Convoluciones frecuentes

| # | Convolución |
|---|---|
| 1 | $h(t) \ast u(t) = \int_{-\infty}^{t}h(\tau)\,d\tau$ (para cualquier $h$) |
| 2 | $\mathrm{rect}\left(\frac{t}{T}\right) \ast \mathrm{rect}\left(\frac{t}{T}\right) = T\,\Delta\left(\frac{t}{2T}\right)$ |
| 3 | $u(t) \ast u(t) = t\,u(t)$ (una rampa) |
| 4 | $h(t) \ast \delta(t) = h(t)$ (ver [página 3](C09-3-El-impulso)) |
| 5 | $h(t) \ast \delta(t - t_o) = h(t - t_o)$ |

La fila 1 se obtiene porque $u(t - \tau) = 1$ para $\tau < t$ y 0 para $\tau > t$, así que la integral se corta en $\tau = t$.

## Ejemplos

> **Ejemplo 1 (la carga de un capacitor).** La respuesta al impulso de un circuito RC pasabajos es $h(t) = \frac{1}{RC}e^{-t/RC}u(t)$. Con una entrada escalón, por la fila 1:
>
> $$y(t) = h(t) \ast u(t) = \int_0^t\frac{1}{RC}e^{-\tau/RC}d\tau = \left(1 - e^{-t/RC}\right)u(t)$$
>
> Es la conocida curva de carga del capacitor. Con $RC = 0{,}5$ ms, en $t = 1$ ms vale $1 - e^{-2} = 0{,}865$.

> **Ejemplo 2 (fila 1 con un pulso).** $2\,\mathrm{rect}(t) \ast u(t) = \int_{-\infty}^{t}2\,\mathrm{rect}(\tau)\,d\tau$:
>
> - $0$ para $t < -\frac12$;
> - $2\left(t + \frac12\right)$ para $-\frac12 < t < \frac12$;
> - $2$ para $t > \frac12$.
>
> Es el área acumulada del pulso: una rampa que sube de 0 a 2.

> **Ejemplo 3 (inicio y ancho sin calcular la integral).** Sea $c(t) = \mathrm{rect}\left(\frac{t - 2}{3}\right) \ast \Delta\left(\frac{t - 1}{2}\right)$.
>
> - El rectángulo tiene ancho 3 y va de $0{,}5$ a $3{,}5$.
> - El triángulo tiene base 2 y va de 0 a 2.
>
> Entonces $c(t)$ empieza en $0{,}5 + 0 = 0{,}5$, termina en $3{,}5 + 2 = 5{,}5$ y tiene ancho $3 + 2 = 5$ ✔.

> **Ejemplo 4 (usar propiedades en lugar de integrales).** Si $f(t) \ast g(t) = \Delta(t/2)$, ¿cuánto vale $c(t) = f(t) \ast \big(3g(t) - g(t - 4)\big)$?
>
> Por distributividad y desplazamiento:
>
> $$c(t) = 3\,f \ast g - f \ast g(t - 4) = 3\Delta\left(\frac{t}{2}\right) - \Delta\left(\frac{t - 4}{2}\right)$$

> **Ejemplo 5 (convolución y transformada).** La fila 2 con $T = 1$ dice que $\mathrm{rect}(t) \ast \mathrm{rect}(t) = \Delta(t/2)$. Transformando ambos lados:
>
> $$\mathrm{sinc}^2(\omega/2) \leftrightarrow \Delta(t/2)$$
>
> Es exactamente el par del triángulo del [Capítulo 7](C07-2-Pares-de-transformadas) con $\tau = 2$. La convolución da una forma rápida de obtener pares nuevos.

---

← [Índice del Cap. 9](C09-Indice) | [Siguiente: Convolución gráfica →](C09-2-Convolucion-grafica)
