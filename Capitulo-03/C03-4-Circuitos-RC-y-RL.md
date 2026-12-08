# Cap. 3 · 4. Circuitos RC y RL de primer orden

← [Anterior: Sistemas LTI](C03-3-Sistemas-LTI) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Sistemas de orden n →](C03-5-Sistemas-de-orden-n)

## La ecuación diferencial del circuito RC

![Circuito RC con interruptor](Capitulo-03/images/fig12_rc_interruptor.svg)

Cualquier red resistiva conectada a un capacitor se puede reemplazar por su [equivalente de Thevenin](C02-4-Superposicion-Thevenin-y-Norton): una fuente $v_s(t)$ en serie con $R$. Para $t > 0$, con la corriente del lazo $i = C\,dv/dt$, la KVL da:

$$v_s(t) = RC\,\frac{dv}{dt} + v(t) \qquad\Longleftrightarrow\qquad \frac{dv}{dt} + \frac{1}{RC}\,v(t) = \frac{1}{RC}\,v_s(t)$$

Es una **ecuación diferencial ordinaria (EDO) lineal de primer orden con coeficientes constantes**:

- **de primer orden:** solo aparece la primera derivada de la incógnita;
- **lineal:** combinaciones de entradas producen la misma combinación de soluciones;
- **con coeficientes constantes:** $R$ y $C$ no cambian con el tiempo.

Por eso el circuito RC es un **sistema LTI**, con entrada $f(t) = v_s(t)$ y salida $y(t) = v(t)$.

## Respuesta a una fuente constante

Con $v_s(t) = V_s$ constante y el interruptor cerrándose en $t = 0$, la solución tiene tres ingredientes:

1. **Solución particular:** $v_p = V_s$, una constante que satisface la EDO.
2. **Solución homogénea:** la de $\dfrac{dv_h}{dt} + \dfrac{1}{RC}v_h = 0$, que es $v_h = A\,e^{-t/RC}$.
3. **Condición inicial:** por continuidad del voltaje del capacitor, $v(0^+) = v(0^-)$.

La solución general es $v(t) = A\,e^{-t/RC} + V_s$. Imponiendo $v(0) = v(0^-)$ se obtiene $A = v(0^-) - V_s$:

$$v(t) = \left[v(0^-) - V_s\right]\,e^{-t/RC} + V_s, \qquad t > 0$$

### La fórmula que conviene recordar

> $$y(t) = \left[y(0^-) - y(\infty)\right] e^{-t/\tau} + y(\infty)$$

- $y(0^-)$: **valor inicial** (voltaje del capacitor o corriente del inductor justo antes del cambio).
- $y(\infty)$: **valor final**. En DC el capacitor es un abierto y el inductor es un corto, así que se calcula con un análisis DC.
- $\tau$: **constante de tiempo**. Vale $\tau = RC$ en circuitos RC y $\tau = L/R$ en circuitos RL, donde $R$ es la **resistencia de Thevenin** que ve el elemento.

Si el cambio ocurre en $t = t_0$ en lugar de $t = 0$, basta reemplazar $t$ por $t - t_0$ en la exponencial y usar el valor inicial $y(t_0^-)$.

![Carga y descarga de un capacitor](Capitulo-03/images/fig14_rc_carga_descarga.svg)

| Tiempo | Fracción del cambio total ya recorrida |
|---|---|
| $\tau$ | 63 % (falta el 37 %, es decir $e^{-1}$) |
| $2\tau$ | 86 % |
| $3\tau$ | 95 % |
| $5\tau$ | 99,3 % (en la práctica, terminado) |

> **Ejemplo 1 (carga).** Con $R = 2\,\text{k}\Omega$, $C = 500\,\mu\text{F}$, $V_s = 10\,\text{V}$ y $v(0^-) = 0$:
>
> - $\tau = RC = 2000 \times 500\times10^{-6} = 1\,\text{s}$.
> - $v(t) = (0 - 10)\,e^{-t} + 10 = 10\,(1 - e^{-t})\,\text{V}$.
> - En $t = 1\,\text{s}$, $v \approx 6{,}32\,\text{V}$; en $t = 5\,\text{s}$, $v \approx 9{,}93\,\text{V}$.

