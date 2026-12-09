# Cap. 6 · 6. Formulario y autoevaluación

← [Anterior: Potencia, Parseval y distorsión](C06-5-Potencia-Parseval-y-distorsion) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Capítulo 7 →](C07-Indice)

## Formulario del Capítulo 6

### Señales periódicas

| Concepto | Fórmula |
|---|---|
| Periodicidad | $f(t - T) = f(t)$ para todo $t$; $T$ es el menor retardo positivo que lo cumple |
| Frecuencia fundamental | $\omega_o = 2\pi/T$; armónicos en $n\omega_o$ |
| Suma periódica | todas las frecuencias son múltiplos enteros de $\omega_o$ (razones racionales) |

### Las tres formas de la serie

| Forma | Serie | Coeficientes |
|---|---|---|
| Exponencial | $\sum_{n=-\infty}^{\infty} F_n e^{jn\omega_o t}$ | $F_n = \frac1T\int_T f(t)e^{-jn\omega_o t}dt$ |
| Trigonométrica | $\frac{a_0}{2} + \sum_{n\geq1} a_n\cos(n\omega_o t) + b_n\sin(n\omega_o t)$ | $a_n = \frac2T\int_T f\cos(n\omega_o t)dt = F_n + F_{-n}$; $\;b_n = \frac2T\int_T f\sin(n\omega_o t)dt = j(F_n - F_{-n})$ |
| Compacta ($f$ real) | $\frac{c_0}{2} + \sum_{n\geq1} c_n\cos(n\omega_o t + \theta_n)$ | $c_n = 2\lvert F_n\rvert$, $\;\theta_n = \angle F_n$ |
| Valor medio (DC) | $F_0 = \frac{a_0}{2} = \frac{c_0}{2} = \frac1T\int_T f\,dt$ | |

### Series útiles (de esta wiki)

| Señal | Serie |
|---|---|
| Cuadrada $\pm A$, impar | $\frac{4A}{\pi}\left[\sin(\omega_o t) + \frac13\sin(3\omega_o t) + \frac15\sin(5\omega_o t) + \cdots\right]$ |
| Triangular de pico 1, par | $\frac{8}{\pi^2}\left[\cos(\omega_o t) + \frac19\cos(3\omega_o t) + \frac{1}{25}\cos(5\omega_o t) + \cdots\right]$ |
| Diente de sierra $t$ en $(0, 1)$ | $\frac12 - \sum_{n\geq1}\frac{\sin(2\pi nt)}{\pi n}$ |
| Pulsos de ciclo útil $D$, $T = 1$ | $P_0 = D$, $\;P_n = \frac{\sin(n\pi D)}{n\pi}e^{-jn\pi D}$ |

### Propiedades

| Propiedad | Fórmula |
|---|---|
| Linealidad | $Kf + g \leftrightarrow KF_n + G_n$ |
| Desplazamiento | $f(t - t_o) \leftrightarrow F_n e^{-jn\omega_o t_o}$ |
| Derivada ($f$ continua) | $df/dt \leftrightarrow jn\omega_o F_n$ |
| $f$ real | $F_{-n} = F_n^{\ast}$ |
| $f$ par / impar | solo cosenos / solo senos |
| Gibbs | sobrepico ≈ 9 % del salto, no disminuye al agregar términos |

### Sistemas LTI, potencia y distorsión

