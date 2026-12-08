# Cap. 5 · 6. Formulario y autoevaluación

← [Anterior: Sistemas resonantes y no disipativos](C05-5-Sistemas-resonantes-y-no-disipativos) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Capítulo 6 →](C06-Indice)

## Formulario del Capítulo 5

### Respuesta en frecuencia

| Concepto | Fórmula |
|---|---|
| Definición | $f(t) = e^{j\omega t} \;\rightarrow\; y(t) = H(\omega)e^{j\omega t}$, con $H(\omega) = \dfrac{Y}{F}$ (razón de fasores) |
| Forma polar | $H(\omega) = \lvert H(\omega)\rvert e^{j\angle H(\omega)}$: respuesta en amplitud y respuesta en fase |
| Desde una EDO | $\dfrac{d^n}{dt^n} \rightarrow (j\omega)^n$, y $H(\omega)$ es el cociente de los polinomios en $j\omega$ |
| Pasabajos RC (salida en C) | $H(\omega) = \dfrac{1}{1 + j\omega RC}$, $\quad\omega_c = \dfrac{1}{RC}$ |
| Pasaaltos CR (salida en R) | $H(\omega) = \dfrac{j\omega RC}{1 + j\omega RC}$, $\quad\omega_c = \dfrac{1}{RC}$ |
| Pasabanda RLC paralelo | máximo en $\omega_0 = \dfrac{1}{\sqrt{LC}}$, donde $H(\omega_0) = R$ |

### Propiedades (sistemas reales, LTI y disipativos)

| Propiedad | Fórmula |
|---|---|
| Simetría conjugada | $H(-\omega) = H^{\ast}(\omega)$ |
| Amplitud par | $\lvert H(-\omega)\rvert = \lvert H(\omega)\rvert$ |
| Fase impar | $\angle H(-\omega) = -\angle H(\omega)$ |
| Valor en DC | $H(0)$ es real |
| Autofunción | $e^{j\omega t} \rightarrow H(\omega)e^{j\omega t}$ |

### Respuesta a cosinusoides y decibeles

| Concepto | Fórmula |
|---|---|
| Regla entrada–salida | $\lvert F\rvert\cos(\omega t + \theta) \rightarrow \lvert H(\omega)\rvert\lvert F\rvert\cos(\omega t + \theta + \angle H(\omega))$ |
| Entrada DC | $F_0 \rightarrow H(0)F_0$ |
| Razón de potencias | $P_y/P_f = \lvert H(\omega)\rvert^2$ |
| Media potencia | $\lvert H(\omega_c)\rvert = \lvert H\rvert_{\max}/\sqrt2$, es decir, −3 dB |
| Decibeles | $\lvert H\rvert_{\mathrm{dB}} = 20\log_{10}\lvert H\rvert = 10\log_{10}\lvert H\rvert^2$ |
| Reglas rápidas | ×2 → +6 dB; ×10 → +20 dB; ×0,1 → −20 dB; $1/\sqrt2$ → −3 dB |

### Entradas multifrecuencia y resonancia

| Concepto | Fórmula |
|---|---|
| Superposición | $\sum_n \lvert F_n\rvert\cos(\omega_n t + \theta_n) \rightarrow \sum_n \lvert H(\omega_n)\rvert\lvert F_n\rvert\cos(\omega_n t + \theta_n + \angle H(\omega_n))$ |
| Sin frecuencias nuevas | un sistema LTI solo escala y desfasa las frecuencias de la entrada |
| RLC serie (salida $i$) | $H(\omega) = \dfrac{1}{R + j\omega L + \frac{1}{j\omega C}}$, $\quad H(\omega_0) = \dfrac{1}{R}$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Respuesta en frecuencia | frequency response |
| Respuesta en amplitud | amplitude response |
| Respuesta en fase | phase response |
| Filtro pasabajos | low-pass filter |
| Filtro pasaaltos | high-pass filter |
| Filtro pasabanda | band-pass filter |
| Frecuencia de corte | cutoff frequency |
| Frecuencia de media potencia | half-power frequency |
| Banda de paso / banda de rechazo | passband / stopband |
| Simetría conjugada | conjugate symmetry |
| Autofunción | eigenfunction |
| Estado estacionario | steady state |
| Transitorio | transient |
| Decibel | decibel (dB) |
| Década | decade |
| Entrada multifrecuencia | multi-frequency input |
| Espectro | spectrum |
| Sistema disipativo | dissipative system |
| Sistema resonante | resonant system |
| Red de cruce (crossover) | crossover network |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Respuesta en frecuencia