![Ejemplo de circuito RC conmutado](Capitulo-03/images/fig13_ejemplo_rc.svg)

> **Ejemplo 2 (circuito conmutado).** El capacitor de 0,25 F estaba cargado a 6 V. En $t = 0$ el interruptor lo conecta en paralelo con el resistor de 6 Ω. Calcula $v(t)$ para $t > 0$.
>
> 1. **Valor inicial:** $v(0^-) = 6\,\text{V}$.
> 2. **Thevenin visto por el capacitor:** $v_T = 12 \cdot \dfrac{6}{3 + 6} = 8\,\text{V}$ y $R_T = 3 \parallel 6 = 2\,\Omega$.
> 3. **Valor final:** en DC el capacitor es un abierto y queda con $v(\infty) = v_T = 8\,\text{V}$.
> 4. **Constante de tiempo:** $\tau = R_T C = 2 \times 0{,}25 = 0{,}5\,\text{s}$.
>
> $$v(t) = (6 - 8)\,e^{-2t} + 8 = 8 - 2e^{-2t}\,\text{V}, \qquad t > 0$$
>
> **Corrientes:** la del resistor de 3 Ω, $(12 - v)/3$, vale $4/3\,\text{A}$ antes de cerrar el interruptor, **salta** a $(12 - 6)/3 = 2\,\text{A}$ en $t = 0^+$ y vuelve a $4/3\,\text{A}$. Las corrientes de los resistores pueden saltar; el voltaje del capacitor no. Por eso $v(0^-)$ basta para describir todo el estado del circuito.

### Entrada cero + estado cero

La misma respuesta se puede separar en sus dos componentes:

$$v(t) = 6\,e^{-2t} + 8\,(1 - e^{-2t})$$

El primer término es la **respuesta de entrada cero**, proporcional al estado inicial de 6 V. El segundo es la **respuesta de estado cero**, proporcional a la fuente de 12 V. Que cada término sea lineal en su causa confirma que el circuito es un sistema lineal.

![Respuesta total, de entrada cero y de estado cero](Capitulo-03/images/fig16_ejemplo_rc_respuesta.svg)

## Respuesta del circuito RL a una fuente constante

![Circuito RL con fuente de corriente](Capitulo-03/images/fig15_rl.svg)

Con KCL en el nodo superior, y $v = L\,di/dt$:

$$I_s = \frac{L}{R}\frac{di}{dt} + i(t) \qquad\Longleftrightarrow\qquad \frac{di}{dt} + \frac{R}{L}\,i(t) = \frac{R}{L}\,I_s$$

Por analogía con el circuito RC:

$$i(t) = \left[i(0^-) - I_s\right]\,e^{-t/(L/R)} + I_s, \qquad \tau = \frac{L}{R}$$

En DC el inductor se convierte en un corto, así que al final toda la corriente $I_s$ pasa por él.

> **Ejemplo 3 (RL con fuente).** Con $I_s = 3\,\text{A}$, $R = 6\,\Omega$, $L = 3\,\text{H}$ e $i(0^-) = 1\,\text{A}$:
>
> - $\tau = L/R = 0{,}5\,\text{s}$.
> - $i(t) = (1 - 3)\,e^{-2t} + 3 = 3 - 2e^{-2t}\,\text{A}$.
> - Voltaje del inductor: $v = L\,\dfrac{di}{dt} = 3 \cdot 4e^{-2t} = 12\,e^{-2t}\,\text{V}$. Empieza en 12 V y tiende a cero, como corresponde a un corto en DC.

> **Ejemplo 4 (RL sin fuente).** Un inductor de 2 H que lleva 3 A se conecta en $t = 0$ a un resistor de 4 Ω, sin fuentes.
>
> - $i(\infty) = 0$ y $\tau = 2/4 = 0{,}5\,\text{s}$, así que $i(t) = 3\,e^{-2t}\,\text{A}$.
> - La energía inicial $\tfrac12 L i^2 = \tfrac12 \cdot 2 \cdot 3^2 = 9\,\text{J}$ se disipa por completo en el resistor.

## Respuesta a fuentes que varían en el tiempo

En general, el voltaje del capacitor en un RC y la corriente del inductor en un RL cumplen

