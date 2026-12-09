# Cap. 7 · 5. Respuesta de circuitos y sistemas LTI a señales de energía

← [Anterior: Energía y ancho de banda](C07-4-Energia-y-ancho-de-banda) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Formulario y autoevaluación →](C07-6-Formulario-y-autoevaluacion)

## La regla de entrada y salida

> $$Y(\omega) = H(\omega)\,F(\omega) \qquad\Longleftrightarrow\qquad y(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty}H(\omega)F(\omega)\,e^{j\omega t}\,d\omega$$

Se obtiene de $e^{j\omega t} \rightarrow H(\omega)e^{j\omega t}$ más superposición. Importante: aunque esa regla venía del **estado estacionario**, aquí da la **respuesta de estado cero completa** (para todo $t$, transitorio incluido). La razón es que cada $e^{j\omega t}$ de la integral "empezó" en $t = -\infty$, así que su transitorio ya se apagó en cualquier instante finito (el sistema es disipativo).

**Procedimiento:**

1. Encuentra $F(\omega)$ (tabla y propiedades).
2. Encuentra $H(\omega)$ (impedancias, EDO o dato).
3. Multiplica: $Y(\omega) = H(\omega)F(\omega)$.
4. Lleva $Y(\omega)$ a una suma de términos de la tabla (a menudo con **fracciones parciales**) y antitransforma.

## Ejemplos

> **Ejemplo 1 (polos distintos: fracciones parciales).** El sistema $H(\omega) = \dfrac{1}{1 + j\omega}$ recibe $f(t) = e^{-3t}u(t) \leftrightarrow \dfrac{1}{3 + j\omega}$.
>
> $$Y(\omega) = \frac{1}{(1 + j\omega)(3 + j\omega)} = \frac{A}{1 + j\omega} + \frac{B}{3 + j\omega}$$
>
> Con $s = j\omega$: $A = \left.\frac{1}{3 + s}\right\rvert_{s=-1} = \frac12$ y $B = \left.\frac{1}{1 + s}\right\rvert_{s=-3} = -\frac12$. Con el par 1 de la tabla:
>
> $$y(t) = \frac12\left(e^{-t} - e^{-3t}\right)u(t)$$
>
> ![Respuesta del sistema RC a una exponencial](Capitulo-07/images/fig09_respuesta_rc.svg)
>
> La salida empieza en 0, alcanza su máximo, 0,192, en $t = \frac{\ln 3}{2} = 0{,}549$ s y decae. En frecuencia, $\lvert Y\rvert = \lvert H\rvert\lvert F\rvert$ es más angosto que $\lvert F\rvert$: el pasabajos suaviza la señal.

> **Ejemplo 2 (polo doble).** $H(\omega) = \dfrac{1}{2 + j\omega}$ con $f(t) = e^{-2t}u(t)$:
>
> $$Y(\omega) = \frac{1}{(2 + j\omega)^2} \quad\Longrightarrow\quad y(t) = t\,e^{-2t}u(t)$$
>
> (par 5 de la tabla).

> **Ejemplo 3 (filtro pasabajos ideal).** $f(t) = \mathrm{sinc}(4t) \leftrightarrow \frac{\pi}{4}\mathrm{rect}\left(\frac{\omega}{8}\right)$ (banda hasta 4 rad/s) entra a $H(\omega) = \mathrm{rect}\left(\frac{\omega}{4}\right)$ (deja pasar $\lvert\omega\rvert < 2$ rad/s, ganancia 1).
>
> $$Y(\omega) = \frac{\pi}{4}\mathrm{rect}\left(\frac{\omega}{4}\right) = \frac12\cdot\frac{\pi}{2}\mathrm{rect}\left(\frac{\omega}{2\cdot 2}\right) \quad\Longrightarrow\quad y(t) = \frac12\,\mathrm{sinc}(2t)$$
>
> ![Sinc a través de un filtro ideal](Capitulo-07/images/fig10_sinc_filtro_ideal.svg)
>
> El filtro **reduce el ancho de banda a la mitad**, y la salida se **ensancha** al doble en el tiempo (relación inversa tiempo–frecuencia).