**1.** Un pasabajos RC tiene $R = 2$ kΩ y $C = 0{,}5$ µF. Escribe $H(\omega)$ y su frecuencia de corte.

<details>
<summary>Ver respuesta</summary>

$RC = 10^{-3}$ s, así que $H(\omega) = \dfrac{1}{1 + j\omega/1000}$, con $\omega_c = 1000$ rad/s ($f_c \approx 159$ Hz).
</details>

**2.** ¿Qué tipo de filtro es $H(\omega) = \dfrac{j\omega}{2 + j\omega}$?

<details>
<summary>Ver respuesta</summary>

Pasaaltos: $H(0) = 0$ y $H(\omega) \to 1$ cuando $\omega \to \infty$. Su frecuencia de corte es $\omega_c = 2$ rad/s.
</details>

**3.** Un sistema cumple $\dfrac{dy}{dt} + 5y = 10f(t)$. Encuentra $H(\omega)$ y $H(0)$.

<details>
<summary>Ver respuesta</summary>

Se reemplaza $\frac{d}{dt}$ por $j\omega$: $(j\omega + 5)Y = 10F$, así que $H(\omega) = \dfrac{10}{5 + j\omega}$ y $H(0) = 2$.
</details>

**4.** Un pasabanda RLC paralelo tiene $L = 0{,}5$ H y $C = 0{,}5$ F. ¿En qué frecuencia la respuesta es máxima?

<details>
<summary>Ver respuesta</summary>

$\omega_0 = 1/\sqrt{LC} = 1/\sqrt{0{,}25} = 2$ rad/s. Ahí las admitancias de L y C se cancelan y $H(\omega_0) = R$.
</details>

**5.** ¿Qué es $H(\omega)$, en palabras?

<details>
<summary>Ver respuesta</summary>

Es el número complejo que multiplica a la entrada $e^{j\omega t}$ para dar la salida de estado estacionario: su módulo es la ganancia y su ángulo es el desfase que el sistema aplica en la frecuencia $\omega$.
</details>

### Propiedades

**6.** Un sistema real tiene $H(3) = 2\angle 40^\circ$. ¿Cuánto vale $H(-3)$?

<details>
<summary>Ver respuesta</summary>

Por simetría conjugada, $H(-3) = H^{\ast}(3) = 2\angle -40^\circ$.
</details>

**7.** ¿Puede $H(\omega) = j + \dfrac{1}{1 + j\omega}$ ser la respuesta en frecuencia de un circuito real?

<details>
<summary>Ver respuesta</summary>

No: $H(0) = 1 + j$ no es real. Tampoco cumple $H(-\omega) = H^{\ast}(\omega)$.
</details>

**8.** ¿Por qué se dice que $e^{j\omega t}$ es una autofunción de los sistemas LTI?

<details>
<summary>Ver respuesta</summary>

Porque la salida es la misma función $e^{j\omega t}$, solo multiplicada por una constante (el autovalor $H(\omega)$).
</details>

### Cosinusoides y decibeles

**9.** Un sistema con $H(\omega) = \dfrac{4}{2 + j\omega}$ recibe $f(t) = 3\cos(2t + 10^\circ)$. ¿Cuál es $y(t)$?

<details>
<summary>Ver respuesta</summary>

$H(2) = \dfrac{4}{2 + j2} = \sqrt2\angle -45^\circ$. Entonces $y(t) = 4{,}24\cos(2t - 35^\circ)$.
</details>

**10.** El mismo sistema recibe $f(t) = 5\sin(2t)$. ¿Cuál es $y(t)$?

<details>
<summary>Ver respuesta</summary>

$y(t) = 5\sqrt2\sin(2t - 45^\circ) = 7{,}07\sin(2t - 45^\circ)$. Con senos la regla es la misma.
</details>

