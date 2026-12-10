# Cap. 12 · 6. Otros filtros y transformaciones de frecuencia

← [Anterior: Implementación en cascada](C12-5-Implementacion-en-cascada) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Formulario y autoevaluación →](C12-7-Formulario-y-autoevaluacion)

---

## 6.1 Butterworth no es la única opción

La cascada de secciones de 2º orden no obliga a usar los polos de Butterworth. Otras ubicaciones de polos en el LHP dan otras familias de filtros, cada una con su compromiso:

| Familia | Banda de paso | Banda de rechazo | Caída cerca del corte | Linealidad de fase |
|---|---|---|---|---|
| **Butterworth** | máximamente plana | monótona | moderada | buena |
| **Chebyshev tipo I** | con rizado | monótona | más rápida | peor |
| **Chebyshev tipo II** (inverso) | plana | con rizado (ceros) | más rápida | intermedia |
| **Elíptico** (Cauer) | con rizado | con rizado (ceros) | la más rápida para un orden dado | la peor |

En las fórmulas de diseño, el término $(\omega/\Omega)^{2n}$ de Butterworth se reemplaza por polinomios de Chebyshev (Chebyshev) o por funciones elípticas de Jacobi (elíptico). El álgebra es tediosa, así que en la práctica se diseña con software.

![Comparación de familias de filtros de orden 4](Capitulo-12/images/fig19_familias_de_filtros.svg)

*Figura 1. Pasabajos de orden 4. En Butterworth, $\Omega$ es el corte de −3 dB. En Chebyshev I y en el elíptico, $\Omega$ es el borde de la banda de paso con 1 dB de rizado. En Chebyshev II, la banda de rechazo (−40 dB) empieza en $2\Omega$.*

Con el **mismo orden**, el elíptico cae de 0 a −40 dB en un intervalo de frecuencias mucho más corto que el Butterworth. A cambio, tiene rizado en ambas bandas y una fase menos lineal. Un Butterworth necesitaría un orden bastante mayor para igualar esa selectividad.

## 6.2 Transformación pasabajos → pasaaltos

Los pasaaltos y pasabanda se diseñan partiendo de un **prototipo pasabajos** con corte $\Omega$ y aplicando un **cambio de variable**. Para obtener un pasaaltos con corte $\omega_h$:

$$s \;\longrightarrow\; \frac{\Omega\,\omega_h}{s}.$$

La transformación lleva $\omega = 0$ a $\omega = \infty$ y viceversa, y lleva el corte $\Omega$ al nuevo corte $\omega_h$.

> **Ejemplo 1.** El prototipo de 1er orden $\dfrac{\Omega}{s+\Omega}$ se transforma en
>
> $$\frac{\Omega}{\frac{\Omega\omega_h}{s}+\Omega} = \frac{s}{s+\omega_h},$$
>
> que es el pasaaltos RC conocido.

> **Ejemplo 2 (pasaaltos de 3er orden para eliminar retumbe).** Se quiere un filtro de 80 Hz que elimine el ruido de baja frecuencia de un micrófono (golpes, viento, vibración del pie). Partimos del Butterworth de 3er orden:
>
> $$\hat H_{LP}(s) = \frac{\Omega}{s+\Omega}\cdot\frac{\Omega^2}{s^2+\Omega s+\Omega^2}.$$
>
> El segundo factor se transforma así:
>
> $$\frac{\Omega^2}{\frac{\Omega^2\omega_h^2}{s^2}+\frac{\Omega^2\omega_h}{s}+\Omega^2} = \frac{s^2}{s^2+\omega_h s+\omega_h^2}.$$
>
> Con $\omega_h = 2\pi\cdot 80 \approx 502{,}7$ rad/s:
>
> $$\hat H_{HP}(s) = \frac{s}{s+502{,}7}\cdot\frac{s^2}{s^2+502{,}7\,s+252\,662}.$$
>
> El resultado no depende de $\Omega$ y la sección de 2º orden conserva $Q = 1$. En el circuito Sallen-Key esto equivale a **intercambiar resistencias y capacitores**.

## 6.3 Transformación pasabajos → pasabanda

Para un pasabanda con bordes de 3 dB en $\omega_l$ y $\omega_u$:

$$s \;\longrightarrow\; \Omega\,\frac{s^2+\omega_l\omega_u}{s\,(\omega_u-\omega_l)}.$$

