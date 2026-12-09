# Cap. 10 · 3. Causalidad y sistemas LTIC

← [Anterior: Estabilidad BIBO](C10-2-Estabilidad-BIBO) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Modelos no causales y líneas de retardo →](C10-4-Modelos-no-causales-y-lineas-de-retardo)

## ¿Qué es un sistema causal?

Un sistema es **causal** si su salida depende solo de valores **presentes y pasados** de la entrada, nunca de valores **futuros**. Todo circuito real construido en el laboratorio es causal: un circuito que respondiera antes de recibir la entrada sería tan imposible como un balón que sale volando antes de que lo pateen.

## Criterio de causalidad para sistemas LTI

En $y(t_1) = \int h(\tau)f(t_1 - \tau)\,d\tau$, los valores $\tau < 0$ multiplican a $f(t_1 - \tau)$ con $t_1 - \tau > t_1$, es decir, al **futuro** de la entrada. Para que no intervengan:

> Un sistema LTI es **causal si y solo si** $h(t) = 0$ para $t < 0$.

Una señal que es cero para $t < 0$ se llama **señal causal**: puede ser la respuesta al impulso de un sistema LTI causal, también llamado **sistema LTIC**.

![Señales causales y no causales](Capitulo-10/images/fig04_causales_y_no_causales.svg)

> ⚠️ El criterio $h(t) = 0$ para $t < 0$ se aplica cuando $h$ es una función común. Si $h$ contiene impulsos, conviene mirar directamente de qué valores de la entrada depende la salida.

## Ejemplos con sistemas LTI

> **Ejemplo 1 (retardo).** $y(t) = f(t - 3) = \delta(t - 3) \ast f(t)$, así que $h(t) = \delta(t - 3)$. Es **causal**: la salida es la entrada de hace 3 segundos. En general, $\delta(t - t_o)$ es causal si $t_o \geq 0$ y no causal si $t_o < 0$.

> **Ejemplo 2 (detectarlo con la respuesta al escalón).** Un sistema LTI responde al escalón $u(t)$ con $g(t) = \Delta(t/2)$, un triángulo que va de $t = -1$ a $t = 1$.
>
> ![Sistema no causal: la salida empieza antes que la entrada](Capitulo-10/images/fig05_sistema_no_causal.svg)
>
> - Sin calcular nada: la salida **empieza en $t = -1$**, antes de que la entrada se encienda en $t = 0$. **No es causal.**
> - Formalmente: $h = g' = \mathrm{rect}\left(t + \frac12\right) - \mathrm{rect}\left(t - \frac12\right)$, que es distinta de cero en $-1 < t < 0$. Así, $y(t) = \int_{t}^{t+1}f(\lambda)d\lambda - \int_{t-1}^{t}f(\lambda)d\lambda$ usa la entrada **hasta 1 s en el futuro**.

> **Ejemplo 3 (suma de una parte causal y una no causal).** $h(t) = e^{-t}u(t) + \delta(t + 0{,}5)$. La salida incluye el término $\delta(t + 0{,}5) \ast f = f(t + 0{,}5)$: medio segundo en el futuro. **No es causal**, aunque la otra parte sí lo sea.

> **Ejemplo 4 (filtros ideales).** El pasabajos ideal $h(t) = \mathrm{sinc}(4t)$ y el pasabanda ideal $h(t) = \frac{\Omega}{\pi}\mathrm{sinc}(\Omega t)\cos(\omega_o t)$ (con $\Omega = 2$ y $\omega_o = 12$ rad/s, por ejemplo) son distintos de cero para $t < 0$.
>
> ![Pasabanda ideal: respuesta al impulso no causal](Capitulo-10/images/fig07_pasabanda_ideal_no_causal.svg)
>
> Por eso **ningún filtro ideal se puede construir**, por más ingenioso que sea el diseño. En el Capítulo 12 se diseñan aproximaciones causales y estables.

## Causalidad en sistemas que no son LTI

La causalidad es una propiedad de cualquier sistema, lineal o no. Se revisa directamente en la relación entrada–salida:

| Sistema | ¿Causal? | ¿Lineal? | ¿Invariante? | Razón |
|---|---|---|---|---|
| $y = f(t)\cos(2t)$ | sí | sí | no | usa solo $f(t)$; el coseno hace que varíe en el tiempo |
| $y = f(t)\,f(t - 1)$ | sí | no | sí | usa el presente y el pasado |
| $y = f(t/2)$ | **no** | sí | no | $y(-2) = f(-1)$: para $t < 0$ usa el futuro |
| $y = f(t) + f(t + 0{,}001)$ | **no** | sí | sí | 1 ms de "adelanto" basta para ser no causal |

**Detalle de $y = f(t/2)$:** para $t > 0$ usa el pasado ($y(4) = f(2)$), pero para $t < 0$ usa el futuro ($y(-2) = f(-1)$). Además varía en el tiempo: con $f_1 = f(t - t_o)$ sale $f(t/2 - t_o)$, que no es $y(t - t_o) = f\big((t - t_o)/2\big)$.

## Resumen: clasificación de sistemas LTI conocidos

| Sistema | $h(t)$ | ¿BIBO estable? | ¿Causal? |
|---|---|---|---|
| RC pasabajos | $2e^{-2t}u(t)$ | sí | sí |
| Retardo con ganancia | $K\delta(t - t_o)$, $t_o \geq 0$ | sí | sí |
| Integrador ideal | $u(t)$ | no | sí |
| Derivador ideal | $\delta'(t)$ | no | sí |
| Resonador sin pérdidas | $\sin(3t)u(t)$ | no | sí |
| Pasabajos ideal | $\mathrm{sinc}(4t)$ | no | no |
| Promedio centrado | $\mathrm{rect}(t)$ | sí | no |

Los sistemas que se construyen y se usan en tiempo real deben estar en la primera fila: **LTIC y BIBO estables**.

---

← [Anterior: Estabilidad BIBO](C10-2-Estabilidad-BIBO) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Modelos no causales y líneas de retardo →](C10-4-Modelos-no-causales-y-lineas-de-retardo)
