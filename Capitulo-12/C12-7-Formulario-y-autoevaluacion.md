# Cap. 12 · 7. Formulario y autoevaluación

← [Anterior: Otros filtros y transformaciones](C12-6-Otros-filtros-y-transformaciones) | [Índice del Cap. 12](C12-Indice)

## Formulario del Capítulo 12

### Filtros ideales

| Concepto | Fórmula |
|---|---|
| Sin distorsión | $H(\omega) = Ke^{-j\omega t_o}$ en la banda de paso; $\;y(t) = Kf(t - t_o)$ |
| Pasabajos ideal | $H(\omega) = K\,\mathrm{rect}(\omega/2\Omega)e^{-j\omega t_o} \leftrightarrow h(t) = \frac{K\Omega}{\pi}\mathrm{sinc}(\Omega(t - t_o))$ (no causal) |
| No dispersivo | fase lineal solo en la banda de paso, sin pasar por el origen |
| AM por filtro no dispersivo | $m(t)\cos(\omega_c t) \rightarrow m(t - t_o)\cos(\omega_c t)$ |
| Retardo de grupo / de fase | $\tau_g = -\frac{d\angle H}{d\omega}$; $\;\tau_p = -\frac{\angle H(\omega_c)}{\omega_c}$ |

### Secciones activas

| Concepto | Fórmula |
|---|---|
| Pasabajos activo de 1er orden | $\hat H_a(s) = \frac{K/RC}{s + 1/RC}$, $\;K = 1 + \frac{R_1}{R_2}$ |
| Sallen-Key pasabajos | $\hat H_b(s) = \frac{K\omega_o^2}{s^2 + 2\alpha s + \omega_o^2}$ |
| Parámetros Sallen-Key | $\omega_o = \frac{1}{\sqrt{R_3R_4C_1C_2}}$; $\;\alpha = \frac{1}{2R_3C_1} + \frac{1}{2R_4C_1} + \frac{1 - K}{2R_4C_2}$ |
| Diseño con $K = 1$ y $R_3 = R_4 = R$ | $C_1 = \frac{2Q}{R\omega_o}$; $\;C_2 = \frac{1}{2QR\omega_o}$; $\;C_1/C_2 = 4Q^2$ |

### Sistemas de 2º orden y Q

| Concepto | Fórmula |
|---|---|
| Polinomio característico | $P(s) = s^2 + 2\alpha s + \omega_o^2$; $\;p_{1,2} = -\alpha \pm \sqrt{\alpha^2 - \omega_o^2}$ |
| Factor de calidad | $Q = \frac{\omega_o}{2\alpha}$ |
| Tipo de respuesta | $Q > \frac12$ sub-, $\;Q = \frac12$ críticamente, $\;Q < \frac12$ sobreamortiguado |
| Pasabanda de 2º orden | $H(\omega) = \frac{2\alpha\omega}{2\alpha\omega + j(\omega^2 - \omega_o^2)}$; ancho de 3 dB $= 2\alpha$ |
| Frecuencias de 3 dB | $\omega_{u,l} = \pm\alpha + \sqrt{\alpha^2 + \omega_o^2}$; $\;\omega_u\omega_l = \omega_o^2$ |
| Energía ($Q \gg 1$) | $Q \approx 2\pi\cdot\frac{\text{energía almacenada}}{\text{energía disipada por ciclo}}$ |
| Conteo ($Q \gg 1$) | $Q \approx$ ciclos en $\pi/\alpha$ (envolvente al 4,3 %) |

### Butterworth

| Concepto | Fórmula |
|---|---|
| Amplitud | $\lvert H(\omega)\rvert = 1/\sqrt{1 + (\omega/\Omega)^{2n}}$; $-3$ dB en $\Omega$; $-20n$ dB/década |
| Orden mínimo | atenuación $A$ dB en $\omega_s$: $\;n \geq \frac{\log_{10}(10^{A/10} - 1)}{2\log_{10}(\omega_s/\Omega)}$ |
| Polos | $p_m = \Omega\angle 90^{\circ}(1 + \frac{m}{n})$, $\;m = 1, 3, \ldots < 2n$; separación $180^{\circ}/n$ |
| Ganancia DC unitaria | $\hat H(s) = \Omega^n/\prod(s - p_m)$ |
| Sección de 2º orden | $\frac{\Omega^2}{s^2 + 2\Omega\sin(\frac{\pi m}{2n})s + \Omega^2}$, $\;Q_m = \frac{1}{2\sin(\pi m/2n)}$ |
| $n$ impar | además, un factor $\frac{\Omega}{s + \Omega}$ |

