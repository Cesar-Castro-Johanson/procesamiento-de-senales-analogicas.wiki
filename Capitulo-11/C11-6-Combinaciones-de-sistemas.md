# Cap. 11 · 6. Combinaciones de sistemas LTIC

← [Anterior: Respuesta general y estabilidad](C11-5-Respuesta-general-y-estabilidad) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Formulario y autoevaluación →](C11-7-Formulario-y-autoevaluacion)

Los sistemas de orden alto casi siempre se construyen **conectando subsistemas simples** de primer y segundo orden. Hay tres conexiones básicas.

## Cascada (serie)

```mermaid
flowchart LR
    F["F(s)"] --> H1["H1(s)"] --> H2["H2(s)"] --> D["…"] --> Hk["Hk(s)"] --> Y["Y(s)"]
```

> $$\hat H(s) = \hat H_1(s)\,\hat H_2(s)\cdots\hat H_k(s) \qquad\Longleftrightarrow\qquad h(t) = h_1(t) \ast h_2(t) \ast \cdots \ast h_k(t)$$

> **Ejemplo 1 (factorizar en secciones reales).** $\hat H(s) = \dfrac{2}{(s + 2)(s^2 + 2s + 5)}$ se puede construir como
>
> - $\hat H_1(s) = \frac{2}{s + 2}$, con $h_1 = 2e^{-2t}u(t)$: una sección de 1.er orden (un RC);
> - $\hat H_2(s) = \frac{1}{s^2 + 2s + 5} = \frac{1}{(s + 1)^2 + 4}$, con $h_2 = \frac12e^{-t}\sin(2t)u(t)$: una sección de 2.º orden con polos $-1 \pm j2$.
>
> Se agrupan los polos complejos conjugados en una misma sección para que cada bloque tenga **coeficientes reales** y se pueda construir con R, L, C y amplificadores.

> **Ejemplo 2 (pasaaltos + pasabajos = pasabanda).** $\hat H_1(s) = \frac{s}{s + 2}$ (pasaaltos) en cascada con $\hat H_2(s) = \frac{4}{s + 4}$ (pasabajos):
>
> $$\hat H(s) = \frac{4s}{(s + 2)(s + 4)}$$
>
> $\hat H(0) = 0$ y $\hat H(j\omega) \to 0$ cuando $\omega \to \infty$: es un **pasabanda**. Su máximo es $\lvert H\rvert = \frac23$ en $\omega = \sqrt8 \approx 2{,}83$ rad/s. Los dos polos están en el LHP, así que es estable.

> ⚠️ **Efecto de carga.** El producto $\hat H_1\hat H_2$ solo es correcto si la segunda etapa **no carga** a la primera (no le "roba" corriente). Dos circuitos RC conectados directamente **no** dan el producto de sus funciones de transferencia. Hay que intercalar un **buffer** (seguidor con amplificador operacional), o usar filtros activos, cuyas salidas son de baja impedancia.

## Paralelo

```mermaid
flowchart LR
    F["F(s)"] --> H1["H1(s)"] --> S(("Σ"))
    F --> H2["H2(s)"] --> S
    F --> Hk["Hk(s)"] --> S
    S --> Y["Y(s)"]
```

> $$\hat H(s) = \hat H_1(s) + \hat H_2(s) + \cdots + \hat H_k(s) \qquad\Longleftrightarrow\qquad h(t) = h_1(t) + h_2(t) + \cdots + h_k(t)$$

Las fracciones parciales dan directamente una realización en paralelo.

> **Ejemplo 3.** $\hat H(s) = \dfrac{3s + 5}{(s + 1)(s + 2)} = \dfrac{2}{s + 1} + \dfrac{1}{s + 2}$: dos secciones de primer orden en paralelo, con $h(t) = (2e^{-t} + e^{-2t})u(t)$.

