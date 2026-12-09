# Cap. 9 · 3. El impulso δ(t) y la respuesta al impulso

← [Anterior: Convolución gráfica](C09-2-Convolucion-grafica) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Transformada de señales de potencia →](C09-4-Senales-de-potencia)

## El "uno" de la convolución

En la multiplicación, el número 1 no cambia nada: $1 \times a = a$. ¿Existe una señal que haga lo mismo en la convolución, es decir, que cumpla $p(t) \ast f(t) = f(t)$ para cualquier $f$?

Ninguna función común lo cumple exactamente, pero el pulso de **área unitaria**

$$p_\epsilon(t) = \frac{1}{\epsilon}\mathrm{rect}\left(\frac{t}{\epsilon}\right)$$

se acerca tanto como se quiera cuando $\epsilon \to 0$: $\lim_{\epsilon \to 0}\big(p_\epsilon \ast f\big) = f(t)$. La razón es que $p_\epsilon \ast f$ es el promedio de $f$ en una ventana de ancho $\epsilon$, y una ventana muy angosta promedia un único valor.

![El impulso como límite](Capitulo-09/images/fig06_impulso_como_limite.svg)

Ese límite se abrevia con el **impulso** (o **delta de Dirac**) $\delta(t)$:

> $$\delta(t) \ast f(t) = f(t)$$

$\delta(t)$ no es una función común: es una **distribución**, definida por sus propiedades. Intuitivamente, es un pulso infinitamente alto y angosto, de área 1. Por eso no se puede generar en el laboratorio (tiene energía infinita), pero sirve como modelo de cualquier pulso **mucho más corto** que los tiempos de respuesta del sistema: un golpe de martillo, un rayo, un aplauso o un disparo de fogueo.

## Propiedades del impulso

| Propiedad | Impulso $\delta(t)$ | Impulso desplazado $\delta(t - t_o)$ |
|---|---|---|
| Convolución | $\delta(t) \ast f(t) = f(t)$ | $\delta(t - t_o) \ast f(t) = f(t - t_o)$ |
| Cribado (*sifting*) | $\int_{-\infty}^{\infty}\delta(t)f(t)dt = f(0)$ | $\int_{-\infty}^{\infty}\delta(t - t_o)f(t)dt = f(t_o)$ |
| Cribado en $[a, b]$ | $f(0)$ si $a < 0 < b$; si no, 0 | $f(t_o)$ si $a < t_o < b$; si no, 0 |
| Muestreo | $f(t)\delta(t) = f(0)\delta(t)$ | $f(t)\delta(t - t_o) = f(t_o)\delta(t - t_o)$ |
| Simetría | $\delta(-t) = \delta(t)$ | $\delta(t_o - t) = \delta(t - t_o)$ |
| Escalamiento | $\delta(at) = \frac{1}{\lvert a\rvert}\delta(t)$ | $\delta(a(t - t_o)) = \frac{1}{\lvert a\rvert}\delta(t - t_o)$ |
| Área | $\int_{-\infty}^{\infty}\delta(t)dt = 1$ | $\int_{-\infty}^{\infty}\delta(t - t_o)dt = 1$ |
| Integral definida | $\int_{-\infty}^{t}\delta(\tau)d\tau = u(t)$ | $\int_{-\infty}^{t}\delta(\tau - t_o)d\tau = u(t - t_o)$ |
| Derivada del escalón | $\frac{du}{dt} = \delta(t)$ | $\frac{d}{dt}u(t - t_o) = \delta(t - t_o)$ |
| Derivada | $\frac{d\delta}{dt} \ast f = \frac{df}{dt}$ | $\frac{d}{dt}\delta(t - t_o) \ast f = \frac{df}{dt}(t - t_o)$ |
| Transformada de Fourier | $\delta(t) \leftrightarrow 1$ | $\delta(t - t_o) \leftrightarrow e^{-j\omega t_o}$ |

- $\delta(t) \leftrightarrow 1$ sale de aplicar la convolución en el tiempo a $\delta \ast f = f$: si $\delta(t) \leftrightarrow D(\omega)$, entonces $D(\omega)F(\omega) = F(\omega)$ para toda $F$, así que $D(\omega) = 1$. **El impulso contiene todas las frecuencias con la misma amplitud.**
- La derivada del impulso, $\delta'(t)$, se llama **doblete**.
- Unidades: si $t$ está en segundos, $\delta(t)$ tiene unidades de 1/s (porque su área es 1).

## Representación gráfica

Por convención, $K\delta(t - t_o)$ se dibuja como una **flecha** en $t = t_o$ cuya altura es el **área** $K$ (hacia abajo si $K < 0$):

![Dibujo de impulsos](Capitulo-09/images/fig07_dibujo_de_impulsos.svg)

## Ejemplos con impulsos

> **Ejemplo 1 (propiedad de muestreo).**
>
> - $(t^2 + 1)\,\delta(t - 2) = 5\,\delta(t - 2)$
> - $\cos(\pi t)\,\delta(t - 1) = \cos(\pi)\,\delta(t - 1) = -\delta(t - 1)$
> - $e^{-t}\delta(t + 2) = e^{2}\delta(t + 2) \approx 7{,}39\,\delta(t + 2)$
> - $t\,\delta(t) = 0$

