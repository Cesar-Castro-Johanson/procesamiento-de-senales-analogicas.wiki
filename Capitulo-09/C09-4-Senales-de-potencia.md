# Cap. 9 · 4. Transformada de Fourier de señales de potencia

← [Anterior: El impulso δ(t)](C09-3-El-impulso) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Muestreo y reconstrucción →](C09-5-Muestreo-y-reconstruccion)

## Señales de potencia

En el [Capítulo 7](C07-4-Energia-y-ancho-de-banda) trabajamos con **señales de energía** ($W < \infty$). Pero un coseno, una constante o un escalón duran para siempre: su energía es **infinita**, aunque su **potencia** promedio sea finita. Se llaman **señales de potencia**. Para ellas, la integral de Fourier no converge en el sentido usual, pero con el impulso se les puede asignar una transformada: **impulsos en el dominio de la frecuencia**.

## Pares básicos

> **Exponencial compleja y constante.** Por la propiedad de cribado,
>
> $$\frac{1}{2\pi}\int_{-\infty}^{\infty}2\pi\,\delta(\omega - \omega_o)e^{j\omega t}d\omega = e^{j\omega_o t} \quad\Longrightarrow\quad e^{j\omega_o t} \leftrightarrow 2\pi\,\delta(\omega - \omega_o)$$
>
> Con $\omega_o = 0$: $1 \leftrightarrow 2\pi\,\delta(\omega)$. Una constante solo tiene "frecuencia cero".

> **Coseno y seno** (con la fórmula de Euler):
>
> $$\cos(\omega_o t) \leftrightarrow \pi\big[\delta(\omega - \omega_o) + \delta(\omega + \omega_o)\big]$$
>
> $$\sin(\omega_o t) \leftrightarrow j\pi\big[\delta(\omega + \omega_o) - \delta(\omega - \omega_o)\big]$$
>
> Las transformadas son impulsos **solo** en $\pm\omega_o$: un coseno no necesita ninguna otra exponencial.

> **Signo y escalón.** $\frac{d}{dt}\mathrm{sgn}(t) = 2\delta(t)$, así que $j\omega S(\omega) = 2$ y $\mathrm{sgn}(t) \leftrightarrow \frac{2}{j\omega}$ (sin impulso, porque su valor medio es cero). Como $u(t) = \frac12 + \frac12\mathrm{sgn}(t)$:
>
> $$u(t) \leftrightarrow \pi\,\delta(\omega) + \frac{1}{j\omega}$$
>
> El término $\pi\delta(\omega)$ corresponde a su valor medio $\frac12$ (componente DC) y $\frac{1}{j\omega}$ a su parte AC.

> **Señales periódicas.** Si $f(t) = \sum F_n e^{jn\omega_o t}$ (serie de Fourier, [Capítulo 6](C06-1-Senales-periodicas-y-series-de-Fourier)), entonces
>
> $$F(\omega) = \sum_{n=-\infty}^{\infty}2\pi F_n\,\delta(\omega - n\omega_o)$$
>
> Es un "peine" de impulsos en los armónicos, con áreas $2\pi F_n$. La serie de Fourier es un caso particular de la transformada.

> **Tren de impulsos.** Su serie de Fourier tiene $F_n = \frac1T$ para todo $n$, así que
>
> $$\sum_{n=-\infty}^{\infty}\delta(t - nT) \;\leftrightarrow\; \frac{2\pi}{T}\sum_{n=-\infty}^{\infty}\delta\left(\omega - n\frac{2\pi}{T}\right)$$
>
> Un tren de impulsos en el tiempo es un tren de impulsos en frecuencia. Es la clave del muestreo ([página 5](C09-5-Muestreo-y-reconstruccion)).

## Tabla de pares de señales de potencia

| $f(t)$ | $F(\omega)$ |
|---|---|
| $\delta(t)$ | $1$ |
| $\delta(t - t_o)$ | $e^{-j\omega t_o}$ |
| $1$ | $2\pi\,\delta(\omega)$ |
| $e^{j\omega_o t}$ | $2\pi\,\delta(\omega - \omega_o)$ |
| $\cos(\omega_o t)$ | $\pi[\delta(\omega - \omega_o) + \delta(\omega + \omega_o)]$ |
| $\sin(\omega_o t)$ | $j\pi[\delta(\omega + \omega_o) - \delta(\omega - \omega_o)]$ |
| $\mathrm{sgn}(t)$ | $\frac{2}{j\omega}$ |
| $u(t)$ | $\pi\,\delta(\omega) + \frac{1}{j\omega}$ |
| $\sum_n F_n e^{jn\omega_o t}$ | $\sum_n 2\pi F_n\,\delta(\omega - n\omega_o)$ |
| $\sum_n\delta(t - nT)$ | $\frac{2\pi}{T}\sum_n\delta(\omega - n\frac{2\pi}{T})$ |
| $f(t)\sum_n\delta(t - nT)$ | $\frac{1}{T}\sum_n F(\omega - n\frac{2\pi}{T})$ |