> **Ejemplo 4 (crossover de un altavoz).** Un altavoz de calidad es un sistema en **paralelo**: el woofer recibe las frecuencias bajas y el tweeter las altas, y en el aire se **suman** sus salidas. Con frecuencia normalizada (corte en $\omega = 1$):
>
> - **1.er orden:** $\hat H_{LP} = \frac{1}{s + 1}$ y $\hat H_{HP} = \frac{s}{s + 1}$. La suma es $\frac{1 + s}{s + 1} = 1$: respuesta **perfectamente plana**, en amplitud y en fase.
> - **2.º orden (Butterworth):** $\hat H_{LP} = \frac{1}{s^2 + \sqrt2s + 1}$ y $\hat H_{HP} = \frac{s^2}{s^2 + \sqrt2s + 1}$. La suma, $\frac{s^2 + 1}{s^2 + \sqrt2s + 1}$, tiene **ceros en $\pm j1$**: una muesca total en la frecuencia de cruce. Si se **invierte la polaridad del tweeter**, la resta $\frac{1 - s^2}{s^2 + \sqrt2s + 1}$ da un realce de **+3 dB** en el cruce.
>
> ![Crossover en paralelo](Capitulo-11/images/fig08_crossover_en_paralelo.svg)
>
> Por eso, en los crossovers de 2.º orden se invierte la polaridad de una de las vías, y los diseños Linkwitz–Riley (dos Butterworth en cascada) suman planos en amplitud.

## Realimentación

```mermaid
flowchart LR
    F["F(s)"] --> S(("Σ")) --> H1["H1(s)"] --> Y["Y(s)"]
    Y --> H2["H2(s)"] --> S
```

La entrada de $\hat H_1$ es $\hat F + \hat H_2\hat Y$, así que $\hat Y = \hat H_1(\hat F + \hat H_2\hat Y)$. Despejando:

> $$\hat H(s) = \frac{\hat Y(s)}{\hat F(s)} = \frac{\hat H_1(s)}{1 - \hat H_1(s)\hat H_2(s)}$$
>
> (con esta convención, la señal realimentada se **suma**; la realimentación **negativa** corresponde a $\hat H_2$ negativa).

Los polos del sistema realimentado son las raíces de $1 - \hat H_1\hat H_2 = 0$: **la realimentación mueve los polos**. Puede estabilizar un sistema inestable o desestabilizar uno estable.

> **Ejemplo 5 (estabilizar un integrador).** $\hat H_1 = \frac1s$ (marginalmente estable) con $\hat H_2 = -a$:
>
> $$\hat H(s) = \frac{1/s}{1 + a/s} = \frac{1}{s + a}$$
>
> Con $a > 0$ (realimentación negativa) el polo pasa de 0 a $-a$: el sistema se vuelve estable. Es el integrador con pérdidas de la [página 4](C11-4-Analisis-de-circuitos-en-s).

> **Ejemplo 6 (desestabilizar un sistema estable).** $\hat H_1 = \frac{2}{s + 1}$ (estable) con $\hat H_2 = A$:
>
> $$\hat H(s) = \frac{2/(s + 1)}{1 - 2A/(s + 1)} = \frac{2}{s + 1 - 2A}$$
>
> El polo está en $s = 2A - 1$. El sistema es estable solo si $A < 0{,}5$. Con **realimentación positiva** suficiente ($A \geq 0{,}5$) se vuelve inestable, aunque sus partes sean estables.
>
> **Acústica:** es el modelo más simple del **acople (efecto Larsen)**: micrófono → amplificador → altavoz ($\hat H_1$) y el sonido que vuelve del altavoz al micrófono ($\hat H_2$). Si la ganancia del lazo es demasiado alta, el polo cruza al RHP y aparece el pitido.

> **Ejemplo 7 (ganancia y forma de la respuesta).** Realimentación negativa unitaria ($\hat H_2 = -1$) alrededor de $\hat H_1 = \frac{K}{s(s + 2)}$:
>
> $$\hat H(s) = \frac{K/(s(s + 2))}{1 + K/(s(s + 2))} = \frac{K}{s^2 + 2s + K}$$
>
> | $K$ | Polos | Respuesta al escalón |
> |---|---|---|
> | 0,5 | $-0{,}29$ y $-1{,}71$ (reales) | lenta, sin sobrepico |
> | 1 | $-1$ (doble) | la más rápida sin sobrepico (amortiguamiento crítico) |
> | 5 | $-1 \pm j2$ | rápida, con 21 % de sobrepico y oscilación |
>
> ![Realimentación: polos y respuesta al escalón](Capitulo-11/images/fig09_realimentacion.svg)
>
> En los tres casos el valor final es 1, porque $\hat H(0) = 1$ (teorema del valor final). Elegir $K$ es un compromiso entre rapidez y sobrepico: es el problema central de los **sistemas de control**.

---

← [Anterior: Respuesta general y estabilidad](C11-5-Respuesta-general-y-estabilidad) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Formulario y autoevaluación →](C11-7-Formulario-y-autoevaluacion)
