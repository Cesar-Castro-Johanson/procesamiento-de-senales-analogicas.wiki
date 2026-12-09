# Cap. 7 · 2. Pares de transformadas de Fourier

← [Anterior: La transformada de Fourier](C07-1-Transformada-de-Fourier) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Propiedades →](C07-3-Propiedades-de-la-transformada)

En esta página se calculan los pares más usados. En la práctica casi nunca se integra desde cero: se combinan una **tabla de pares** y las [propiedades](C07-3-Propiedades-de-la-transformada).

## Exponenciales

> **Ejemplo 1 (exponencial causal).** Calcula la transformada de $f(t) = e^{-2t}u(t)$.
>
> $$F(\omega) = \int_0^{\infty} e^{-2t}e^{-j\omega t}dt = \left.\frac{e^{-(2 + j\omega)t}}{-(2 + j\omega)}\right\rvert_0^{\infty} = \frac{0 - 1}{-(2 + j\omega)} = \frac{1}{2 + j\omega}$$
>
> En general, $e^{-at}u(t) \leftrightarrow \dfrac{1}{a + j\omega}$ con $a > 0$. Si $a \leq 0$, la integral no converge y la transformada no existe (en el sentido usual).
>
> Valores: $F(0) = 0{,}5$ y $F(2) = \dfrac{1}{2 + j2} = 0{,}354\angle -45^\circ$.
>
> ![Exponencial causal y su transformada](Capitulo-07/images/fig03_exponencial_causal.svg)
>
> La señal contiene **todas** las frecuencias, pero predominan las bajas: $\lvert F\rvert$ cae como $1/\lvert\omega\rvert$. Además, $\lvert F\rvert$ es par y $\angle F$ es impar, como corresponde a una señal real.

> **Ejemplo 2 (exponencial anticausal).** $g(t) = e^{2t}u(-t) = f(-t)$. Con la propiedad de escalamiento en el tiempo (con $c = -1$, ver [página 3](C07-3-Propiedades-de-la-transformada)):
>
> $$G(\omega) = F(-\omega) = \frac{1}{2 - j\omega}$$

> **Ejemplo 3 (exponencial bilateral).** $p(t) = e^{-2\lvert t\rvert} = f(t) + g(t)$, así que
>
> $$P(\omega) = \frac{1}{2 + j\omega} + \frac{1}{2 - j\omega} = \frac{(2 - j\omega) + (2 + j\omega)}{4 + \omega^2} = \frac{4}{4 + \omega^2}$$
>
> Es **real y par** porque $p(t)$ es real y par. En general: $e^{-a\lvert t\rvert} \leftrightarrow \dfrac{2a}{a^2 + \omega^2}$.

## Rectángulo y sinc

> **Ejemplo 4 (pulso rectangular).** Calcula la transformada de $\mathrm{rect}(t/\tau)$, un pulso de altura 1 y ancho $\tau$:
>
> $$F(\omega) = \int_{-\tau/2}^{\tau/2} e^{-j\omega t}dt = \frac{e^{-j\omega\tau/2} - e^{j\omega\tau/2}}{-j\omega} = \frac{2\sin(\omega\tau/2)}{\omega} = \tau\,\frac{\sin(\omega\tau/2)}{\omega\tau/2}$$
>
> $$\mathrm{rect}\left(\frac{t}{\tau}\right) \leftrightarrow \tau\,\mathrm{sinc}\left(\frac{\omega\tau}{2}\right)$$
>
> - $F(0) = \tau$: el área del pulso (siempre $F(0) = \int f\,dt$).
> - Los ceros están en $\omega = 2\pi k/\tau$, $k \neq 0$.
>
> Con $\tau = 1$ s, el primer cero está en $2\pi$ rad/s; con $\tau = 0{,}5$ s, en $4\pi$ rad/s:
>
> ![Rectángulos de dos anchos y sus transformadas](Capitulo-07/images/fig04_rect_y_sinc.svg)
>
> **Relación inversa:** un pulso más **corto** tiene un espectro más **ancho**. Para cambiar rápido en el tiempo se necesitan frecuencias altas.

> **Ejemplo 5 (sinc en el tiempo).** Por la propiedad de simetría ($F(t) \leftrightarrow 2\pi f(-\omega)$), aplicada al par anterior con $\tau = 2W$:
>
> $$\mathrm{sinc}(Wt) \leftrightarrow \frac{\pi}{W}\,\mathrm{rect}\left(\frac{\omega}{2W}\right)$$
>
> Por ejemplo, $\mathrm{sinc}(4t) \leftrightarrow \frac{\pi}{4}\mathrm{rect}\left(\frac{\omega}{8}\right)$: un espectro **plano** entre $-4$ y $4$ rad/s y **cero** fuera. Una señal así se llama **de banda limitada**. La sinc no es absolutamente integrable, y aun así tiene transformada.