> **Ejemplo 4 (retardo puro y transmisión sin distorsión).** Si $H(\omega) = Ke^{-j\omega t_o}$, entonces $Y = KF(\omega)e^{-j\omega t_o}$ y
>
> $$y(t) = K\,f(t - t_o)$$
>
> La salida es una **copia escalada y retrasada** de la entrada. Por eso un sistema **no distorsiona** si, en la banda de la señal, $\lvert H\rvert$ es **constante** y $\angle H$ es **lineal** en $\omega$.
>
> **Acústica:** el sonido que recorre 3,43 m en el aire llega $t_o = 10$ ms después, atenuado. En campo libre e ignorando la absorción del aire, ese "sistema" es $H(\omega) = Ke^{-j0{,}01\omega}$: un retardo puro, sin distorsión.

> **Ejemplo 5 (separar dos señales por su banda).** $f(t) = g_1(t) + g_2(t)$, donde $G_1$ ocupa $\lvert\omega\rvert < 100$ rad/s y $G_2$ ocupa $400 < \lvert\omega\rvert < 600$ rad/s. Un pasabanda ideal con ganancia 2 para $300 < \lvert\omega\rvert < 700$ y 0 fuera da
>
> $$Y = H G_1 + H G_2 = 0 + 2G_2 \quad\Longrightarrow\quad y(t) = 2\,g_2(t)$$
>
> Si las bandas no se superponen, un filtro separa las señales **perfectamente**. Así se separan las emisoras de radio o, en audio, las vías de un crossover.

## Análisis de circuitos en el dominio de Fourier

Como $\frac{di}{dt} \leftrightarrow j\omega I(\omega)$, la relación del inductor $v = L\frac{di}{dt}$ se transforma en

$$V(\omega) = j\omega L\,I(\omega)$$

¡La misma forma que con fasores! Igual para R y C:

| Elemento | Tiempo | Fourier |
|---|---|---|
| Resistor | $v = Ri$ | $V = R\,I$ |
| Inductor | $v = L\,di/dt$ | $V = j\omega L\,I$ |
| Capacitor | $i = C\,dv/dt$ | $V = \dfrac{1}{j\omega C}I$ |

Así, se construye el **circuito equivalente de Fourier** (cada señal reemplazada por su transformada y cada elemento por su impedancia) y se resuelve con nodos, mallas, divisores, Thevenin…, exactamente como en el Capítulo 4. La diferencia es que el resultado sirve para **cualquier entrada de laboratorio**, no solo para cosinusoides.

> **Ejemplo 6 (circuito RC con fuente de corriente).**
>
> ![Circuito en el tiempo y su equivalente de Fourier](Capitulo-07/images/fig11_circuito_fourier.svg)
>
> KCL en el nodo superior del equivalente de Fourier:
>
> $$F(\omega) = \frac{Y(\omega)}{2} + j0{,}5\omega\,Y(\omega) = \frac{1 + j\omega}{2}\,Y(\omega) \quad\Longrightarrow\quad H(\omega) = \frac{Y}{F} = \frac{2}{1 + j\omega}$$
>
> Para la entrada $f(t) = e^{-2t}u(t)$ A:
>
> $$Y(\omega) = \frac{2}{(1 + j\omega)(2 + j\omega)} = \frac{2}{1 + j\omega} - \frac{2}{2 + j\omega} \quad\Longrightarrow\quad y(t) = 2\left(e^{-t} - e^{-2t}\right)u(t)\ \text{V}$$
>
> Comprobación: $y(0) = 0$ ✔ (el capacitor empieza descargado: respuesta de estado cero).

## Límites del método

Si $Y(\omega)$ no se puede escribir con términos de la tabla, queda la integral inversa. Por ejemplo, $\mathrm{rect}(t)$ a través de $\frac{1}{1 + j\omega}$ da $Y = \frac{\mathrm{sinc}(\omega/2)}{1 + j\omega}$, que no está en la tabla. En el Capítulo 9, la **convolución** permite resolver esos casos directamente en el tiempo.

---

← [Anterior: Energía y ancho de banda](C07-4-Energia-y-ancho-de-banda) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Formulario y autoevaluación →](C07-6-Formulario-y-autoevaluacion)
