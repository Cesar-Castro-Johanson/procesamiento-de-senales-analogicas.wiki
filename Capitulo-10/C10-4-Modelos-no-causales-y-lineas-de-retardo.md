# Cap. 10 · 4. Modelos no causales y líneas de retardo

← [Anterior: Causalidad y sistemas LTIC](C10-3-Causalidad-y-sistemas-LTIC) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Formulario y autoevaluación →](C10-5-Formulario-y-autoevaluacion)

## ¿Para qué sirven los modelos no causales?

Aunque todo sistema que funciona **en tiempo real** es causal, los modelos no causales son muy útiles:

1. **Filtros ideales.** El pasabajos o el pasabanda ideales no se pueden construir, pero son la **meta** que se intenta aproximar con filtros reales (Capítulo 12). Hace falta poder describirlos matemáticamente.

2. **Señales espaciales.** En imágenes (cámaras, telescopios, tomografía, radar de apertura sintética), la variable es una **posición** $x$, no el tiempo, y el origen suele estar en el centro de la escena. Suavizar una imagen promediando cada punto con sus vecinos es un sistema LTI con $h(x) = \mathrm{rect}(x)$, que es "no causal" porque usa puntos a ambos lados.

3. **Procesamiento digital de señales grabadas.** Si toda la señal ya está almacenada, la salida "actual" puede usar muestras "futuras".

> **Ejemplo 1 (promedio centrado de tres muestras).** $y_n = \frac13(f_{n-1} + f_n + f_{n+1})$ usa la muestra siguiente, $f_{n+1}$, así que es no causal. Con $f_n = 0, 0, 3, 0, 0$, da $y_n = 0, 1, 1, 1, 0$: el pico se reparte en sus vecinos sin desplazarse en el tiempo.

> **Conexión con audio.** Los editores de audio aplican filtros "de fase cero" pasando la señal grabada hacia adelante y luego hacia atrás, algo imposible en tiempo real. Y los **limitadores con anticipación** (*look-ahead*) de mastering retrasan unos milisegundos la señal de salida para "ver el futuro" y bajar la ganancia **antes** de que llegue un pico.

## Líneas de retardo

El sistema

> $$h(t) = K\,\delta(t - t_o) \;\leftrightarrow\; H(\omega) = Ke^{-j\omega t_o} \qquad\Longrightarrow\qquad y(t) = K\,f(t - t_o)$$

es lineal, invariante, BIBO estable y, si $t_o \geq 0$, causal: es un sistema **LTIC**. Retrasa la entrada $t_o$ segundos y la escala por $K$. Es la **transmisión sin distorsión** del [Capítulo 7](C07-5-Respuesta-LTI-a-senales-de-energia).

### Cables (líneas de transmisión)

Un cable coaxial de longitud $L$ retrasa la señal $t_o = L/v$, donde $v$ es la velocidad de propagación en el cable (algo menor que $c = 3\times 10^8$ m/s). Idealmente $K = 1$; en la práctica $K < 1$ por las pérdidas.

> **Ejemplo 2.** Con $v = 2\times 10^8$ m/s:
>
> | Longitud del cable | Retardo $t_o = L/v$ |
> |---|---|
> | 2 m | 10 ns |
> | 200 m | 1 µs |
> | 20 km | 100 µs |
>
> En un cable de laboratorio el retardo es despreciable; en un enlace de decenas de km ya es comparable con la duración de las señales y hay que tenerlo en cuenta.

> **Ejemplo 3 (identificar la línea).** Se aplica $3u(t)$ a un cable y en el otro extremo se observa $2{,}4\,u(t - 5\ \mu\text{s})$.
>
> - Respuesta al escalón: $g(t) = 0{,}8\,u(t - 5\ \mu\text{s})$.
> - Derivando: $h(t) = 0{,}8\,\delta(t - 5\ \mu\text{s})$.
>
> Es una línea de retardo con $t_o = 5$ µs y $K = 0{,}8$ (en ese cable se pierde el 20 % de la amplitud).

Los circuitos con líneas de transmisión largas se llaman **distribuidos**; los formados por R, L y C "pequeños" (sin retardo de propagación apreciable) se llaman de **elementos concentrados**. Los distribuidos se estudian en electromagnetismo y en circuitos de RF.

### Retardos acústicos

El sonido en el aire viaja a unos 343 m/s, así que los retardos acústicos son mucho mayores que los eléctricos: 17,15 m equivalen a **50 ms**. En sonorización de recintos grandes, los altavoces de refuerzo ubicados a 34,3 m del escenario se retrasan electrónicamente unos **100 ms** para que su sonido llegue junto con el del sistema principal.

> **Ejemplo 4 (eco y filtro peine).** Un sonido directo más una reflexión 50 ms después, con la mitad de amplitud:
>
> $$h(t) = \delta(t) + 0{,}5\,\delta(t - 0{,}05) \quad\Longrightarrow\quad H(\omega) = 1 + 0{,}5\,e^{-j0{,}05\omega}$$
>
> - $\lvert H\rvert$ es **máximo**, $1{,}5$ (+3,5 dB), cuando el eco llega en fase: $f = 0, 20, 40, \ldots$ Hz.
> - $\lvert H\rvert$ es **mínimo**, $0{,}5$ (−6 dB), cuando llega en contrafase ($0{,}05\omega = \pi, 3\pi, \ldots$): $f = 10, 30, 50, \ldots$ Hz.
>
> ![Eco y filtro peine](Capitulo-10/images/fig06_eco_filtro_peine.svg)
>
> Esta respuesta con forma de **peine** (*comb filter*) aparece cada vez que una señal se suma con una copia retrasada de sí misma: un micrófono cerca del piso o de una pared, dos altavoces que emiten la misma señal a distintas distancias, o el efecto *flanger*. Cuanto menor es el retardo, más separadas están las "muescas".

---

← [Anterior: Causalidad y sistemas LTIC](C10-3-Causalidad-y-sistemas-LTIC) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Formulario y autoevaluación →](C10-5-Formulario-y-autoevaluacion)