## Ejemplos

> **Ejemplo 1 (DC más coseno).** $f(t) = 3 + 2\cos(5t) \;\leftrightarrow\; 6\pi\,\delta(\omega) + 2\pi\big[\delta(\omega - 5) + \delta(\omega + 5)\big]$
>
> ![Señal de potencia y su espectro de impulsos](Capitulo-09/images/fig09_espectro_senal_de_potencia.svg)

> **Ejemplo 2 (seno).** $4\sin(3t) \leftrightarrow j4\pi\big[\delta(\omega + 3) - \delta(\omega - 3)\big]$.

> **Ejemplo 3 (escalón retrasado).** $5u(t - 2) \leftrightarrow 5\left[\pi\,\delta(\omega) + \frac{1}{j\omega}\right]e^{-j2\omega} = 5\pi\,\delta(\omega) + \frac{5e^{-j2\omega}}{j\omega}$. Se usó $\delta(\omega)e^{-j2\omega} = \delta(\omega)$, por la propiedad de muestreo.

> **Ejemplo 4 (onda cuadrada).** La cuadrada de $\pm 2$ y periodo $2\pi$ del [Capítulo 6](C06-2-Coeficientes-de-Fourier) tiene $F_n = -j\frac{4}{\pi n}$ ($n$ impar) y $\omega_o = 1$:
>
> $$F(\omega) = \sum_{n\ \text{impar}}2\pi\left(-j\frac{4}{\pi n}\right)\delta(\omega - n) = \sum_{n\ \text{impar}}\frac{-j8}{n}\,\delta(\omega - n)$$

## Aplicación: la resolución de un analizador de espectro

Un analizador de espectro solo mide un **tramo finito** de la señal: en la práctica, multiplica $f(t)$ por una **ventana** $w(t) = \mathrm{rect}(t/T_o)$ y muestra $\lvert G(\omega)\rvert^2$, con $g = f\,w$. Por la convolución en frecuencia, $G = \frac{1}{2\pi}F \ast W$: **cada impulso de $F$ se reemplaza por una copia de $W(\omega) = T_o\,\mathrm{sinc}(\omega T_o/2)$**, cuyo lóbulo principal tiene semiancho $2\pi/T_o$.

> **Ejemplo 5.** $f(t) = 3\cos(6t) + \cos(9t)$, con dos componentes separadas por 3 rad/s:
>
> $$G(\omega) = \frac32W(\omega - 6) + \frac32W(\omega + 6) + \frac12W(\omega - 9) + \frac12W(\omega + 9)$$
>
> ![Resolución del analizador según la ventana](Capitulo-09/images/fig10_ventana_y_resolucion.svg)
>
> - Con $T_o = 2$ s, la resolución es $2\pi/T_o = 3{,}14$ rad/s, mayor que la separación: los dos picos se **funden** en uno solo.
> - Con $T_o = 8$ s, la resolución es 0,79 rad/s y se distinguen claramente.

**Regla:** la resolución en frecuencia es aproximadamente $1/T_o$ Hz. En audio, una FFT sobre una ventana de 50 ms resuelve detalles de unos 20 Hz. Para separar dos notas graves cercanas hace falta una ventana **larga**, a costa de perder detalle temporal.

## Mezclar con seno o con coseno

Con impulsos se pueden repetir los cálculos del Capítulo 8 en una línea. Si una señal AM $f(t)\cos(\omega_c t)$ se mezcla con $\cos(\omega_c t)$ y se filtra, sale $\frac12f(t)$. Si se mezcla con $\sin(\omega_c t)$, sale **cero**: $\cos\cdot\sin = \frac12\sin(2\omega_c t)$ no tiene componente en banda base. Por eso se pueden transmitir **dos** señales en la misma portadora, $f(t)\cos(\omega_c t) + g(t)\sin(\omega_c t)$, y separarlas en el receptor. Es la **modulación en cuadratura** (QAM), base de muchos sistemas digitales.

---

← [Anterior: El impulso δ(t)](C09-3-El-impulso) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Muestreo y reconstrucción →](C09-5-Muestreo-y-reconstruccion)
