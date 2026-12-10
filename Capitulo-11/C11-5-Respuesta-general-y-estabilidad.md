# Cap. 11 · 5. Respuesta general de sistemas LTIC y estabilidad

← [Anterior: Análisis de circuitos en el dominio s](C11-4-Analisis-de-circuitos-en-s) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Combinaciones de sistemas →](C11-6-Combinaciones-de-sistemas)

## De la función de transferencia a la ecuación diferencial

Para un circuito de elementos concentrados, $\hat H(s) = \frac{B(s)}{P(s)}$ es racional:

$$B(s) = b_0s^m + b_1s^{m-1} + \cdots + b_m, \qquad P(s) = s^n + a_1s^{n-1} + \cdots + a_n$$

De $P(s)\hat Y(s) = B(s)\hat F(s)$ y $s^k \leftrightarrow \frac{d^k}{dt^k}$ se obtiene la **EDO lineal de coeficientes constantes**:

> $$\frac{d^ny}{dt^n} + a_1\frac{d^{n-1}y}{dt^{n-1}} + \cdots + a_ny = b_0\frac{d^mf}{dt^m} + \cdots + b_mf$$

> **Ejemplo 1.** $\hat H(s) = \dfrac{s + 1}{s^2 + 5s + 6}$ corresponde a la EDO
>
> $$y'' + 5y' + 6y = f' + f$$
>
> Es de **orden** $n = 2$ (el número de elementos que almacenan energía, L y C).

## Respuesta completa = estado cero + entrada cero

> $$y(t) = y_o(t) + h(t) \ast f(t)$$
>
> donde $y_o(t)$ es la respuesta de **entrada cero** y $h \ast f$ la de **estado cero**.

Hasta ahora estudiamos la **respuesta de estado cero**, $h \ast f$. Si hay energía almacenada al inicio (condiciones iniciales no nulas), aparece además la **respuesta de entrada cero** $y_o(t)$, que resuelve la EDO **homogénea** ($f = 0$).

### Polos característicos y modos

- $P(s)$ es el **polinomio característico**; sus raíces $p_i$ son los **polos característicos**.
- Cada polo simple da un **modo característico** $e^{p_it}$. Un polo de multiplicidad $r$ da $e^{p_it}, te^{p_it}, \ldots, t^{r-1}e^{p_it}$.
- La respuesta de entrada cero es una **combinación lineal de los modos**, con coeficientes fijados por las condiciones iniciales.

¿Por qué? Transformando la EDO homogénea con la propiedad de la derivada, $P(s)\hat Y(s) = C(s)$, donde $C(s)$ es un polinomio que depende de $y(0^-), y'(0^-), \ldots$ Entonces $\hat Y(s) = \frac{C(s)}{P(s)}$ tiene exactamente los polos característicos.

> **Ejemplo 2 (entrada cero, polos distintos).** $y'' + 5y' + 6y = 0$ con $y(0) = 1$ y $y'(0) = 0$.
>
> - $P(s) = s^2 + 5s + 6 = (s + 2)(s + 3)$: modos $e^{-2t}$ y $e^{-3t}$.
> - $y(t) = Ae^{-2t} + Be^{-3t}$, con $A + B = 1$ y $-2A - 3B = 0$.
> - Entonces $A = 3$, $B = -2$: $\;y(t) = 3e^{-2t} - 2e^{-3t}$.

> **Ejemplo 3 (con Laplace: entrada y condición inicial juntas).** $y' + 4y = f(t)$, con $y(0^-) = 3$ y $f(t) = 2u(t)$.
>
> $$s\hat Y - 3 + 4\hat Y = \frac{2}{s} \quad\Longrightarrow\quad \hat Y(s) = \frac{3}{s + 4} + \frac{2}{s(s + 4)}$$
>
> El primer término viene de la condición inicial (entrada cero) y el segundo de la entrada (estado cero).
>
> $$y(t) = 3e^{-4t} + \left(0{,}5 - 0{,}5e^{-4t}\right) = 0{,}5 + 2{,}5e^{-4t}, \quad t > 0$$

> **Ejemplo 4 (polo repetido).** Para $\hat H(s) = \frac{1}{(s + 3)^2}$, los modos son $e^{-3t}$ y $te^{-3t}$, y la respuesta de entrada cero tiene la forma $y(t) = Ae^{-3t} + Bte^{-3t}$.

## Estabilidad asintótica

Un sistema es **asintóticamente estable** si su respuesta de entrada cero siempre se apaga ($\to 0$), para cualquier condición inicial:

> Un sistema LTIC es **asintóticamente estable si y solo si todos sus polos característicos están en el LHP**.

Casi siempre coincide con la estabilidad BIBO. La excepción es una **cancelación polo-cero**: si $P(s)$ tiene una raíz en el RHP que se cancela con un cero de $B(s)$, el polo "desaparece" de $\hat H(s)$, pero **no** de la respuesta de entrada cero.

