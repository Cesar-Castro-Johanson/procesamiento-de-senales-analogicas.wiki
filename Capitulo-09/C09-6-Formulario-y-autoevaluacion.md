# Cap. 9 · 6. Formulario y autoevaluación

← [Anterior: Muestreo y reconstrucción](C09-5-Muestreo-y-reconstruccion) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Capítulo 10 →](C10-Indice)

## Formulario del Capítulo 9

### Convolución

| Concepto | Fórmula |
|---|---|
| Definición | $h(t) \ast f(t) = \int_{-\infty}^{\infty}h(\tau)f(t - \tau)d\tau$ |
| Convolución en el tiempo | $h \ast f \leftrightarrow H(\omega)F(\omega)$ |
| Convolución en frecuencia | $f(t)g(t) \leftrightarrow \frac{1}{2\pi}F(\omega) \ast G(\omega)$ |
| Respuesta de estado cero | $y(t) = h(t) \ast f(t)$ |
| Propiedades | conmutativa, distributiva, asociativa |
| Desplazamiento | $h(t - t_o) \ast f(t) = y(t - t_o)$ |
| Derivada | $\frac{dh}{dt} \ast f = h \ast \frac{df}{dt} = \frac{dy}{dt}$ |
| Inicio, fin y ancho | $t_{sy} = t_{sh} + t_{sf}$, $\;t_{ey} = t_{eh} + t_{ef}$, $\;T_y = T_h + T_f$ |
| Con el escalón | $h(t) \ast u(t) = \int_{-\infty}^{t}h(\tau)d\tau$ |
| Rectángulos | $\mathrm{rect}(t/T) \ast \mathrm{rect}(t/T) = T\,\Delta(t/2T)$ |
| Escalones | $u(t) \ast u(t) = t\,u(t)$ |

### Impulso

| Propiedad | Fórmula |
|---|---|
| Convolución | $\delta(t - t_o) \ast f(t) = f(t - t_o)$ |
| Cribado | $\int_a^b\delta(t - t_o)f(t)dt = f(t_o)$ si $a < t_o < b$; si no, 0 |
| Muestreo | $f(t)\delta(t - t_o) = f(t_o)\delta(t - t_o)$ |
| Escalamiento | $\delta(a(t - t_o)) = \frac{1}{\lvert a\rvert}\delta(t - t_o)$ |
| Escalón | $\frac{du}{dt} = \delta(t)$, $\;\int_{-\infty}^{t}\delta(\tau)d\tau = u(t)$ |
| Transformada | $\delta(t - t_o) \leftrightarrow e^{-j\omega t_o}$ |
| Respuesta al impulso | $h(t) \leftrightarrow H(\omega)$, salida cuando $f = \delta$ |

### Señales de potencia

| $f(t)$ | $F(\omega)$ |
|---|---|
| $1$ | $2\pi\delta(\omega)$ |
| $e^{j\omega_o t}$ | $2\pi\delta(\omega - \omega_o)$ |
| $\cos(\omega_o t)$ | $\pi[\delta(\omega - \omega_o) + \delta(\omega + \omega_o)]$ |
| $\sin(\omega_o t)$ | $j\pi[\delta(\omega + \omega_o) - \delta(\omega - \omega_o)]$ |
| $u(t)$ | $\pi\delta(\omega) + \frac{1}{j\omega}$ |
| $\mathrm{sgn}(t)$ | $\frac{2}{j\omega}$ |
| periódica $\sum F_n e^{jn\omega_o t}$ | $\sum 2\pi F_n\delta(\omega - n\omega_o)$ |
| $\sum\delta(t - nT)$ | $\frac{2\pi}{T}\sum\delta(\omega - n\frac{2\pi}{T})$ |
| Resolución con ventana $T_o$ | $\approx 2\pi/T_o$ rad/s ($1/T_o$ Hz) |

### Muestreo