> **Ejemplo 2 (simetría y escalamiento).** $\delta(3t) = \frac13\delta(t)$ y $\delta(4 - 2t) = \delta\big(-2(t - 2)\big) = \frac12\delta(t - 2)$.

> **Ejemplo 3 (cribado).**
>
> - $\int_{-2}^{5}e^{-t}\delta(t - 1)\,dt = e^{-1} = 0{,}368$, porque $t = 1$ está dentro de $[-2, 5]$.
> - $\int_{2}^{5}t^3\delta(t - 1)\,dt = 0$, porque $t = 1$ está fuera del intervalo.

> **Ejemplo 4 (derivadas con saltos).** Para derivar una señal con un salto, usa la regla del producto y $\frac{du}{dt} = \delta$:
>
> $$\frac{d}{dt}\left[e^{-3t}u(t)\right] = -3e^{-3t}u(t) + e^{-3t}\delta(t) = -3e^{-3t}u(t) + \delta(t)$$
>
> El impulso "registra" el salto de 0 a 1 en $t = 0$. En cambio, $\frac{d}{dt}[t\,u(t)] = u(t) + t\,\delta(t) = u(t)$, porque $t\,u(t)$ es continua.

> **Ejemplo 5 (transformada con derivadas).** $\mathrm{rect}(t/2) = u(t + 1) - u(t - 1)$, así que
>
> $$\frac{d}{dt}\mathrm{rect}(t/2) = \delta(t + 1) - \delta(t - 1) \leftrightarrow e^{j\omega} - e^{-j\omega} = 2j\sin\omega$$
>
> Si $\mathrm{rect}(t/2) \leftrightarrow R(\omega)$, la propiedad de la derivada da $j\omega R(\omega) = 2j\sin\omega$, de donde $\mathrm{rect}(t/2) \leftrightarrow \frac{2\sin\omega}{\omega} = 2\,\mathrm{sinc}(\omega)$ ✔ (coincide con $\tau\,\mathrm{sinc}(\omega\tau/2)$ con $\tau = 2$).

## Respuesta al impulso de un sistema LTI

¿Qué sale de un sistema LTI si la entrada es un impulso? Con $y = h \ast f$ y $f = \delta$:

> $$y(t) = h(t) \ast \delta(t) = h(t)$$

Por eso $h(t)$, la transformada inversa de $H(\omega)$, se llama **respuesta al impulso**. Un sistema LTI queda **completamente caracterizado** por $h(t)$ (en el tiempo) o por $H(\omega)$ (en frecuencia).

> **Ejemplo 6 (pasaaltos y pulso).** $H(\omega) = \dfrac{j\omega}{2 + j\omega}$ no está en la tabla, pero
>
> $$\frac{j\omega}{2 + j\omega} = \frac{(2 + j\omega) - 2}{2 + j\omega} = 1 - \frac{2}{2 + j\omega} \quad\Longrightarrow\quad h(t) = \delta(t) - 2e^{-2t}u(t)$$
>
> **Respuesta al escalón:** $h \ast u = u(t) - 2\cdot\frac12(1 - e^{-2t})u(t) = e^{-2t}u(t)$.
>
> **Respuesta a un pulso** de 2 V y 2 s, $f(t) = 2u(t) - 2u(t - 2)$, por linealidad y desplazamiento:
>
> $$y(t) = 2e^{-2t}u(t) - 2e^{-2(t - 2)}u(t - 2)$$
>
> ![Respuesta del pasaaltos a un pulso](Capitulo-09/images/fig08_pasaaltos_pulso.svg)
>
> El pasaaltos deja pasar los **saltos** (en $t = 0$ sube 2 V; en $t = 2$ baja 2 V hasta $2e^{-4} - 2 \approx -1{,}96$ V) y elimina la parte constante. Con la transformada habría que antitransformar $\frac{j\omega}{2 + j\omega}\cdot 4\,\mathrm{sinc}(\omega)e^{-j\omega}$, que es mucho más difícil.

> **Conexión con acústica: la respuesta al impulso de una sala.** Si se excita una sala con un sonido impulsivo (un globo que revienta, un disparo de fogueo o, mejor, un barrido de frecuencias procesado) y se graba en un punto, se obtiene su respuesta al impulso $h(t)$: el sonido directo, las primeras reflexiones y la cola de reverberación. Convolucionar una grabación "seca" con esa $h(t)$ hace que suene como si se hubiera tocado en esa sala. Así funcionan los **reverberadores por convolución**.

## Otros usos del impulso

El impulso modela cualquier cantidad **concentrada**: una carga puntual $q$ en el origen tiene densidad $\rho = q\,\delta(x)\delta(y)\delta(z)$ (C/m³); también se usa para la fuerza de un martillazo, la corriente de un rayo o la densidad de energía acústica de una explosión.

---

← [Anterior: Convolución gráfica](C09-2-Convolucion-grafica) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Transformada de señales de potencia →](C09-4-Senales-de-potencia)