## Otros pares

> **Ejemplo 6 (simetría con la bilateral).** Del Ejemplo 3, $e^{-2\lvert t\rvert} \leftrightarrow \frac{4}{4 + \omega^2}$. Aplicando simetría:
>
> $$\frac{4}{4 + t^2} \leftrightarrow 2\pi e^{-2\lvert\omega\rvert}$$

> **Ejemplo 7 (derivada en frecuencia).** La propiedad $-jtf(t) \leftrightarrow \frac{d}{d\omega}F(\omega)$, aplicada a $e^{-2t}u(t) \leftrightarrow (2 + j\omega)^{-1}$, da
>
> $$\frac{d}{d\omega}(2 + j\omega)^{-1} = \frac{-j}{(2 + j\omega)^2} \quad\Longrightarrow\quad t\,e^{-2t}u(t) \leftrightarrow \frac{1}{(2 + j\omega)^2}$$

> **Ejemplo 8 (triángulo).** Para $\Delta(t/\tau)$ (base total $\tau$), el libro obtiene
>
> $$\Delta\left(\frac{t}{\tau}\right) \leftrightarrow \frac{\tau}{2}\,\mathrm{sinc}^2\left(\frac{\omega\tau}{4}\right)$$
>
> Con $\tau = 2$ s: $\Delta(t/2) \leftrightarrow \mathrm{sinc}^2(\omega/2)$. Comprobación numérica en $\omega = 1{,}3$ rad/s: la integral $\int(1 - \lvert t\rvert)\cos(1{,}3t)\,dt$ entre $-1$ y $1$ da 0,8669, igual que $\mathrm{sinc}^2(0{,}65)$ ✔.
>
> La transformada del triángulo decae como $1/\omega^2$ (es continuo), y la del rectángulo como $1/\omega$ (tiene saltos): es la misma regla que con los coeficientes de la serie de Fourier.

## Tabla de pares (señales de energía)

| # | $f(t)$ | $F(\omega)$ | Condición |
|---|---|---|---|
| 1 | $e^{-at}u(t)$ | $\dfrac{1}{a + j\omega}$ | $a > 0$ |
| 2 | $e^{at}u(-t)$ | $\dfrac{1}{a - j\omega}$ | $a > 0$ |
| 3 | $e^{-a\lvert t\rvert}$ | $\dfrac{2a}{a^2 + \omega^2}$ | $a > 0$ |
| 4 | $\dfrac{a^2}{a^2 + t^2}$ | $\pi a\,e^{-a\lvert\omega\rvert}$ | $a > 0$ |
| 5 | $t\,e^{-at}u(t)$ | $\dfrac{1}{(a + j\omega)^2}$ | $a > 0$ |
| 6 | $t^n e^{-at}u(t)$ | $\dfrac{n!}{(a + j\omega)^{n+1}}$ | $a > 0$ |
| 7 | $\mathrm{rect}(t/\tau)$ | $\tau\,\mathrm{sinc}(\omega\tau/2)$ | |
| 8 | $\mathrm{sinc}(Wt)$ | $\frac{\pi}{W}\mathrm{rect}\left(\frac{\omega}{2W}\right)$ | |
| 9 | $\Delta(t/\tau)$ | $\frac{\tau}{2}\mathrm{sinc}^2(\omega\tau/4)$ | |
| 10 | $\mathrm{sinc}^2(Wt/2)$ | $\frac{2\pi}{W}\Delta\left(\frac{\omega}{2W}\right)$ | |
| 11 | $e^{-at}\sin(\omega_o t)u(t)$ | $\dfrac{\omega_o}{(a + j\omega)^2 + \omega_o^2}$ | $a > 0$ |
| 12 | $e^{-at}\cos(\omega_o t)u(t)$ | $\dfrac{a + j\omega}{(a + j\omega)^2 + \omega_o^2}$ | $a > 0$ |
| 13 | $e^{-t^2/(2\sigma^2)}$ | $\sigma\sqrt{2\pi}\,e^{-\sigma^2\omega^2/2}$ | |

Los pares de señales de potencia (impulso, escalón, coseno…) se ven en el Capítulo 9.

---

← [Anterior: La transformada de Fourier](C07-1-Transformada-de-Fourier) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Propiedades →](C07-3-Propiedades-de-la-transformada)