### Transformaciones de frecuencia

| Transformación | Sustitución en el prototipo pasabajos (corte $\Omega$) |
|---|---|
| Pasabajos → pasaaltos | $s \rightarrow \frac{\Omega\omega_h}{s}$ |
| Pasabajos → pasabanda | $s \rightarrow \Omega\frac{s^2 + \omega_l\omega_u}{s(\omega_u - \omega_l)}$; centro $\sqrt{\omega_l\omega_u}$; orden $2n$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Banda de paso / de rechazo | passband / stopband |
| Filtro sin distorsión | distortionless filter |
| Filtro no dispersivo | nondispersive filter |
| Retardo de grupo / de fase | group delay / phase delay |
| Filtro activo | active filter |
| Circuito Sallen-Key | Sallen-Key circuit |
| Seguidor de voltaje | voltage follower |
| Factor de calidad | quality factor (Q) |
| Coeficiente de amortiguamiento | damping coefficient |
| Frecuencia de resonancia no amortiguada | undamped resonance frequency |
| Sub- / sobre- / críticamente amortiguado | underdamped / overdamped / critically damped |
| Ancho de banda de 3 dB | 3-dB bandwidth |
| Frecuencia central | center frequency |
| Máximamente plano | maximally flat |
| Filtro Butterworth | Butterworth filter |
| Rizado | ripple |
| Filtro elíptico | elliptic (Cauer) filter |
| Implementación en cascada / paralelo | cascade / parallel implementation |
| Prototipo pasabajos | low-pass prototype |
| Transformación de frecuencia | frequency transformation |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Filtros ideales

**1.** ¿Por qué ningún circuito puede implementar un pasabajos ideal $K\,\mathrm{rect}(\omega/2\Omega)e^{-j\omega t_o}$, por grande que sea $t_o$?

<details>
<summary>Ver respuesta</summary>

Porque su respuesta al impulso es una sinc, $h(t) = \frac{K\Omega}{\pi}\mathrm{sinc}(\Omega(t - t_o))$, que no se anula para $t < 0$. El sistema sería no causal. Aumentar $t_o$ reduce la parte con $t<0$, pero nunca la elimina.
</details>

**2.** Una señal AM $m(t)\cos(\omega_c t)$ pasa por un filtro sin distorsión y por uno no dispersivo, ambos con retardo $t_o$. ¿En qué se parecen y en qué difieren las salidas?

<details>
<summary>Ver respuesta</summary>

Las dos tienen la misma envolvente retardada, $m(t - t_o)$. El sin distorsión también retarda la portadora: $m(t - t_o)\cos(\omega_c(t - t_o))$. El no dispersivo deja la portadora sin retardo: $m(t - t_o)\cos(\omega_c t)$.
</details>

**3.** En la banda de paso de un filtro, la fase es $\angle H(\omega) = -0{,}002\,\omega$ rad. ¿Cuál es el retardo de grupo? ¿Es un filtro sin distorsión o no dispersivo?

<details>
<summary>Ver respuesta</summary>

$\tau_g = -d\angle H/d\omega = 2$ ms. Como la recta pasa por el origen, el retardo de fase también es 2 ms: es (en la banda de paso) un filtro sin distorsión.
</details>

### Filtros activos de 1er y 2º orden

**4.** Un pasabajos activo de 1er orden tiene $R = 22$ kΩ, $C = 4{,}7$ nF, $R_1 = 30$ kΩ y $R_2 = 10$ kΩ. Halla $f_c$ y la ganancia de continua.

<details>
<summary>Ver respuesta</summary>

$f_c = \frac{1}{2\pi RC} = \frac{1}{2\pi\cdot 22\,000\cdot 4{,}7\times10^{-9}} \approx 1539$ Hz. La ganancia es $K = 1 + 30/10 = 4$ (≈ 12 dB).
</details>