| Concepto | Fórmula |
|---|---|
| Criterio de Nyquist | $T < \frac{1}{2B}$, es decir, $f_s > 2B$ |
| Reconstrucción | $f(t) = \sum_n f(nT)\,\mathrm{sinc}\left(\frac{\pi}{T}(t - nT)\right)$ |
| Espectro muestreado | $F_T(\omega) = \frac1T\sum_n F(\omega - n\frac{2\pi}{T})$ |
| Frecuencia alias | $\lvert f - kf_s\rvert$ (la más cercana a cero, entre 0 y $f_s/2$) |
| $F$ desde muestras | $F(\omega) = T\sum_n f(nT)e^{-j\omega nT}$, $\;\lvert\omega\rvert < \pi/T$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Convolución | convolution |
| Respuesta al impulso | impulse response |
| Impulso, delta de Dirac | impulse, Dirac delta |
| Distribución | distribution |
| Propiedad de cribado | sifting property |
| Propiedad de muestreo | sampling property |
| Doblete | doublet |
| Impulso desplazado | shifted impulse |
| Tren de impulsos | impulse train |
| Señal de potencia | power signal |
| Ventana | window function |
| Resolución en frecuencia | frequency resolution |
| Muestreo | sampling |
| Intervalo de muestreo | sampling interval |
| Criterio de Nyquist | Nyquist criterion |
| Frecuencia de Nyquist | Nyquist frequency |
| Fórmula de reconstrucción | reconstruction formula |
| Submuestreo | undersampling |
| Conversión analógica-digital (A/D) | analog-to-digital conversion |
| Filtro antialiasing | anti-aliasing filter |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Convolución

**1.** Calcula $3e^{-3t}u(t) \ast u(t)$.

<details>
<summary>Ver respuesta</summary>

$\int_0^t 3e^{-3\tau}d\tau = (1 - e^{-3t})u(t)$: la respuesta al escalón de un RC con $RC = \frac13$ s.
</details>

**2.** ¿Dónde empieza, dónde termina y qué ancho tiene $\mathrm{rect}\left(\frac{t - 1}{2}\right) \ast \mathrm{rect}\left(\frac{t - 4}{4}\right)$?

<details>
<summary>Ver respuesta</summary>

El primer rectángulo va de 0 a 2 y el segundo de 2 a 6. El resultado empieza en $0 + 2 = 2$, termina en $2 + 6 = 8$ y tiene ancho $2 + 4 = 6$.
</details>

**3.** Si $f(t) \ast g(t) = y(t)$, ¿cuánto vale $f(t - 1) \ast g(t - 2)$?

<details>
<summary>Ver respuesta</summary>

$y(t - 3)$: los desplazamientos se suman.
</details>

**4.** ¿Cuánto vale $\mathrm{rect}(t/2) \ast \mathrm{rect}(t/2)$ y cuál es su máximo?

<details>
<summary>Ver respuesta</summary>

$2\,\Delta(t/4)$: un triángulo de base 4 (de $-2$ a $2$) y altura 2 en $t = 0$.
</details>

**5.** Calcula $e^{-2t}u(t) \ast e^{-2t}u(t)$ y su valor en $t = 1$.

<details>
<summary>Ver respuesta</summary>

$\int_0^t e^{-2\tau}e^{-2(t - \tau)}d\tau = t\,e^{-2t}u(t)$. En $t = 1$: $e^{-2} \approx 0{,}135$. En frecuencia: $\frac{1}{(2 + j\omega)^2}$ ✔.
</details>

**6.** ¿Por qué $y = h \ast f$ se interpreta como un promedio ponderado?

<details>
<summary>Ver respuesta</summary>

Porque $y(t) = \int h(\tau)f(t - \tau)d\tau$ suma los valores de la entrada en los instantes $t - \tau$, cada uno con peso $h(\tau)$. Para un sistema causal, $h(\tau) = 0$ si $\tau < 0$, así que solo intervienen el presente y el pasado.
</details>

### Impulso

**7.** Simplifica $(t^2 + 3)\,\delta(t + 1)$.

<details>
<summary>Ver respuesta</summary>

$(1 + 3)\,\delta(t + 1) = 4\,\delta(t + 1)$.
</details>

**8.** Calcula $\int_0^{10}\cos(\pi t)\,\delta(t - 2)\,dt$.

<details>
<summary>Ver respuesta</summary>