**11.** ¿Cuál es la frecuencia de media potencia de $H(\omega) = \dfrac{4}{2 + j\omega}$?

<details>
<summary>Ver respuesta</summary>

El máximo es $H(0) = 2$. $\lvert H\rvert = 2/\sqrt2$ cuando $\lvert 2 + j\omega\rvert = 2\sqrt2$, es decir, $\omega = 2$ rad/s.
</details>

**12.** Expresa en dB una ganancia de amplitud $\lvert H\rvert = 0{,}05$.

<details>
<summary>Ver respuesta</summary>

$20\log_{10}(0{,}05) = -26{,}0$ dB.
</details>

**13.** Un amplificador tiene una ganancia de 40 dB. ¿Por cuánto multiplica la amplitud? ¿Y la potencia?

<details>
<summary>Ver respuesta</summary>

La amplitud por $10^{40/20} = 100$ y la potencia por $10^{40/10} = 10\,000$.
</details>

**14.** Un sistema con $H(\omega) = \dfrac{3 + j\omega}{1 + j\omega}$ recibe la entrada constante $f(t) = 5$. ¿Cuál es la salida?

<details>
<summary>Ver respuesta</summary>

$H(0) = 3$, así que $y(t) = 15$.
</details>

**15.** Un sistema convierte $\cos(5t)$ en $0{,}8\cos(5t) + 0{,}1\cos(15t)$. ¿Puede ser LTI?

<details>
<summary>Ver respuesta</summary>

No. La salida contiene una frecuencia (15 rad/s) que no estaba en la entrada, y un sistema LTI no puede crear frecuencias nuevas.
</details>

### Entradas multifrecuencia

**16.** Un sistema con $H(\omega) = \dfrac{1}{1 + j\omega}$ recibe $f(t) = 2 + \cos(t)$. ¿Cuál es $y(t)$?

<details>
<summary>Ver respuesta</summary>

$H(0) = 1$ y $H(1) = 0{,}707\angle -45^\circ$, así que $y(t) = 2 + 0{,}707\cos(t - 45^\circ)$.
</details>

**17.** Por un capacitor de 0,25 F circula $i(t) = \cos(2t) + \cos(8t)$ A. Encuentra el voltaje $v(t)$.

<details>
<summary>Ver respuesta</summary>

$H(\omega) = \dfrac{1}{j0{,}25\omega} = \dfrac{4}{\omega}\angle -90^\circ$. $H(2) = 2\angle -90^\circ$ y $H(8) = 0{,}5\angle -90^\circ$, así que $v(t) = 2\cos(2t - 90^\circ) + 0{,}5\cos(8t - 90^\circ)$ V. El capacitor atenúa las frecuencias altas.
</details>

**18.** ¿Por qué no se puede usar un solo valor de $H$ para una entrada $\cos(t) + \cos(10t)$?

<details>
<summary>Ver respuesta</summary>

Porque $H$ depende de la frecuencia: cada componente tiene su propia ganancia $\lvert H(\omega_n)\rvert$ y su propio desfase $\angle H(\omega_n)$. Hay que evaluar $H(1)$ y $H(10)$ por separado y sumar.
</details>

### Resonancia y sistemas no disipativos

**19.** Un RLC serie (salida = corriente) tiene $L = 2$ H, $C = 0{,}5$ F y $R = 0{,}5$ Ω. ¿Cuánto valen $\omega_0$ y $H(\omega_0)$?

<details>
<summary>Ver respuesta</summary>

$\omega_0 = 1/\sqrt{LC} = 1$ rad/s y $H(\omega_0) = 1/R = 2$ S.
</details>

**20.** ¿Qué le pasa a $H(\omega_0)$ en un RLC serie si $R \to 0$, y por qué deja de ser útil?

<details>
<summary>Ver respuesta</summary>

$H(\omega_0) = 1/R \to \infty$. Sin resistencia el sistema no es disipativo: las oscilaciones naturales no se apagan y no existe un estado estacionario, así que $H(\omega)$ no describe la respuesta en $\omega_0$.
</details>

---

← [Anterior: Sistemas resonantes y no disipativos](C05-5-Sistemas-resonantes-y-no-disipativos) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Capítulo 6 →](C06-Indice)
