# Cap. 7 · 6. Formulario y autoevaluación

← [Anterior: Respuesta de sistemas LTI](C07-5-Respuesta-LTI-a-senales-de-energia) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Capítulo 8 →](C08-Indice)

## Formulario del Capítulo 7

### Definiciones

| Concepto | Fórmula |
|---|---|
| Transformada de Fourier | $F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-j\omega t}dt$ |
| Transformada inversa | $f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} F(\omega)e^{j\omega t}d\omega$ |
| Existencia (suficiente) | $\int_{-\infty}^{\infty}\lvert f(t)\rvert dt < \infty$ |
| Valor en $\omega = 0$ | $F(0) = \int_{-\infty}^{\infty} f(t)\,dt$ (el área de la señal) |
| sinc (convención del libro) | $\mathrm{sinc}(x) = \sin(x)/x$ |
| Forma compacta ($f$ real) | $f(t) = \frac{1}{2\pi}\int_0^{\infty}2\lvert F(\omega)\rvert\cos(\omega t + \angle F(\omega))d\omega$ |

### Pares básicos

| $f(t)$ | $F(\omega)$ |
|---|---|
| $e^{-at}u(t)$, $a > 0$ | $\frac{1}{a + j\omega}$ |
| $e^{-a\lvert t\rvert}$, $a > 0$ | $\frac{2a}{a^2 + \omega^2}$ |
| $t\,e^{-at}u(t)$, $a > 0$ | $\frac{1}{(a + j\omega)^2}$ |
| $\mathrm{rect}(t/\tau)$ | $\tau\,\mathrm{sinc}(\omega\tau/2)$ |
| $\mathrm{sinc}(Wt)$ | $\frac{\pi}{W}\mathrm{rect}\left(\frac{\omega}{2W}\right)$ |
| $\Delta(t/\tau)$ | $\frac{\tau}{2}\mathrm{sinc}^2(\omega\tau/4)$ |

### Propiedades más usadas

| Propiedad | Fórmula |
|---|---|
| Hermítica ($f$ real) | $F(-\omega) = F^{\ast}(\omega)$ |
| Simetría | $F(t) \leftrightarrow 2\pi f(-\omega)$ |
| Escalamiento | $f(ct) \leftrightarrow \frac{1}{\lvert c\rvert}F(\omega/c)$ |
| Desplazamiento en el tiempo | $f(t - t_o) \leftrightarrow F(\omega)e^{-j\omega t_o}$ |
| Desplazamiento en frecuencia | $f(t)e^{j\omega_o t} \leftrightarrow F(\omega - \omega_o)$ |
| Modulación | $f(t)\cos(\omega_o t) \leftrightarrow \frac12[F(\omega - \omega_o) + F(\omega + \omega_o)]$ |
| Derivada | $df/dt \leftrightarrow j\omega F(\omega)$ |
| Derivada en frecuencia | $-jtf(t) \leftrightarrow dF/d\omega$ |

### Energía, ancho de banda y sistemas LTI

| Concepto | Fórmula |
|---|---|
| Energía | $W = \int_{-\infty}^{\infty}\lvert f(t)\rvert^2dt$ |
| Parseval | $W = \frac{1}{2\pi}\int_{-\infty}^{\infty}\lvert F(\omega)\rvert^2d\omega$ |
| Espectro de energía | $\lvert F(\omega)\rvert^2$ |
| Ancho de banda de 3 dB | $\lvert F(\Omega)\rvert^2 = \frac12\lvert F(0)\rvert^2$ |
| Ancho de banda del r % | $\frac{1}{2\pi}\int_{-\Omega}^{\Omega}\lvert F\rvert^2d\omega = rW$ |
| Pulso de duración $\tau$ | $B \approx 1/\tau$ Hz (90 %) |
| Respuesta LTI (estado cero) | $Y(\omega) = H(\omega)F(\omega)$ |
| Sin distorsión | $H(\omega) = Ke^{-j\omega t_o} \Rightarrow y(t) = Kf(t - t_o)$ |
| Impedancias de Fourier | $R$, $\;j\omega L$, $\;\frac{1}{j\omega C}$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Transformada de Fourier | Fourier transform |
| Transformada inversa | inverse Fourier transform |
| Par de transformadas | Fourier transform pair |
| Señal aperiódica | aperiodic signal |
| Escalón unitario | unit step |
| Función signo | signum function |
| Rectángulo unitario | unit rectangle |
| Triángulo unitario | unit triangle |
| Simetría (dualidad) | symmetry (duality) |
| Escalamiento en el tiempo | time scaling |
| Desplazamiento en el tiempo / en frecuencia | time shift / frequency shift |
| Modulación | modulation |
| Convolución | convolution |
| Energía de la señal | signal energy |
| Señal de energía | energy signal |
| Espectro de energía | energy spectrum |
| Ancho de banda | bandwidth |
| Señal pasabajos / pasabanda | low-pass / band-pass signal |
| Respuesta de estado cero | zero-state response |
| Fracciones parciales | partial fractions |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Pares de transformadas

