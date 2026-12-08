# Cap. 6 · 2. Cálculo de los coeficientes de Fourier

← [Anterior: Señales periódicas y series de Fourier](C06-1-Senales-periodicas-y-series-de-Fourier) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Propiedades y fenómeno de Gibbs →](C06-3-Propiedades-y-fenomeno-de-Gibbs)

## ¿Toda señal periódica tiene serie de Fourier?

En 1807 Joseph Fourier afirmó que **toda** señal periódica es una suma de senos y cosenos. No es cierto para cualquier función matemática, pero sí para todas las que se pueden generar en un laboratorio. Las **condiciones de Dirichlet** (suficientes) son:

1. $f(t)$ es **absolutamente integrable** en un periodo: $\int_T \lvert f(t)\rvert\,dt < \infty$. Esto garantiza que $\lvert F_n\rvert$ sea finito.
2. En un periodo, $f(t)$ tiene un número **finito** de máximos y mínimos y de discontinuidades (de tamaño finito). En otras palabras: se puede dibujar con un lápiz.

Si se cumplen, la serie converge a $f(t)$ donde $f$ es continua, y al **punto medio del salto** donde es discontinua.

## La idea: proyecciones ortogonales

Un vector en 3D, por ejemplo $\vec v = (2, -1, 4)$, se escribe con los vectores unitarios ortogonales $\vec u_1, \vec u_2, \vec u_3$ como

$$\vec v = 2\vec u_1 - 1\vec u_2 + 4\vec u_3, \qquad V_n = \vec v\cdot\vec u_n$$

Cada coeficiente es la **proyección** de $\vec v$ sobre un vector de la base, y funciona porque $\vec u_n\cdot\vec u_m = 0$ si $m \neq n$.

La serie de Fourier hace lo mismo con funciones: la "base" son las exponenciales $e^{jn\omega_o t}$, que son **ortogonales** en un periodo:

$$\int_T e^{jn\omega_o t}\big(e^{jm\omega_o t}\big)^{\ast}dt = \int_T e^{j(n-m)\omega_o t}dt = \begin{cases} T, & m = n \\ 0, & m \neq n\end{cases}$$

Multiplicando la serie por $e^{-jm\omega_o t}$ e integrando en un periodo, sobrevive un solo término, y se obtiene la fórmula de los coeficientes ("producto interno" de $f$ con cada exponencial):

> $$F_n = \frac{1}{T}\int_T f(t)\,e^{-jn\omega_o t}\,dt$$
>
> El intervalo de integración puede ser cualquier periodo completo: de $0$ a $T$, de $-T/2$ a $T/2$, etc.

Para la forma trigonométrica:

$$a_n = \frac{2}{T}\int_T f(t)\cos(n\omega_o t)\,dt, \qquad b_n = \frac{2}{T}\int_T f(t)\sin(n\omega_o t)\,dt$$

> **Atajos de simetría.**
> - Si $f$ es **par**, $f(-t) = f(t)$: todos los $b_n = 0$ (solo cosenos) y los $F_n$ son reales.
> - Si $f$ es **impar**, $f(-t) = -f(t)$: todos los $a_n = 0$ (solo senos) y los $F_n$ son imaginarios puros.
> - $F_0 = \frac1T\int_T f\,dt$ es siempre el **valor medio**: muchas veces se ve directamente en la gráfica.

## Procedimiento

1. Identifica $T$ y $\omega_o = 2\pi/T$.
2. Escribe $f(t)$ en **un** periodo (con la expresión más simple posible) y elige los límites de integración.
3. Calcula $F_0$ (valor medio) por separado: la fórmula general para $n \neq 0$ suele dividir por $n$.
4. Calcula $F_n$ para $n \neq 0$; simplifica con $e^{-j2\pi n} = 1$ y $e^{\pm jn\pi} = (-1)^n$.
5. Pasa a la forma compacta con $c_n = 2\lvert F_n\rvert$, $\theta_n = \angle F_n$.

## Ejemplos