**5.** ¿Por qué se usan secciones activas (con op-amp) para implementar filtros en cascada, y no simplemente RC pasivos en serie?

<details>
<summary>Ver respuesta</summary>

Porque cada etapa pasiva carga a la anterior y la función total no es el producto de las individuales. El op-amp casi no toma corriente de entrada y tiene salida de baja impedancia. Así cada sección funciona igual que aislada y $\hat H = \hat H_1\hat H_2\cdots$.
</details>

**6.** Un Sallen-Key con $K = 1$ tiene $R_3 = R_4 = 20$ kΩ, $C_1 = 10$ nF y $C_2 = 2{,}5$ nF. Calcula $\omega_o$, $\alpha$ y $Q$.

<details>
<summary>Ver respuesta</summary>

$\omega_o = \frac{1}{2\times10^4\sqrt{10\cdot 2{,}5}\times10^{-9}} = \frac{1}{2\times10^4\cdot 5\times10^{-9}} = 10^4$ rad/s. Además, $\alpha = \frac{1}{RC_1} = \frac{1}{2\times10^{-4}} = 5000$ s⁻¹. Por lo tanto, $Q = \frac{10^4}{2\cdot 5000} = 1$.
</details>

**7.** En un Sallen-Key con $C_1$, $C_2$ y las resistencias fijas, ¿qué ocurre con $Q$ al aumentar la ganancia $K$? ¿Hay algún límite?

<details>
<summary>Ver respuesta</summary>

El término $\frac{1 - K}{2R_4C_2}$ se vuelve más negativo, $\alpha$ disminuye y $Q$ aumenta. Si $K$ es tan grande que $\alpha \leq 0$, los polos llegan al eje $j\omega$ o pasan al RHP y el circuito oscila (deja de ser estable).
</details>

### Sistemas de 2º orden y Q

**8.** Para $P(s) = s^2 + 50s + 10^4$, halla $\omega_o$, $\alpha$, $Q$ y el tipo de respuesta a entrada cero.

<details>
<summary>Ver respuesta</summary>

$\omega_o = 100$ rad/s y $2\alpha = 50$, así que $\alpha = 25$ s⁻¹ y $Q = \frac{100}{50} = 2$. Es subamortiguado, con polos $-25 \pm j96{,}8$.
</details>

**9.** Para $P(s) = s^2 + 300s + 10^4$, halla $Q$ y los polos.

<details>
<summary>Ver respuesta</summary>

$\omega_o = 100$ y $\alpha = 150$, por lo que $Q = \frac{100}{300} = \frac13 < \frac12$: sobreamortiguado. Los polos son $-150 \pm\sqrt{150^2 - 100^2} = -150 \pm 111{,}8$, es decir, $-38{,}2$ y $-261{,}8$. Su producto es $10^4 = \omega_o^2$.
</details>

**10.** Un pasabanda de 2º orden está centrado en 2 kHz y tiene un ancho de banda de 3 dB de 250 Hz. ¿Cuánto valen $Q$ y $\alpha$?

<details>
<summary>Ver respuesta</summary>

$Q = 2000/250 = 8$. El ancho de banda en rad/s es $2\alpha = 2\pi\cdot 250$, así que $\alpha = \pi\cdot 250 \approx 785$ s⁻¹.
</details>

**11.** Un resonador almacena 4 mJ y pierde 0,2 mJ en cada ciclo de oscilación. Estima su $Q$.

<details>
<summary>Ver respuesta</summary>

$Q \approx 2\pi\cdot\frac{4}{0{,}2} = 40\pi \approx 126$.
</details>

**12.** La oscilación libre de un sistema a 50 Hz muestra unos 25 ciclos visibles antes de desaparecer. Estima $Q$ y $\alpha$.

<details>
<summary>Ver respuesta</summary>

Por la interpretación de conteo, $Q \approx 25$. Entonces $\alpha = \frac{\omega_o}{2Q} = \frac{2\pi\cdot 50}{50} \approx 6{,}3$ s⁻¹, y la oscilación dura ≈ $\pi/\alpha = 0{,}5$ s, es decir, 25 períodos de 20 ms.
</details>

### Butterworth