**1.** ¿Cuál es la transformada de $f(t) = e^{-5t}u(t)$? ¿Cuánto vale en $\omega = 5$ rad/s?

<details>
<summary>Ver respuesta</summary>

$F(\omega) = \dfrac{1}{5 + j\omega}$ y $F(5) = \dfrac{1}{5 + j5} = 0{,}141\angle -45^\circ$.
</details>

**2.** Calcula la transformada de $e^{-3\lvert t\rvert}$ y comprueba que $F(0)$ es el área de la señal.

<details>
<summary>Ver respuesta</summary>

$F(\omega) = \dfrac{6}{9 + \omega^2}$. $F(0) = \frac23$, y el área es $2\int_0^{\infty}e^{-3t}dt = \frac23$ ✔.
</details>

**3.** ¿Cuál es la transformada de $\mathrm{rect}(t/4)$ y dónde está su primer cero?

<details>
<summary>Ver respuesta</summary>

$4\,\mathrm{sinc}(2\omega)$. El primer cero está en $2\omega = \pi$, es decir, $\omega = \pi/2$ rad/s ($= 2\pi/\tau$ con $\tau = 4$).
</details>

**4.** ¿Qué transformada tiene $\mathrm{sinc}(10t)$? ¿Hasta qué frecuencia llega?

<details>
<summary>Ver respuesta</summary>

$\frac{\pi}{10}\mathrm{rect}\left(\frac{\omega}{20}\right)$: es plana hasta $\lvert\omega\rvert = 10$ rad/s y cero por encima (banda limitada).
</details>

**5.** Con $\mathrm{sinc}(x) = \sin(x)/x$, ¿cuánto vale $\mathrm{sinc}(\pi)$? ¿Y con la sinc normalizada de NumPy?

<details>
<summary>Ver respuesta</summary>

Con la del libro, $\mathrm{sinc}(\pi) = 0$. Con la normalizada, $\sin(\pi\cdot\pi)/(\pi\cdot\pi) \approx -0{,}043$. Por eso hay que convertir: $\mathrm{sinc}_{\text{libro}}(x) = \mathrm{np.sinc}(x/\pi)$.
</details>

### Propiedades

**6.** Encuentra la transformada de $3e^{-2(t-1)}u(t-1)$.

<details>
<summary>Ver respuesta</summary>

Escalamiento de amplitud y desplazamiento con $t_o = 1$: $\dfrac{3e^{-j\omega}}{2 + j\omega}$.
</details>

**7.** Si $\mathrm{rect}(t) \leftrightarrow \mathrm{sinc}(\omega/2)$, ¿cuál es la transformada de $\mathrm{rect}(t/2)$ y qué le pasa al ancho de banda?

<details>
<summary>Ver respuesta</summary>

$f(t/2)$ con $c = \frac12$: $2\,\mathrm{sinc}(\omega)$. El pulso es el doble de largo y el espectro la mitad de ancho (primer cero en $\pi$ en lugar de $2\pi$).
</details>

**8.** ¿Cuál es la transformada de $\mathrm{rect}(t)\cos(50t)$?

<details>
<summary>Ver respuesta</summary>

Por modulación: $\frac12\mathrm{sinc}\left(\frac{\omega - 50}{2}\right) + \frac12\mathrm{sinc}\left(\frac{\omega + 50}{2}\right)$, el espectro del pulso copiado en $\pm 50$ rad/s.
</details>

**9.** Una señal es real e impar. ¿Cómo es su transformada?

<details>
<summary>Ver respuesta</summary>

Imaginaria pura e impar. Por ejemplo, la derivada de $e^{-2\lvert t\rvert}$ tiene transformada $\frac{j4\omega}{4 + \omega^2}$.
</details>