$t = 2$ está dentro del intervalo, así que vale $\cos(2\pi) = 1$.
</details>

**9.** Calcula $\int_{-1}^{1}e^{t}\,\delta(t - 3)\,dt$.

<details>
<summary>Ver respuesta</summary>

0: el impulso está en $t = 3$, fuera del intervalo de integración.
</details>

**10.** Simplifica $\delta(5t)$ y $\delta(6 - 3t)$.

<details>
<summary>Ver respuesta</summary>

$\delta(5t) = \frac15\delta(t)$ y $\delta(6 - 3t) = \delta(-3(t - 2)) = \frac13\delta(t - 2)$.
</details>

**11.** Deriva $2e^{-5t}u(t)$.

<details>
<summary>Ver respuesta</summary>

$-10e^{-5t}u(t) + 2\delta(t)$: el impulso de área 2 corresponde al salto de 0 a 2 en $t = 0$.
</details>

**12.** ¿Cuál es la respuesta al impulso de $H(\omega) = \dfrac{6}{3 + j\omega}$?

<details>
<summary>Ver respuesta</summary>

$h(t) = 6e^{-3t}u(t)$.
</details>

**13.** ¿Cuál es la respuesta al impulso de $H(\omega) = \dfrac{1 + j\omega}{3 + j\omega}$?

<details>
<summary>Ver respuesta</summary>

$H = 1 - \frac{2}{3 + j\omega}$, así que $h(t) = \delta(t) - 2e^{-3t}u(t)$.
</details>

### Señales de potencia

**14.** Calcula la transformada de $5 + \cos(2t)$.

<details>
<summary>Ver respuesta</summary>

$10\pi\,\delta(\omega) + \pi\big[\delta(\omega - 2) + \delta(\omega + 2)\big]$.
</details>

**15.** ¿Qué tiene de especial la transformada de $e^{j4t}$?

<details>
<summary>Ver respuesta</summary>

Es un único impulso, $2\pi\,\delta(\omega - 4)$, en $\omega = 4$ (no en $\omega = -4$): la exponencial compleja tiene una sola frecuencia.
</details>

**16.** Un analizador debe distinguir dos tonos de 100 Hz y 103 Hz. ¿Qué duración mínima de ventana necesita, aproximadamente?

<details>
<summary>Ver respuesta</summary>

Resolución $\approx 1/T_o$ Hz $< 3$ Hz, así que $T_o > \frac13$ s ≈ 0,33 s (mejor algo más).
</details>

**17.** ¿Es $\cos(3t)$ una señal de energía? ¿Por qué su transformada tiene impulsos?

<details>
<summary>Ver respuesta</summary>

No: dura para siempre y su energía es infinita, aunque su potencia promedio es finita ($\frac12$). Es una señal de potencia. La integral de Fourier no converge en el sentido usual, y su transformada se expresa con impulsos: $\pi[\delta(\omega - 3) + \delta(\omega + 3)]$.
</details>

### Muestreo

**18.** Una señal de audio tiene componentes hasta 15 kHz. ¿Qué frecuencia de muestreo y qué intervalo $T$ exige Nyquist?

<details>
<summary>Ver respuesta</summary>

$f_s > 30$ kHz, es decir, $T < 33{,}3$ µs.
</details>

**19.** Un tono de 7 kHz se muestrea a $f_s = 10$ kHz sin filtro antialiasing. ¿En qué frecuencia aparece?

<details>
<summary>Ver respuesta</summary>

$\lvert 7 - 10\rvert = 3$ kHz: un alias, porque 7 kHz supera $f_s/2 = 5$ kHz.
</details>

**20.** ¿Para qué sirve el filtro antialiasing y dónde se coloca?

<details>
<summary>Ver respuesta</summary>

Va **antes** del conversor A/D. Elimina lo que esté por encima de $f_s/2$ para que nada se «disfrace» de una frecuencia más baja. Una vez muestreado, el alias ya no se puede separar.
</details>

---

← [Anterior: Muestreo y reconstrucción](C09-5-Muestreo-y-reconstruccion) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Capítulo 10 →](C10-Indice)
