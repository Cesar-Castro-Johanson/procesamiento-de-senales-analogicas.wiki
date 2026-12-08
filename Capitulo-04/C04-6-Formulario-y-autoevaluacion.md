# Cap. 4 · 6. Formulario y autoevaluación

← [Anterior: Resonancia](C04-5-Resonancia) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Capítulo 5 →](C05-Indice)

## Formulario del Capítulo 4

### Fasores

| Concepto | Fórmula |
|---|---|
| Cosinusoide y su fasor | $\lvert F\rvert\cos(\omega t + \theta) = \mathrm{Re}\lbrace F e^{j\omega t}\rbrace \;\leftrightarrow\; F = \lvert F\rvert\angle\theta$ |
| Seno | $\lvert F\rvert\sin(\omega t + \phi) \;\leftrightarrow\; \lvert F\rvert\angle(\phi - 90^\circ)$ |
| Frecuencia y periodo | $\omega = 2\pi f$, $\;T = 2\pi/\omega$ |
| Superposición (misma $\omega$) | $k_1 f_1 + k_2 f_2 \;\leftrightarrow\; k_1F_1 + k_2F_2$ |
| Derivada | $\dfrac{d^n f}{dt^n} \;\leftrightarrow\; (j\omega)^n F$ |
| KVL y KCL | $\sum V_{\text{caída}} = \sum V_{\text{subida}}$, $\;\sum I_{\text{entran}} = \sum I_{\text{salen}}$ |

### Impedancia

| Elemento | Impedancia | Fase de $V$ respecto de $I$ |
|---|---|---|
| Resistor | $R$ | en fase |
| Inductor | $j\omega L$ | adelanta 90° |
| Capacitor | $\dfrac{1}{j\omega C} = -\dfrac{j}{\omega C}$ | atrasa 90° |

| Concepto | Fórmula |
|---|---|
| Ley de Ohm fasorial | $V = ZI$ |
| Resistencia y reactancia | $Z = R + jX$ |
| Admitancia | $Y = 1/Z$ (S) |
| Serie / paralelo | $Z_s = Z_1 + Z_2$, $\;Z_p = \dfrac{Z_1Z_2}{Z_1 + Z_2}$ |
| Divisor de voltaje | $V_1 = V\dfrac{Z_1}{Z_1 + Z_2}$ |
| Divisor de corriente | $I_1 = I\dfrac{Z_2}{Z_1 + Z_2}$ |
| Thevenin | $V = V_T - Z_T I$, $\;Z_T = V_T/I_N$ |

### Potencia

| Concepto | Fórmula |
|---|---|
| Potencia promedio | $P = \frac12\mathrm{Re}\lbrace VI^{\ast}\rbrace = \frac12\lvert V\rvert\lvert I\rvert\cos(\theta_V - \theta_I)$ |
| Resistor | $P = \dfrac{R\lvert I\rvert^2}{2} = \dfrac{\lvert V\rvert^2}{2R} = RI_{\text{rms}}^2 = \dfrac{V_{\text{rms}}^2}{R}$ |
| Valores rms | $I_{\text{rms}} = \lvert I\rvert/\sqrt2$, $\;V_{\text{rms}} = \lvert V\rvert/\sqrt2$ |
| L y C | $P = 0$ |
| Señal $A\cos(\omega t + \theta)$ en 1 Ω | $P = A^2/2$ |
| Carga adaptada | $Z_L = Z_T^{\ast}$ |
| Potencia disponible | $P_a = \dfrac{\lvert V_T\rvert^2}{8R_T}$ |

### Resonancia