**10.** Usa la propiedad de la derivada para obtener la transformada de $\frac{d}{dt}e^{-\lvert t\rvert}$.

<details>
<summary>Ver respuesta</summary>

$j\omega\cdot\dfrac{2}{1 + \omega^2} = \dfrac{j2\omega}{1 + \omega^2}$.
</details>

### Energía y ancho de banda

**11.** Calcula la energía de $e^{-3t}u(t)$.

<details>
<summary>Ver respuesta</summary>

$W = \int_0^{\infty}e^{-6t}dt = \frac16$ J (en 1 Ω).
</details>

**12.** ¿Cuál es la energía del pulso $2\,\mathrm{rect}(t/3)$?

<details>
<summary>Ver respuesta</summary>

Vale 2 durante 3 s: $W = 2^2\times 3 = 12$.
</details>

**13.** ¿Cuál es el ancho de banda de 3 dB de $e^{-5t}u(t)$ y qué fracción de la energía contiene?

<details>
<summary>Ver respuesta</summary>

$\Omega = a = 5$ rad/s ($B \approx 0{,}8$ Hz), y contiene solo el 50 % de la energía ($\frac{2}{\pi}\tan^{-1}(1) = \frac12$).
</details>

**14.** Estima el ancho de banda (90 %) de un pulso rectangular de 2 µs.

<details>
<summary>Ver respuesta</summary>

$B \approx 1/\tau = 1/(2\times 10^{-6}) = 500$ kHz.
</details>

**15.** Un pulso de ancho de banda 1 kHz se multiplica por un coseno de 100 kHz. ¿Qué ancho de banda tiene la señal resultante y dónde está?

<details>
<summary>Ver respuesta</summary>

Es una señal pasabanda centrada en 100 kHz con ancho de banda 2 kHz (de 99 a 101 kHz): la modulación duplica el ancho de banda.
</details>

### Respuesta de sistemas LTI

**16.** $H(\omega) = \dfrac{1}{2 + j\omega}$ y $f(t) = e^{-4t}u(t)$. Encuentra $y(t)$.

<details>
<summary>Ver respuesta</summary>

$Y = \dfrac{1}{(2 + j\omega)(4 + j\omega)} = \dfrac12\left[\dfrac{1}{2 + j\omega} - \dfrac{1}{4 + j\omega}\right]$, así que $y(t) = \frac12\left(e^{-2t} - e^{-4t}\right)u(t)$.
</details>

**17.** $H(\omega) = \dfrac{1}{3 + j\omega}$ y $f(t) = e^{-3t}u(t)$. Encuentra $y(t)$.

<details>
<summary>Ver respuesta</summary>

$Y = \dfrac{1}{(3 + j\omega)^2}$, así que $y(t) = t\,e^{-3t}u(t)$ (polo doble).
</details>

**18.** Un pasabajos ideal deja pasar $\lvert\omega\rvert < 5$ rad/s con ganancia 1. ¿Qué sale si entra $\mathrm{sinc}(2t)$?

<details>
<summary>Ver respuesta</summary>

$\mathrm{sinc}(2t)$ solo ocupa $\lvert\omega\rvert < 2$ rad/s, que está dentro de la banda de paso: la salida es igual a la entrada.
</details>

**19.** ¿Qué hace el sistema $H(\omega) = 0{,}5\,e^{-j0{,}002\omega}$?

<details>
<summary>Ver respuesta</summary>

$y(t) = 0{,}5\,f(t - 0{,}002)$: atenúa a la mitad y retrasa 2 ms, sin distorsión.
</details>

**20.** Una fuente de voltaje $f(t)$ alimenta un inductor de 1 H en serie con un resistor de 2 Ω; la salida es el voltaje en el resistor. Encuentra $H(\omega)$ y la salida si $f(t) = e^{-2t}u(t)$ V.

<details>
<summary>Ver respuesta</summary>

Divisor de voltaje: $H(\omega) = \dfrac{2}{2 + j\omega}$. Entonces $Y = \dfrac{2}{(2 + j\omega)^2}$ y $y(t) = 2t\,e^{-2t}u(t)$ V.
</details>

---

← [Anterior: Respuesta de sistemas LTI](C07-5-Respuesta-LTI-a-senales-de-energia) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Capítulo 8 →](C08-Indice)
