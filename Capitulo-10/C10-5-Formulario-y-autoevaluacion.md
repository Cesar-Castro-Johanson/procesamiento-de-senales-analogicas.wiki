# Cap. 10 · 5. Formulario y autoevaluación

← [Anterior: Modelos no causales y líneas de retardo](C10-4-Modelos-no-causales-y-lineas-de-retardo) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Capítulo 11 →](C11-Indice)

## Formulario del Capítulo 10

### Respuesta al impulso

| Concepto | Fórmula |
|---|---|
| Respuesta de estado cero | $y(t) = h(t) \ast f(t)$ (vale aunque no exista $H(\omega)$) |
| Respuesta al escalón | $g(t) = h(t) \ast u(t) = \int_{-\infty}^{t}h(\tau)d\tau$ |
| De $g$ a $h$ | $h(t) = \frac{dg}{dt}$ |
| Respuesta en frecuencia | $H(\omega) = \int_{-\infty}^{\infty}h(t)e^{-j\omega t}dt$ (si converge) |
| Prueba de invariancia | ¿la respuesta a $f(t - t_o)$ es $y(t - t_o)$? |
| Prueba de linealidad | ¿la respuesta a $af_1 + bf_2$ es $ay_1 + by_2$? |

### Estabilidad y causalidad

| Concepto | Criterio |
|---|---|
| BIBO estable | $\int_{-\infty}^{\infty}\lvert h(t)\rvert dt < \infty$ |
| Cota de la salida | $\lvert y\rvert_{\max} \leq \lvert f\rvert_{\max}\int\lvert h\rvert dt$ |
| Entrada que prueba inestabilidad | $f(t) = \mathrm{sgn}(h(-t))$ |
| Causal (LTI) | $h(t) = 0$ para $t < 0$ |
| LTIC | lineal, invariante en el tiempo y causal |
| Estable ⇒ | $H(\omega)$ existe (lo contrario no siempre) |

### Líneas de retardo

| Concepto | Fórmula |
|---|---|
| Línea de retardo | $h(t) = K\delta(t - t_o) \leftrightarrow Ke^{-j\omega t_o}$, $\;y = Kf(t - t_o)$ |
| Retardo de un cable | $t_o = L/v$ |
| Retardo acústico | $t_o = d/343$ s ($d$ en metros) |
| Eco (filtro peine) | $H = 1 + a\,e^{-j\omega t_o}$: $\lvert H\rvert$ entre $1 - a$ y $1 + a$; mínimos en $f = \frac{2k + 1}{2t_o}$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Respuesta al impulso | impulse response |
| Respuesta al escalón | unit-step response |
| Respuesta de estado cero | zero-state response |
| Lineal en estado cero | zero-state linear |
| Invariante en el tiempo | time invariant |
| Variante en el tiempo | time varying |
| Estabilidad BIBO | BIBO stability (bounded input, bounded output) |
| Acotado | bounded |
| Absolutamente integrable | absolutely integrable |
| Inestable | unstable |
| Causal / no causal | causal / noncausal |
| Señal causal | causal signal |
| Sistema LTIC | LTIC system (linear time-invariant causal) |
| Integrador ideal | ideal integrator |
| Derivador ideal | ideal differentiator |
| Línea de retardo | delay line |
| Cable coaxial | coaxial cable |
| Circuito distribuido | distributed circuit |
| Elementos concentrados | lumped elements |
| Filtro peine | comb filter |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Respuesta al impulso

**1.** La respuesta al escalón de un sistema es $g(t) = 3(1 - e^{-4t})u(t)$. ¿Cuál es $h(t)$?

<details>
<summary>Ver respuesta</summary>

$h = g' = 12e^{-4t}u(t)$ (el término con $\delta$ se anula porque $g(0) = 0$).
</details>

**2.** La respuesta al escalón es $g(t) = (t - 1)u(t - 1)$. ¿Cuál es $h(t)$?

<details>
<summary>Ver respuesta</summary>

$h = u(t - 1) + (t - 1)\delta(t - 1) = u(t - 1)$: un integrador con 1 s de retardo.
</details>

**3.** Si $g(t) = 2e^{-3t}u(t)$, ¿se puede medir $h$ con pulsos cada vez más angostos? ¿Por qué?

<details>
<summary>Ver respuesta</summary>

No. $h = 2\delta(t) - 6e^{-3t}u(t)$ contiene un impulso, así que la salida incluye $2p_\epsilon(t)$, que nunca converge. Conviene derivar la respuesta al escalón.
</details>

**4.** Un sistema tiene $h(t) = 2e^{-t}u(t)$. ¿Cuál es su respuesta a $u(t)$?

<details>
<summary>Ver respuesta</summary>

$y = \int_0^t 2e^{-\tau}d\tau = 2(1 - e^{-t})u(t)$.
</details>

**5.** ¿Es LTI el sistema $y(t) = f(t) + 2$?

<details>
<summary>Ver respuesta</summary>

No es lineal: con entrada cero la salida es 2 (un sistema lineal en estado cero debe dar 0). Sí es invariante en el tiempo.
</details>