> **Ejemplo 1 (onda cuadrada).** $s(t) = 2$ para $0 < t < \pi$ y $s(t) = -2$ para $\pi < t < 2\pi$, con periodo $T = 2\pi$ s, así que $\omega_o = 1$ rad/s.
>
> - **DC:** el área positiva y la negativa se cancelan, $F_0 = 0$.
> - **$n \neq 0$:** usando $\int_0^{\pi} e^{-jnt}dt = \dfrac{1 - (-1)^n}{jn}$ y $\int_{\pi}^{2\pi} e^{-jnt}dt = \dfrac{(-1)^n - 1}{jn}$,
>
> $$F_n = \frac{1}{2\pi}\left[2\cdot\frac{1 - (-1)^n}{jn} - 2\cdot\frac{(-1)^n - 1}{jn}\right] = \frac{2\big(1 - (-1)^n\big)}{j\pi n} = \begin{cases} -j\dfrac{4}{\pi n}, & n \text{ impar} \\ 0, & n \text{ par}\end{cases}$$
>
> - **Compacta:** $c_n = \dfrac{8}{\pi n}$ y $\theta_n = -90^\circ$ para $n$ impar. Como $\cos(x - 90^\circ) = \sin x$:
>
> $$s(t) = \frac{8}{\pi}\left[\sin t + \frac13\sin(3t) + \frac15\sin(5t) + \cdots\right]$$
>
> - **Comprobación con la forma trigonométrica:** $s$ es impar, así que $a_n = 0$ y $b_n = j(F_n - F_{-n}) = \dfrac{8}{\pi n}$ para $n$ impar ✔.
>
> Valores: $c_1 = 2{,}55$, $c_3 = 0{,}85$, $c_5 = 0{,}51$, $c_7 = 0{,}36$. Los armónicos pares no existen porque la onda tiene **simetría de media onda**: la segunda mitad del periodo es la primera con el signo cambiado.
>
> ![Síntesis de la onda cuadrada](Capitulo-06/images/fig02_sintesis_cuadrada.svg)
>
> ![Espectros de la onda cuadrada](Capitulo-06/images/fig03_espectros_cuadrada.svg)
>
> El gráfico de $c_n$ (o de $\lvert F_n\rvert$) frente a $n$ se llama **espectro de amplitud**. El de $\lvert F_n\rvert$ es simétrico (par) y el de $\angle F_n$ es antisimétrico (impar), como corresponde a una señal real.

> **Ejemplo 2 (diente de sierra).** $f(t) = t$ para $0 < t < 1$, con $T = 1$ s, así que $\omega_o = 2\pi$ rad/s.
>
> - **DC:** $F_0 = \int_0^1 t\,dt = \dfrac12$.
> - **$n \neq 0$:** integrando por partes,
>
> $$F_n = \int_0^1 t\,e^{-j2\pi nt}dt = \left.\frac{t\,e^{-j2\pi nt}}{-j2\pi n}\right\rvert_0^1 - \int_0^1\frac{e^{-j2\pi nt}}{-j2\pi n}dt = \frac{1}{-j2\pi n} - 0 = \frac{j}{2\pi n}$$
>
> - **Compacta:** $c_n = \dfrac{1}{\pi n}$, $\theta_n = 90^\circ$:
>
> $$f(t) = \frac12 + \sum_{n=1}^{\infty}\frac{1}{\pi n}\cos(2\pi nt + 90^\circ) = \frac12 - \sum_{n=1}^{\infty}\frac{\sin(2\pi nt)}{\pi n}$$
>
> - **Comprobación en $t = 0{,}25$:** los senos valen $1, 0, -1, 0, 1, \ldots$ y $1 - \frac13 + \frac15 - \cdots = \frac{\pi}{4}$, así que la serie da $\frac12 - \frac{1}{\pi}\cdot\frac{\pi}{4} = 0{,}25$ ✔.
>
> ![Diente de sierra y su espectro](Capitulo-06/images/fig04_diente_de_sierra.svg)

> **Ejemplo 3 (tren de pulsos).** $p(t) = 1$ para $0 < t < D$ y $p(t) = 0$ para $D < t < 1$, con $T = 1$ s ($\omega_o = 2\pi$) y **ciclo útil** $D = 0{,}2$ (20 %).
>
> - **DC:** $P_0 = D = 0{,}2$ (el valor medio es la fracción del tiempo en que vale 1).
> - **$n \neq 0$:**
>
> $$P_n = \int_0^{D} e^{-j2\pi nt}dt = \frac{1 - e^{-j2\pi nD}}{j2\pi n} = \frac{\sin(n\pi D)}{n\pi}\,e^{-jn\pi D}$$
>
> | $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
> |---|---|---|---|---|---|---|---|
> | $\lvert P_n\rvert$ | 0,200 | 0,187 | 0,151 | 0,101 | 0,047 | 0 | 0,031 |
>
> ![Tren de pulsos y su espectro](Capitulo-06/images/fig05_tren_de_pulsos.svg)
>
> Los coeficientes siguen la envolvente $\left\lvert\dfrac{\sin(\pi D x)}{\pi x}\right\rvert$ y se **anulan** cuando $nD$ es entero ($n = 5, 10, \ldots$). Cuanto más angosto el pulso (menor $D$), más ancho es el lóbulo principal: **pulsos cortos ocupan muchas frecuencias**. Esta idea reaparece en el Capítulo 7 con la transformada de Fourier.

---

← [Anterior: Señales periódicas y series de Fourier](C06-1-Senales-periodicas-y-series-de-Fourier) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Propiedades y fenómeno de Gibbs →](C06-3-Propiedades-y-fenomeno-de-Gibbs)