| Concepto | Fórmula |
|---|---|
| Frecuencia de resonancia | $\omega_0 = \dfrac{1}{\sqrt{LC}}$, $\;f_0 = \dfrac{1}{2\pi\sqrt{LC}}$ |
| RLC serie | $Z_s = R + j\left(\omega L - \dfrac{1}{\omega C}\right)$; en $\omega_0$: $Z_s = R$ (L y C = corto) |
| RLC paralelo | $\dfrac{1}{Z_p} = \dfrac{1}{R} + j\left(\omega C - \dfrac{1}{\omega L}\right)$; en $\omega_0$: $Z_p = R$ (L y C = abierto) |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Fasor | phasor |
| Cosinusoide | co-sinusoid |
| Amplitud | amplitude |
| Desfase, corrimiento de fase | phase shift |
| Frecuencia angular | radian frequency |
| Periodo | period |
| Adelantar / atrasar | lead / lag |
| Estado estacionario sinusoidal | sinusoidal steady state |
| Impedancia | impedance |
| Reactancia | reactance |
| Admitancia | admittance |
| Conductancia / susceptancia | conductance / susceptance |
| Método fasorial | phasor method |
| Potencia instantánea | instantaneous power |
| Potencia promedio | average power |
| Valor rms, valor eficaz | rms (effective) value |
| Potencia disponible | available power |
| Carga adaptada | matched load |
| Resonancia | resonance |
| Frecuencia de resonancia | resonant frequency |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Fasores

**1.** ¿Cuál es el fasor de $f(t) = 6\cos(4t - 60^\circ)$ y cuál es su periodo?

<details>
<summary>Ver respuesta</summary>

$F = 6\angle -60^\circ$ y $T = 2\pi/4 = \pi/2 \approx 1{,}57$ s.
</details>

**2.** ¿Cuál es el fasor de $g(t) = -2\sin(3t)$?

<details>
<summary>Ver respuesta</summary>

$-2\sin(3t) = 2\cos(3t + 90^\circ)$, así que $G = 2\angle 90^\circ = j2$.
</details>

**3.** Una señal de frecuencia $\omega = 10$ rad/s tiene fasor $1 + j$. Escríbela en el tiempo.

<details>
<summary>Ver respuesta</summary>

$1 + j = \sqrt2\angle 45^\circ$, así que la señal es $\sqrt2\cos(10t + 45^\circ)$.
</details>

**4.** Escribe $3\cos(2t) + 4\sin(2t)$ como un solo coseno.

<details>
<summary>Ver respuesta</summary>

Fasores: $3$ y $-j4$. Suma: $3 - j4 = 5\angle -53{,}13^\circ$, es decir $5\cos(2t - 53{,}13^\circ)$.
</details>

**5.** Halla la solución de estado estacionario de $\dfrac{dy}{dt} + 2y = 4\cos(2t)$.

<details>
<summary>Ver respuesta</summary>

$(j2 + 2)Y = 4 \Rightarrow Y = \dfrac{4}{2 + j2} = 1 - j = \sqrt2\angle -45^\circ$, así que $y(t) = \sqrt2\cos(2t - 45^\circ)$.
</details>

### Impedancia y análisis

**6.** A $\omega = 1000$ rad/s, ¿cuánto valen las impedancias de un inductor de 2 mH y de un capacitor de 50 µF?

<details>
<summary>Ver respuesta</summary>

$Z_L = j1000 \cdot 0{,}002 = j2\,\Omega$ y $Z_C = \dfrac{1}{j1000 \cdot 50\times10^{-6}} = -j20\,\Omega$.
</details>

**7.** ¿Qué pasa con la impedancia de un capacitor si la frecuencia se duplica?

<details>
<summary>Ver respuesta</summary>

Su módulo $1/(\omega C)$ se reduce **a la mitad**. A frecuencias muy altas el capacitor se parece a un corto.
</details>

**8.** Una fuente de 10 V (fasor) alimenta en serie 4 Ω y $j3\,\Omega$. ¿Cuál es la corriente?

<details>
<summary>Ver respuesta</summary>

$I = \dfrac{10}{4 + j3} = \dfrac{10}{5\angle 36{,}87^\circ} = 2\angle -36{,}87^\circ$ A.
</details>

**9.** En un capacitor, ¿quién adelanta a quién, el voltaje o la corriente?

<details>
<summary>Ver respuesta</summary>

La **corriente adelanta** al voltaje en 90° (o, lo que es lo mismo, el voltaje atrasa a la corriente).
</details>