**13.** ¿Cuánto vale $\lvert H\rvert$ de un Butterworth en $\omega = \Omega$ para $n = 2$ y para $n = 9$? ¿Y la atenuación en $\omega = 10\Omega$ con $n = 3$?

<details>
<summary>Ver respuesta</summary>

En $\omega = \Omega$ vale siempre $1/\sqrt2$ (−3 dB), sea cual sea $n$. En $10\Omega$ con $n = 3$: $10\log_{10}(1 + 10^6) \approx 60$ dB de atenuación (−20 dB/década por cada orden).
</details>

**14.** ¿Qué orden mínimo necesita un Butterworth para atenuar al menos 30 dB a una frecuencia $3\Omega$?

<details>
<summary>Ver respuesta</summary>

$n \geq \frac{\log_{10}(10^3 - 1)}{2\log_{10}3} \approx 3{,}14$, así que $n = 4$. Comprobación: $n = 3$ da $10\log_{10}(1 + 3^6) \approx 28{,}6$ dB (no alcanza) y $n = 4$ da $\approx 38{,}2$ dB.
</details>

**15.** ¿Cuántos grados separan los polos de un Butterworth de orden 7? ¿Tiene algún polo real?

<details>
<summary>Ver respuesta</summary>

La separación es $180^{\circ}/7 \approx 25{,}7^{\circ}$. Sí: con $m = 7$ el ángulo es $90^{\circ}(1 + 1) = 180^{\circ}$, es decir, hay un polo real en $s = -\Omega$. Todo Butterworth de orden impar tiene un polo real, que da la sección de 1er orden.
</details>

**16.** ¿Por qué un Butterworth de orden alto necesita al menos una sección de $Q$ alto?

<details>
<summary>Ver respuesta</summary>

Porque el par de polos más cercano al eje $j\omega$ tiene $Q = 1/(2\sin(\pi/2n))$, que crece con $n$. Su pico de amplitud cerca de $\Omega$ compensa la caída temprana de las secciones de $Q$ bajo. Así el producto resulta plano hasta casi el corte.
</details>

**17.** Diseña un Butterworth de 2º orden a 500 Hz con Sallen-Key de ganancia unitaria y $R_3 = R_4 = 22$ kΩ.

<details>
<summary>Ver respuesta</summary>

$Q = 0{,}707$ y $\omega_o = 2\pi\cdot 500 \approx 3142$ rad/s. Entonces $C_1 = \frac{2Q}{R\omega_o} = \frac{1{,}414}{22\,000\cdot 3142} \approx 20{,}5$ nF y $C_2 = \frac{1}{2QR\omega_o} \approx 10{,}2$ nF. La razón es $C_1/C_2 = 4Q^2 = 2$.
</details>

### Otras familias y transformaciones

**18.** Transforma el prototipo $\frac{\Omega}{s + \Omega}$ en un pasaaltos con corte de 200 Hz.

<details>
<summary>Ver respuesta</summary>

Con $s \rightarrow \Omega\omega_h/s$: $\;\hat H(s) = \frac{s}{s + \omega_h}$, con $\omega_h = 2\pi\cdot 200 \approx 1257$ rad/s.
</details>

**19.** A partir del prototipo de 1er orden se quiere un pasabanda con bordes de 3 dB en 1 kHz y 4 kHz. ¿Cuál es su orden, su frecuencia central y su $Q$?

<details>
<summary>Ver respuesta</summary>

Es de orden 2, porque la transformación duplica el orden. La frecuencia central es la media geométrica, $f_o = \sqrt{1000\cdot 4000} = 2000$ Hz (no 2500 Hz). Su factor de calidad es $Q = 2000/3000 \approx 0{,}67$.
</details>

**20.** Para un mismo orden, ¿qué familia elegirías si importa sobre todo (a) la caída más abrupta, aceptando rizado, y (b) una banda de paso sin rizado y una fase lo más lineal posible?

<details>
<summary>Ver respuesta</summary>

(a) Elíptico: es la caída más rápida para un orden dado, con rizado en ambas bandas y la peor fase. (b) Butterworth: es máximamente plano y tiene mejor linealidad de fase que Chebyshev o elíptico.
</details>

---

← [Anterior: Otros filtros y transformaciones](C12-6-Otros-filtros-y-transformaciones) | [Índice del Cap. 12](C12-Indice)
