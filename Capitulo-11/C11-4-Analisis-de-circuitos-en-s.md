# Cap. 11 · 4. Análisis de circuitos en el dominio s

← [Anterior: Transformada inversa y fracciones parciales](C11-3-Transformada-inversa-y-fracciones-parciales) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Respuesta general y estabilidad →](C11-5-Respuesta-general-y-estabilidad)

## Impedancias en el dominio s

En un circuito LTIC en **estado cero** ($v(0^-) = i(0^-) = 0$) con una entrada causal, todas las señales son causales. Con la propiedad de la derivada ($f' \leftrightarrow s\hat F$):

| Elemento | Tiempo | Dominio $s$ | Impedancia $Z$ |
|---|---|---|---|
| Resistor | $v = Ri$ | $\hat V = R\hat I$ | $R$ |
| Inductor | $v = L\frac{di}{dt}$ | $\hat V = sL\,\hat I$ | $sL$ |
| Capacitor | $i = C\frac{dv}{dt}$ | $\hat V = \frac{1}{sC}\hat I$ | $\frac{1}{sC}$ |

Son las impedancias fasoriales con $j\omega$ reemplazado por $s$. Las leyes de Kirchhoff también valen para las transformadas, así que todos los métodos conocidos (divisores, nodos, mallas, Thevenin) funcionan igual en el dominio $s$.

**Procedimiento:**

1. Dibuja el **equivalente en $s$**: cada fuente por su transformada y cada elemento por su impedancia.
2. Resuelve como un circuito resistivo para obtener $\hat Y(s) = \hat H(s)\hat F(s)$. La **función de transferencia** es $\hat H(s) = \hat Y(s)/\hat F(s)$.
3. Usa fracciones parciales para obtener $h(t)$ o $y(t)$.

A diferencia de los fasores (solo cosinusoides en estado estacionario) y de Fourier (solo sistemas estables), el método de Laplace da la **respuesta completa** para cualquier entrada causal, **incluso** en circuitos inestables.

## Ejemplos

> **Ejemplo 1 (RC con una entrada que crece).** Una fuente $f(t)$ alimenta un resistor de 2 Ω en serie con un capacitor de 0,25 F; la salida es el voltaje del capacitor.
>
> Por divisor de voltaje, con $Z_C = \frac{1}{0{,}25s} = \frac{4}{s}$:
>
> $$\hat H(s) = \frac{4/s}{2 + 4/s} = \frac{4}{2s + 4} = \frac{2}{s + 2}$$
>
> Con la entrada $f(t) = e^{t}u(t) \leftrightarrow \frac{1}{s - 1}$, que **no tiene** transformada de Fourier:
>
> $$\hat Y(s) = \frac{2}{(s + 2)(s - 1)} = \frac{2/3}{s - 1} - \frac{2/3}{s + 2} \quad\Longrightarrow\quad y(t) = \frac23\left(e^{t} - e^{-2t}\right)u(t)$$
>
> ![RC con entrada creciente](Capitulo-11/images/fig04_rc_entrada_creciente.svg)

> **Ejemplo 2 (RLC serie).** Una fuente $f(t)$ alimenta un RLC serie con $R = 3$ Ω, $L = 1$ H y $C = 0{,}5$ F. La salida es la corriente.
>
> ![RLC en el tiempo y en el dominio s](Capitulo-11/images/fig05_rlc_dominio_s.svg)
>
> KVL en el equivalente: $\hat F(s) = \left(3 + s + \frac{2}{s}\right)\hat I(s)$, así que
>
> $$\hat H(s) = \frac{\hat I(s)}{\hat F(s)} = \frac{1}{s + 3 + 2/s} = \frac{s}{s^2 + 3s + 2} = \frac{s}{(s + 1)(s + 2)}$$
>
> - **Polos** en $-1$ y $-2$ (LHP): el circuito es estable. Tiene un **cero** en $s = 0$: el capacitor bloquea la DC.
> - **Respuesta al impulso** (cover-up: en $-1$, $\frac{-1}{1} = -1$; en $-2$, $\frac{-2}{-1} = 2$):
>   $$h(t) = \left(2e^{-2t} - e^{-t}\right)u(t)$$
>   Nota que $h(0^+) = 1$: la corriente del inductor **salta**. Con fuentes prácticas eso no ocurre, pero el impulso $\delta(t)$ es una fuente teórica.
> - **Respuesta al escalón** ($\hat F = 1/s$): $\hat I = \frac{1}{(s + 1)(s + 2)}$, así que $i(t) = (e^{-t} - e^{-2t})u(t)$. Sube y vuelve a cero.
> - **Voltaje del capacitor** con escalón: $\hat V_C = \frac{2/s}{s + 3 + 2/s}\cdot\frac1s = \frac{2}{s(s + 1)(s + 2)}$, así que $v_C(t) = (1 - 2e^{-t} + e^{-2t})u(t)$. Termina cargado a 1 V ✔.

> **Ejemplo 3 (integrador con amplificador operacional).** En un amplificador inversor con impedancia de entrada $Z_{in}$ y de realimentación $Z_f$, $\hat H(s) = -\dfrac{Z_f}{Z_{in}}$.
>
> - Con $Z_{in} = 1$ Ω y un capacitor de 0,5 F como realimentación ($Z_f = \frac{2}{s}$): $\hat H(s) = -\frac{2}{s}$ y $h(t) = -2u(t)$. Es un **integrador**, con polo en $s = 0$: **inestable**. Una entrada constante produce una rampa que satura el amplificador.
> - Agregando un resistor de 4 Ω en paralelo con el capacitor: $Z_f = \frac{4\cdot 2/s}{4 + 2/s} = \frac{4}{2s + 1}$, así que $\hat H(s) = -\frac{2}{s + 0{,}5}$ y $h(t) = -2e^{-0{,}5t}u(t)$. Es un **integrador con pérdidas**: polo en $-0{,}5$, estable.
>
> Por eso los integradores prácticos (y los filtros activos) llevan siempre un resistor en paralelo con el capacitor de realimentación.

> **Ejemplo 4 (estabilidad que depende de un parámetro).** Si un circuito con una fuente dependiente de ganancia $A$ tiene $\hat H(s) = \frac{1}{s + 2 - A}$, su único polo está en $s = A - 2$. Es estable solo si $A < 2$. En la [página 6](C11-6-Combinaciones-de-sistemas) se ve que esto es típico de los sistemas **realimentados**.

---

← [Anterior: Transformada inversa y fracciones parciales](C11-3-Transformada-inversa-y-fracciones-parciales) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Respuesta general y estabilidad →](C11-5-Respuesta-general-y-estabilidad)