**10.** En un divisor de voltaje fasorial, ¿se cumple $\lvert V_1\rvert + \lvert V_2\rvert = \lvert V\rvert$?

<details>
<summary>Ver respuesta</summary>

**En general no.** La KVL vale para los fasores ($V_1 + V_2 = V$), pero las amplitudes solo se suman si $V_1$ y $V_2$ están en fase.
</details>

### Potencia

**11.** Un elemento tiene $V = 10\angle 30^\circ$ V e $I = 2\angle -30^\circ$ A. ¿Qué potencia promedio absorbe?

<details>
<summary>Ver respuesta</summary>

$P = \frac12 \cdot 10 \cdot 2 \cdot \cos(60^\circ) = 5$ W.
</details>

**12.** Por un resistor de 8 Ω circula $i(t) = 3\cos(\omega t)$ A. ¿Cuál es la potencia promedio y la corriente rms?

<details>
<summary>Ver respuesta</summary>

$P = \dfrac{8 \cdot 3^2}{2} = 36$ W e $I_{\text{rms}} = 3/\sqrt2 \approx 2{,}12$ A.
</details>

**13.** ¿Cuánta potencia promedio absorbe un inductor ideal? ¿Por qué?

<details>
<summary>Ver respuesta</summary>

**Cero.** Su voltaje y su corriente están desfasados 90°, así que $\cos(\theta_V - \theta_I) = 0$: toma energía durante medio ciclo y la devuelve durante el otro.
</details>

**14.** Un tomacorriente es de 120 V rms. ¿Cuál es su voltaje pico?

<details>
<summary>Ver respuesta</summary>

$\sqrt2 \cdot 120 \approx 170$ V.
</details>

**15.** Una red tiene $V_T = 12$ V y $Z_T = 3 + j4\,\Omega$. ¿Qué carga recibe la máxima potencia y cuánto vale esa potencia?

<details>
<summary>Ver respuesta</summary>

La carga adaptada $Z_L = Z_T^{\ast} = 3 - j4\,\Omega$, que recibe $P_a = \dfrac{12^2}{8 \cdot 3} = 6$ W.
</details>

### Resonancia

**16.** ¿Cuál es la frecuencia de resonancia de $L = 1$ mH y $C = 1\,\mu$F?

<details>
<summary>Ver respuesta</summary>

$\omega_0 = \dfrac{1}{\sqrt{10^{-3}\cdot10^{-6}}} \approx 31\,623$ rad/s, es decir $f_0 \approx 5{,}03$ kHz.
</details>

**17.** Un RLC serie con $R = 10\,\Omega$ se alimenta con 20 V (fasor) a su frecuencia de resonancia. ¿Cuál es la corriente?

<details>
<summary>Ver respuesta</summary>

En resonancia $Z_s = R$, así que $I = 20/10 = 2$ A, en fase con la fuente.
</details>

**18.** ¿Qué impedancia presenta un RLC paralelo a su frecuencia de resonancia?

<details>
<summary>Ver respuesta</summary>

$Z_p = R$: la combinación de L y C en paralelo se comporta como un **abierto**.
</details>

**19.** ¿Por qué un circuito RC sin fuentes no puede tener oscilaciones sostenidas, pero un LC sí?

<details>
<summary>Ver respuesta</summary>

El RC es **disipativo**: el resistor convierte la energía en calor y $R + \frac{1}{j\omega C}$ nunca es cero. El LC **no** disipa, y a $\omega_0$ su impedancia total es cero, así que la energía va y viene entre L y C.
</details>

**20.** En un RLC serie en resonancia, ¿pueden los voltajes de L y C superar al de la fuente?

<details>
<summary>Ver respuesta</summary>

**Sí.** Valen $\pm j\omega_0 L\,I$, que puede ser mucho mayor que $V = RI$ si $\omega_0 L \gg R$. No se viola la KVL porque $V_L + V_C = 0$.
</details>

---

← [Anterior: Resonancia](C04-5-Resonancia) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Capítulo 5 →](C05-Indice)