- El **orden se duplica**: un prototipo de orden $n$ da un pasabanda de orden $2n$.
- El centro de la banda es la **media geométrica** $\omega_o = \sqrt{\omega_l\omega_u}$.
- La respuesta es simétrica en escala **logarítmica** de frecuencia, no en escala lineal.

> **Ejemplo 3 (banda telefónica).** Partimos del prototipo de 1er orden $\Omega/(s+\Omega)$ con $f_l = 300$ Hz y $f_u = 3400$ Hz. Sea $B = \omega_u - \omega_l$. Entonces
>
> $$\frac{\Omega}{\Omega\frac{s^2+\omega_l\omega_u}{sB}+\Omega} = \frac{B\,s}{s^2 + B\,s + \omega_l\omega_u}.$$
>
> Es exactamente el pasabanda de 2º orden de la [Página 3](C12-3-Sistemas-de-segundo-orden-y-factor-Q), con
>
> - $2\alpha = B = 2\pi\cdot 3100 \approx 19\,478$ rad/s;
> - $\omega_o^2 = \omega_l\omega_u \approx 4{,}027\times 10^7$, es decir, $f_o = \sqrt{300\cdot 3400} \approx 1010$ Hz (no 1850 Hz, que sería el promedio aritmético);
> - $Q = f_o/(f_u-f_l) \approx 1010/3100 \approx 0{,}33$, un pasabanda ancho y sobreamortiguado.

![Transformaciones a pasaaltos y pasabanda](Capitulo-12/images/fig20_transformaciones.svg)

*Figura 2. A partir de un prototipo Butterworth de orden 4: pasaaltos con $f_h = 80$ Hz y pasabanda de 300 a 3400 Hz (orden 8). En escala logarítmica, la forma del pasabanda es simétrica.*

Como el cambio de variable es no lineal en $s$, el eje de frecuencias se **estira o comprime de forma no uniforme**. La respuesta transformada toma exactamente los mismos valores que la del prototipo, pero en otras frecuencias. Los cortes de −3 dB caen justo donde se pidió.

## 6.4 Diseño con software

Los programas de diseño hacen todo el proceso en una sola instrucción: diseñan el prototipo, aplican la transformación y entregan los coeficientes. Por ejemplo, en Python con SciPy:

```python
import numpy as np
from scipy import signal

# Butterworth pasabajos analógico de orden 5, corte 3 kHz (en rad/s)
b, a = signal.butter(5, 2*np.pi*3000, btype='low', analog=True)

# Pasaaltos de 3er orden a 80 Hz y pasabanda 300–3400 Hz (orden 2·4 = 8)
b_hp, a_hp = signal.butter(3, 2*np.pi*80, btype='high', analog=True)
b_bp, a_bp = signal.butter(4, [2*np.pi*300, 2*np.pi*3400], btype='band', analog=True)

# Otras familias: Chebyshev I (1 dB de rizado) y elíptico (1 dB / 40 dB)
b_c1, a_c1 = signal.cheby1(4, 1, 1.0, analog=True)
b_el, a_el = signal.ellip(4, 1, 40, 1.0, analog=True)

# Polos (para agrupar en secciones de 2º orden) y respuesta en frecuencia
z, p, k = signal.tf2zpk(b, a)
w, h = signal.freqs(b, a, worN=np.logspace(3, 6, 500))
```

El denominador `a_hp` coincide con $(s+502{,}7)(s^2+502{,}7s+252\,662)$, que es el resultado del Ejemplo 2. El pasabanda tiene −3,01 dB exactamente en 300 Hz y en 3400 Hz.

> **Conexión con acústica/audio.** Un ecualizador de consola usa todas estas piezas. El filtro HPF del canal es un pasaaltos Butterworth de 2º o 3er orden entre 80 y 100 Hz. Las bandas semiparamétricas son pasabandas de 2º orden con $Q$ ajustable. Los filtros de banda de octava y de tercio de octava de un analizador (norma IEC 61260) se implementan habitualmente como pasabandas obtenidos por transformación desde un prototipo Butterworth de orden 3. Por eso su forma es simétrica en escala logarítmica.

---

← [Anterior: Implementación en cascada](C12-5-Implementacion-en-cascada) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Formulario y autoevaluación →](C12-7-Formulario-y-autoevaluacion)