**6.** ¿Es LTI el sistema $y(t) = 5f(t - 4)$? ¿Cuál es su $h$?

<details>
<summary>Ver respuesta</summary>

Sí: $y = 5\delta(t - 4) \ast f$, así que $h = 5\delta(t - 4)$. Además es causal y estable.
</details>

**7.** ¿Es invariante en el tiempo el sistema $y(t) = t^2 f(t)$?

<details>
<summary>Ver respuesta</summary>

No: la respuesta a $f(t - t_o)$ es $t^2 f(t - t_o)$, pero $y(t - t_o) = (t - t_o)^2 f(t - t_o)$.
</details>

### Estabilidad BIBO

**8.** $h(t) = 6e^{-3t}u(t)$. ¿Es estable? Si $\lvert f\rvert \leq 4$, ¿cuánto puede valer la salida como máximo?

<details>
<summary>Ver respuesta</summary>

Sí: $\int\lvert h\rvert = 2$. Entonces $\lvert y\rvert \leq 2\times 4 = 8$.
</details>

**9.** ¿Es estable el sistema con $h(t) = u(t) - u(t - 5)$?

<details>
<summary>Ver respuesta</summary>

Sí: es un pulso de área 5, absolutamente integrable.
</details>

**10.** ¿Es estable $h(t) = e^{-2t}$ (para todo $t$, sin escalón)?

<details>
<summary>Ver respuesta</summary>

No: crece sin límite cuando $t \to -\infty$ y $\int\lvert h\rvert = \infty$. Por ejemplo, $f = u(t)$ da una salida infinita.
</details>

**11.** ¿Puede ser inestable un sistema cuya $h(t)$ es acotada? Da un ejemplo.

<details>
<summary>Ver respuesta</summary>

Sí: $h = \sin(3t)u(t)$ nunca supera 1, pero no es absolutamente integrable. Con $f = \sin(3t)u(t)$ la salida crece como $t/2$.
</details>

**12.** $h(t) = \mathrm{sinc}(4t)$ tiene una $H(\omega)$ bien definida. ¿Es estable?

<details>
<summary>Ver respuesta</summary>

No. $\int\lvert\mathrm{sinc}(4t)\rvert dt = \infty$. La existencia de $H(\omega)$ es necesaria, pero no suficiente, para la estabilidad.
</details>

**13.** ¿Es estable $h(t) = 2\delta(t) - e^{-t}u(t)$?

<details>
<summary>Ver respuesta</summary>

Sí: $y = 2f - e^{-t}u \ast f$; el primer término es acotado si $f$ lo es, y $\int e^{-t}dt = 1$.
</details>

### Causalidad

**14.** ¿Es causal el sistema con $h(t) = e^{-(t+1)}u(t + 1)$?

<details>
<summary>Ver respuesta</summary>

No: es distinta de cero entre $t = -1$ y $t = 0$. La salida usa la entrada hasta 1 s en el futuro.
</details>

**15.** ¿Es causal $h(t) = \delta(t - 0{,}2) + e^{-t}u(t - 1)$?

<details>
<summary>Ver respuesta</summary>

Sí: ambos términos son cero para $t < 0$.
</details>

**16.** Clasifica $y(t) = f(t/3)$: ¿causal?, ¿invariante?

<details>
<summary>Ver respuesta</summary>

No causal: $y(-3) = f(-1)$ usa el futuro. Tampoco es invariante: la respuesta a $f(t - t_o)$ es $f(t/3 - t_o) \neq f((t - t_o)/3)$. Sí es lineal.
</details>

**17.** Clasifica $y(t) = f(t)\cos(10t)$.

<details>
<summary>Ver respuesta</summary>

Causal y lineal, pero variante en el tiempo (es un mezclador, como en el Capítulo 8).
</details>

**18.** ¿Por qué no se puede construir un pasabajos ideal?

<details>
<summary>Ver respuesta</summary>

Porque su respuesta al impulso, una sinc, es distinta de cero para $t < 0$: es no causal (y además inestable). Solo se puede aproximar.
</details>

### Líneas de retardo

**19.** ¿Cuánto retrasa la señal un cable de 500 m con $v = 2{,}5\times 10^8$ m/s?

<details>
<summary>Ver respuesta</summary>

$t_o = 500/(2{,}5\times 10^8) = 2$ µs.
</details>

**20.** Un micrófono capta el sonido directo y una reflexión del piso 10 ms después con 0,3 de amplitud. ¿Dónde están las caídas de la respuesta y cuánto valen?

<details>
<summary>Ver respuesta</summary>

$H = 1 + 0{,}3e^{-j0{,}01\omega}$. Mínimos de $0{,}7$ (−3,1 dB) en $f = \frac{2k + 1}{2\times 0{,}01} = 50, 150, 250, \ldots$ Hz; máximos de $1{,}3$ (+2,3 dB) en $0, 100, 200, \ldots$ Hz.
</details>

---

← [Anterior: Modelos no causales y líneas de retardo](C10-4-Modelos-no-causales-y-lineas-de-retardo) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Capítulo 11 →](C11-Indice)