| Concepto | Fórmula |
|---|---|
| Respuesta LTI | $Y_n = H(n\omega_o)F_n$ |
| Forma compacta | $c_n\cos(n\omega_o t + \theta_n) \rightarrow \lvert H(n\omega_o)\rvert c_n\cos(n\omega_o t + \theta_n + \angle H(n\omega_o))$ |
| Potencia promedio | $P = \frac1T\int_T\lvert f\rvert^2dt$ |
| Parseval | $P = \sum_n\lvert F_n\rvert^2 = \frac{c_0^2}{4} + \sum_{n\geq1}\frac{c_n^2}{2}$ |
| 2.º armónico ($y = Af + Bf^2$) | $\frac{B^2}{4A^2}$ |
| THD (potencias) | $\frac{\sum_{n\geq2}c_n^2}{c_1^2} = \frac{P_y - c_0^2/4 - c_1^2/2}{c_1^2/2}$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Señal periódica | periodic signal |
| Periodo | period |
| Frecuencia fundamental | fundamental frequency |
| Armónico | harmonic |
| Serie de Fourier | Fourier series |
| Coeficientes de Fourier | Fourier coefficients |
| Forma exponencial / trigonométrica / compacta | exponential / trigonometric / compact form |
| Componente DC, valor medio | DC component |
| Media cero | zero mean |
| Ortogonal | orthogonal |
| Producto interno | inner product |
| Condiciones de Dirichlet | Dirichlet conditions |
| Función par / impar | even / odd function |
| Ciclo útil | duty cycle |
| Fenómeno de Gibbs | Gibbs phenomenon |
| Potencia promedio de la señal | average signal power |
| Espectro de potencia | power spectrum |
| Teorema de Parseval | Parseval's theorem |
| Distorsión armónica | harmonic distortion |
| Distorsión armónica total | total harmonic distortion (THD) |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Señales periódicas y series

**1.** ¿Cuál es el periodo de $f(t) = 1 + \cos(4t) + \sin(10t)$?

<details>
<summary>Ver respuesta</summary>

4 y 10 son múltiplos de 2, y 2 es el mayor que lo cumple: $\omega_o = 2$ rad/s y $T = 2\pi/2 = \pi$ s.
</details>

**2.** ¿Es periódica $g(t) = \cos(3t) + \cos(\pi t)$?

<details>
<summary>Ver respuesta</summary>

No. La razón $3/\pi$ es irracional, así que no existe una $\omega_o$ de la que ambas frecuencias sean múltiplos enteros.
</details>

**3.** Escribe los coeficientes exponenciales de $f(t) = 5 + 6\cos(2t - 30^\circ)$.

<details>
<summary>Ver respuesta</summary>

$\omega_o = 2$ rad/s. $F_0 = 5$, $F_1 = 3\angle -30^\circ$ y $F_{-1} = 3\angle 30^\circ$; los demás son cero.
</details>

**4.** Una señal real tiene $F_1 = 2 - j2$. ¿Cuánto valen $F_{-1}$, $c_1$ y $\theta_1$?

<details>
<summary>Ver respuesta</summary>

$F_{-1} = F_1^{\ast} = 2 + j2$. $\lvert F_1\rvert = 2\sqrt2$, así que $c_1 = 4\sqrt2 \approx 5{,}66$ y $\theta_1 = -45^\circ$.
</details>

**5.** ¿Cuál es el valor medio de un tren de pulsos de amplitud 5 V y ciclo útil $D = 0{,}3$?

<details>
<summary>Ver respuesta</summary>

$F_0 = 5 \times 0{,}3 = 1{,}5$ V.
</details>

**6.** Escribe la serie de una onda cuadrada impar de $\pm 3$ V y periodo $2\pi$ s. ¿Cuánto vale $c_1$?

<details>
<summary>Ver respuesta</summary>

$\frac{12}{\pi}\left[\sin t + \frac13\sin(3t) + \frac15\sin(5t) + \cdots\right]$, con $c_1 = 12/\pi \approx 3{,}82$ V.
</details>

**7.** En un tren de pulsos con $D = 0{,}25$, ¿qué armónicos se anulan?

<details>
<summary>Ver respuesta</summary>

Los $n$ para los que $nD$ es entero: $n = 4, 8, 12, \ldots$ (porque $\sin(n\pi D) = 0$).
</details>

### Propiedades

**8.** Si $f(t) \leftrightarrow F_n$ con $\omega_o = \pi$ rad/s, ¿cuáles son los coeficientes de $f(t - 1)$?

<details>
<summary>Ver respuesta</summary>

$F_n e^{-jn\pi} = (-1)^n F_n$: los armónicos impares cambian de signo y los pares no cambian.
</details>

**9.** Una onda cuadrada de 500 Hz entra a un altavoz. ¿En qué frecuencias tiene energía?

<details>
<summary>Ver respuesta</summary>

Solo en los armónicos impares: 500, 1500, 2500, 3500 Hz… con amplitudes que decaen como $1/n$.
</details>

**10.** ¿Qué le pasa al primer sobrepico de Gibbs si se suman más términos de la serie?