> **Ejemplo 5 (un modo oculto).** $\hat H(s) = \dfrac{s - 2}{(s - 2)(s + 1)(s + 3)} = \dfrac{1}{(s + 1)(s + 3)}$.
>
> - Después de cancelar, los polos de $\hat H$ son $-1$ y $-3$: el sistema es **BIBO estable**.
> - Pero el polo característico $s = 2$ sigue ahí. Una condición inicial (o el ruido térmico de un componente) que excite el modo $e^{2t}$ hace crecer la salida sin límite. **No** es asintóticamente estable.
>
> Esto pasa, por ejemplo, al poner en cascada una etapa con un cero en $s = 2$ y otra con un polo inestable en $s = 2$. Es una mala idea de diseño.

## Estabilidad marginal y osciladores

Un sistema es **marginalmente estable** si tiene polos **simples** en el eje $j\omega$ y ninguno en el RHP. Su respuesta de entrada cero no se apaga, pero tampoco crece.

> **Ejemplo 6 (oscilador).** $\hat H(s) = \frac{1}{s^2 + 16}$ tiene polos simples en $\pm j4$. Con $y(0) = 1$ y $y'(0) = 0$, su respuesta de entrada cero es $y(t) = \cos(4t)$: oscila **para siempre sin entrada**. Es un **oscilador** (un sistema resonante, como el LC ideal del Capítulo 5).
>
> En cambio, $\hat H(s) = \frac{1}{(s^2 + 16)^2}$ tiene polos **dobles** en $\pm j4$, con modos como $t\cos(4t)$, que crecen. No es marginalmente estable.
>
> Del mismo modo, $\frac{1}{s}$ (un polo simple en 0) es marginalmente estable ($y = y(0^-)$, constante), pero $\frac{1}{s^2}$ no lo es ($y = K_1t + K_2$ crece).

| Polos característicos | Clasificación | Respuesta de entrada cero |
|---|---|---|
| Todos en el LHP | asintóticamente estable | se apaga |
| Simples en el eje $j\omega$, ninguno en el RHP | marginalmente estable | acotada, no se apaga |
| Alguno en el RHP o repetido en el eje $j\omega$ | inestable | crece |

## Circuitos con condiciones iniciales

Con energía almacenada en $t = 0^-$, la propiedad de la derivada agrega **fuentes de valor inicial** al equivalente en $s$:

| Elemento | Relación en $s$ | Equivalente |
|---|---|---|
| Inductor con $i(0^-)$ | $\hat V = sL\hat I - Li(0^-)$ | impedancia $sL$ en **serie** con una fuente de voltaje $Li(0^-)$ |
| Capacitor con $v(0^-)$ | $\hat I = sC\hat V - Cv(0^-)$ | impedancia $\frac{1}{sC}$ en **paralelo** con una fuente de corriente $Cv(0^-)$ |

La polaridad de cada fuente es la que hace cumplir esas ecuaciones: la fuente de corriente del capacitor **inyecta** $Cv(0^-)$ hacia su terminal positivo, y la fuente de voltaje del inductor es una **caída** en el sentido de la corriente.

> **Ejemplo 7 (capacitor precargado).** Una fuente de $6u(t)$ V carga, a través de 2 Ω, un capacitor de 0,25 F que tiene $v(0^-) = 2$ V.
>
> ![Equivalente con fuente de valor inicial](Capitulo-11/images/fig06_capacitor_valor_inicial.svg)
>
> KCL en el nodo del capacitor, con $\frac{1}{sC} = \frac{4}{s}$ y la fuente de 0,5 A:
>
> $$\frac{\hat V - 6/s}{2} + \frac{s\hat V}{4} - 0{,}5 = 0 \quad\Longrightarrow\quad \hat V(s) = \frac{12}{s(s + 2)} + \frac{2}{s + 2}$$
>
> $$v(t) = 6\left(1 - e^{-2t}\right) + 2e^{-2t} = 6 - 4e^{-2t}, \quad t > 0$$
>
> El primer término es la respuesta de estado cero (debida a la fuente de 6 V) y el segundo la de entrada cero (debida a los 2 V iniciales).
>
> ![Respuesta total](Capitulo-11/images/fig07_respuesta_total.svg)
>
> Comprobación: $v(0^+) = 2$ V (el voltaje del capacitor no salta) y $v(\infty) = 6$ V ✔.

> **Ejemplo 8 (inductor que se descarga).** Un inductor de 2 H con $i(0^-) = 3$ A se conecta en $t = 0$ a un resistor de 4 Ω. Con la fuente $Li(0^-) = 6$ V en serie:
>
> $$\hat I(s) = \frac{6}{2s + 4} = \frac{3}{s + 2} \quad\Longrightarrow\quad i(t) = 3e^{-2t}\ \text{A}$$
>
> La constante de tiempo es $L/R = 0{,}5$ s ✔.

---

← [Anterior: Análisis de circuitos en el dominio s](C11-4-Analisis-de-circuitos-en-s) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Combinaciones de sistemas →](C11-6-Combinaciones-de-sistemas)