$$\frac{dy}{dt} + a\,y(t) = b\,f(t)$$

(en el RC, $a = b = 1/RC$ y $f = v_s$). La solución es la suma de la homogénea y una particular:

$$y(t) = A\,e^{-at} + y_p(t) \qquad\Longrightarrow\qquad y(t) = \left[y(0) - y_p(0)\right]e^{-at} + y_p(t)$$

y se puede reagrupar así:

$$y(t) = y(0)\,e^{-at} + \left[\,y_p(t) - y_p(0)\,e^{-at}\right]$$

donde el primer término es la respuesta de **entrada cero** y el corchete es la respuesta de **estado cero**.

### Soluciones particulares sugeridas

| Fuente $f(t)$ | Probar $y_p(t)$ |
|---|---|
| Constante $D$ | Constante $K$ |
| $D\,t$ | $K t + L$ |
| $D\,e^{pt}$ | $K e^{pt}$ si $p \ne -a$; $\;K t\,e^{pt}$ si $p = -a$ |
| $\cos(\omega t)$ o $\sin(\omega t)$ | $H\cos(\omega t + \theta)$ |

Las constantes se obtienen sustituyendo $y_p$ en la EDO.

> **Ejemplo 5 (entrada exponencial).** Resuelve $\dfrac{dy}{dt} + y = e^{-3t}$ con $y(0^-) = 0$.
>
> - Probamos $y_p = K e^{-3t}$: $\;-3Ke^{-3t} + Ke^{-3t} = e^{-3t} \Rightarrow K = -\tfrac12$.
> - Solución general: $y = A e^{-t} - \tfrac12 e^{-3t}$. Con $y(0) = 0$: $A = \tfrac12$.
>
> $$y(t) = \tfrac12\left(e^{-t} - e^{-3t}\right), \qquad t > 0$$
>
> Los dos términos tienden a cero: son funciones **transitorias**.

> **Ejemplo 6 (entrada sinusoidal).** Un circuito RC con $RC = 0{,}5\,\text{s}$ recibe $v_s(t) = \cos(2t)$ desde $t = 0$, con $v(0^-) = 0$. Su EDO es
>
> $$\frac{dv}{dt} + 2v = 2\cos(2t)$$
>
> - Probamos $v_p = a\cos 2t + b\sin 2t$. Sustituyendo: $(2a + 2b)\cos 2t + (2b - 2a)\sin 2t = 2\cos 2t$, de donde $a + b = 1$ y $b = a$, es decir $a = b = \tfrac12$.
> - Escrita como un solo coseno: $v_p = \tfrac12\cos 2t + \tfrac12 \sin 2t = \tfrac{1}{\sqrt2}\cos(2t - 45^\circ)$.
> - Con $v(0) = 0$: $\;A + \tfrac12 = 0 \Rightarrow A = -\tfrac12$.
>
> $$v(t) = -\tfrac12 e^{-2t} + \tfrac{1}{\sqrt2}\cos(2t - 45^\circ)$$
>
> El primer término es **transitorio**. El segundo **no** desaparece: es la **respuesta en estado estacionario**, una sinusoide de la **misma frecuencia** que la entrada, con otra amplitud y otra fase.
>
> ![Respuesta de un circuito RC a un coseno](Capitulo-03/images/fig17_respuesta_coseno.svg)
>
> En el Capítulo 4 aprenderemos a obtener $\tfrac{1}{\sqrt2}$ y $-45^\circ$ directamente con números complejos (fasores), sin resolver la EDO.

### Transitorio y estado estacionario

- Una función es **transitoria** si tiende a cero cuando $t \to \infty$.
- La **respuesta en estado estacionario** es lo que queda cuando los transitorios desaparecen.
- La respuesta de entrada cero, $y(0)\,e^{-at}$, es transitoria **solo si $a > 0$**. En un circuito RC esto equivale a $R > 0$. Una resistencia de Thevenin **negativa**, posible con fuentes dependientes, produciría una respuesta que crece sin límite.

---

← [Anterior: Sistemas LTI](C03-3-Sistemas-LTI) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Sistemas de orden n →](C03-5-Sistemas-de-orden-n)