<details>
<summary>Ver respuesta</summary>

Se hace más angosto y se acerca al salto, pero su altura no disminuye: se mantiene en aproximadamente el 9 % del salto.
</details>

**11.** ¿Por qué los coeficientes de la triangular decaen como $1/n^2$ y los de la cuadrada como $1/n$?

<details>
<summary>Ver respuesta</summary>

La triangular es continua (solo tiene esquinas); la cuadrada tiene saltos. Además, la derivada de la triangular es una cuadrada, y derivar multiplica los coeficientes por $jn\omega_o$.
</details>

### Respuesta de sistemas LTI

**12.** La cuadrada de $\pm 2$ ($\omega_o = 1$) entra a $H(\omega) = \dfrac{1}{1 + j\omega/2}$. ¿Cuál es la amplitud de la fundamental a la salida?

<details>
<summary>Ver respuesta</summary>

$H(1) = \frac{1}{1 + j0{,}5} = 0{,}894\angle -26{,}57^\circ$, así que $\frac{8}{\pi}\times 0{,}894 \approx 2{,}28$ V.
</details>

**13.** Un sistema tiene $H(0) = 0$. ¿Qué le hace al valor medio de una entrada periódica?

<details>
<summary>Ver respuesta</summary>

Lo elimina: $Y_0 = H(0)F_0 = 0$, así que la salida tiene media cero.
</details>

**14.** Una señal con $\omega_o = 5$ rad/s entra a un filtro con $H(\omega) = 1$ para $8 < \lvert\omega\rvert < 12$ y 0 fuera. ¿Qué sale?

<details>
<summary>Ver respuesta</summary>

Solo el armónico $n = 2$ (10 rad/s): $y(t) = c_2\cos(10t + \theta_2)$.
</details>

**15.** Una entrada solo tiene armónicos impares. ¿Puede la salida de un sistema LTI contener el armónico $2\omega_o$?

<details>
<summary>Ver respuesta</summary>

No. $Y_n = H(n\omega_o)F_n$, y si $F_2 = 0$, entonces $Y_2 = 0$. Solo un sistema no lineal puede crear ese armónico.
</details>

**16.** ¿Por qué la forma exponencial es la más cómoda para calcular la respuesta de un sistema LTI?

<details>
<summary>Ver respuesta</summary>

Porque usa un solo conjunto de coeficientes y la regla es una simple multiplicación, $Y_n = H(n\omega_o)F_n$, sin separar amplitudes, fases, senos y cosenos.
</details>

### Potencia y distorsión

**17.** Calcula la potencia promedio de $f(t) = 3 + 4\cos(2t) + 2\sin(5t)$.

<details>
<summary>Ver respuesta</summary>

Por Parseval: $3^2 + \frac{4^2}{2} + \frac{2^2}{2} = 9 + 8 + 2 = 19$ W (en 1 Ω).
</details>

**18.** ¿Qué porcentaje de la potencia de una onda cuadrada está en la fundamental?

<details>
<summary>Ver respuesta</summary>

$\frac{(4A/\pi)^2/2}{A^2} = \frac{8}{\pi^2} \approx 81{,}1\ \%$, para cualquier amplitud $A$.
</details>

**19.** Calcula la THD (definición de potencias) de $y(t) = \cos(\omega_o t) + 0{,}1\cos(2\omega_o t) + 0{,}1\cos(3\omega_o t)$.

<details>
<summary>Ver respuesta</summary>

$\frac{0{,}1^2 + 0{,}1^2}{1^2} = 0{,}02 = 2\ \%$. Como razón de amplitudes rms sería $\sqrt{0{,}02} \approx 14\ \%$.
</details>

**20.** Un amplificador responde $y = 2f + 0{,}1f^2$. ¿Cuál es su distorsión de segundo armónico con una entrada coseno de amplitud 1?

<details>
<summary>Ver respuesta</summary>

$\frac{B^2}{4A^2} = \frac{0{,}01}{4\cdot 4} = 0{,}000625 = 0{,}0625\ \%$.
</details>

---

← [Anterior: Potencia, Parseval y distorsión](C06-5-Potencia-Parseval-y-distorsion) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Capítulo 7 →](C07-Indice)
