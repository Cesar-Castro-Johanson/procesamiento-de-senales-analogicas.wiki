# Cap. 9 · 5. Muestreo y reconstrucción de señales

← [Anterior: Transformada de señales de potencia](C09-4-Senales-de-potencia) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Formulario y autoevaluación →](C09-6-Formulario-y-autoevaluacion)

## El problema

Una computadora o una tarjeta de sonido no guarda $f(t)$ para todo $t$, sino solo sus **muestras** tomadas cada $T$ segundos:

$$f_n = f(nT), \qquad n = \ldots, -1, 0, 1, 2, \ldots$$

$T$ es el **intervalo de muestreo** y $1/T$ la **frecuencia de muestreo** (muestras por segundo). ¿Se puede recuperar **exactamente** $f(t)$ a partir de las muestras? Sí, si la señal tiene **banda limitada** y se muestrea suficientemente rápido.

## Criterio de Nyquist

Si $f(t)$ tiene **ancho de banda** $B$ Hz, es decir, $F(\omega) = 0$ para $\lvert\omega\rvert > 2\pi B$, entonces se puede reconstruir exactamente si

> $$T < \frac{1}{2B} \qquad\Longleftrightarrow\qquad \frac{1}{T} > 2B$$

La frecuencia de muestreo debe ser **mayor que el doble** de la frecuencia más alta de la señal: cada componente necesita más de dos muestras por periodo.

## Fórmula de reconstrucción

> $$f(t) = \sum_{n=-\infty}^{\infty}f(nT)\,\mathrm{sinc}\left(\frac{\pi}{T}(t - nT)\right)$$
>
> (con la sinc del libro, $\mathrm{sinc}(x) = \sin x/x$).

Cada muestra "lleva" una sinc centrada en su instante $nT$. La sinc vale 1 en su propio instante y 0 en todos los demás múltiplos de $T$, así que la suma pasa exactamente por las muestras y las **interpola** entre ellas.

![Reconstrucción con funciones sinc](Capitulo-09/images/fig11_reconstruccion_sinc.svg)

En la figura, la señal tiene banda limitada a menos de 0,5 Hz y se muestrea con $T = 1$ s (1 muestra/s): se cumple Nyquist y la suma de las sinc reproduce la señal original.

## ¿Por qué funciona? El espectro de la señal muestreada

Multiplicar $f(t)$ por el tren de impulsos (propiedad de muestreo del impulso) y usar la convolución en frecuencia con la transformada del tren de impulsos ([página 4](C09-4-Senales-de-potencia)):

$$f_T(t) = \sum_n f(nT)\,\delta(t - nT) \;\leftrightarrow\; F_T(\omega) = \frac{1}{T}\sum_{n=-\infty}^{\infty}F\left(\omega - n\frac{2\pi}{T}\right)$$

**El muestreo repite el espectro** cada $2\pi/T$ rad/s.

![Espectro de la señal muestreada](Capitulo-09/images/fig13_espectro_muestreado.svg)

- Si $2\pi B < \pi/T$ (Nyquist), las **réplicas no se superponen**. Un pasabajos ideal $H(\omega) = T\,\mathrm{rect}\left(\frac{\omega}{2\pi/T}\right)$ deja solo la copia central, $F(\omega)$. Su respuesta al impulso es $h(t) = \mathrm{sinc}(\pi t/T)$, y la convolución $h \ast f_T$ es exactamente la fórmula de reconstrucción.
- Si $T > \frac{1}{2B}$, las réplicas **se superponen** (**aliasing**) y ningún filtro puede separar $F(\omega)$.

## Aliasing

Si no se cumple Nyquist, la reconstrucción no falla al azar: produce **otra** señal, una versión "disfrazada" (*alias*) de frecuencia menor.

> **Ejemplo 1 (alias visible).** $f(t) = \cos(2\pi\cdot 0{,}8\,t)$ muestreada con $T = 1$ s. Nyquist exigiría más de $1{,}6$ muestras/s. Como $\cos(2\pi\cdot 0{,}8\,n) = \cos(2\pi n - 2\pi\cdot 0{,}2\,n) = \cos(2\pi\cdot 0{,}2\,n)$, las muestras son **idénticas** a las de un coseno de **0,2 Hz**, y eso es lo que se reconstruye:
>
> ![Aliasing](Capitulo-09/images/fig12_aliasing.svg)

Regla práctica: un tono de frecuencia $f$ muestreado a $f_s = 1/T$ aparece en la frecuencia $\lvert f - kf_s\rvert$ más cercana a cero, con $k$ entero, que siempre cae entre 0 y $f_s/2$.

> **Ejemplo 2.** Con $f_s = 44{,}1$ kHz, un tono de 30 kHz (inaudible) que entra al conversor sin filtrar aparece en $44{,}1 - 30 = 14{,}1$ kHz: un tono **audible** que no existía.

> **Ejemplo 3.** Con $f_s = 8$ kHz (telefonía), un tono de 5 kHz aparece en $8 - 5 = 3$ kHz.

> **Conexión cotidiana.** El "efecto de la rueda de carreta" en el cine (ruedas que parecen girar lento o hacia atrás) es aliasing: la cámara muestrea la imagen a 24 cuadros/s.

## Conversión A/D y D/A en la práctica

```mermaid
flowchart LR
    A["f(t)<br/>analógica"] --> AA["Filtro<br/>antialiasing"] --> S["Muestreo cada T<br/>(conversor A/D)"] --> D["Muestras fn<br/>(procesamiento digital)"] --> H["Pulsos fn·p(t − nT)<br/>(conversor D/A)"] --> L["Pasabajos de<br/>reconstrucción"] --> Y["y(t)"]
```

- **Antes** del conversor A/D, un pasabajos (**filtro antialiasing**) elimina lo que esté por encima de $\frac{1}{2T}$.
- El conversor D/A no genera impulsos ni sincs ideales: genera pulsos rectangulares de ancho $T$ (retenedor de orden cero) y luego un pasabajos $H(\omega)$ diseñado para que $\lvert P(\omega)\rvert\lvert H(\omega)\rvert \approx T\,\mathrm{rect}\left(\frac{\omega}{2\pi/T}\right)$.

> **Ejemplo 4 (audio digital).**
>
> | Sistema | Frecuencia de muestreo | Máxima frecuencia sin aliasing |
> |---|---|---|
> | Telefonía | 8 kHz | 4 kHz (la voz se filtra a ≈ 3,4 kHz) |
> | CD de audio | 44,1 kHz | 22,05 kHz |
> | Video y audio profesional | 48 kHz | 24 kHz |
> | Alta resolución | 96 kHz | 48 kHz |
>
> Como el oído no supera unos 20 kHz, el audio se filtra a 20 kHz antes de muestrearlo a 44,1 kHz. El margen entre 20 y 22,05 kHz deja espacio para que los filtros reales (que no son ideales) pasen de la banda de paso a la de rechazo.

## Procesamiento digital de señales

Entre el A/D y el D/A se pueden **modificar** las muestras. Por ejemplo:

- $y_n = \frac12(f_n + f_{n-1})$: un **promedio** de dos muestras, que es un pasabajos digital sencillo.
- $y_n = \frac12(f_n - f_{n-1})$: una **diferencia**, que es un pasaaltos digital sencillo y resalta los cambios.

> **Ejemplo 5.** Con $f_n = 0, 2, 4, 2, 0$ (y cero antes y después):
>
> - el promedio da $y_n = 0, 1, 3, 3, 1, 0$ (más suave);
> - la diferencia da $y_n = 0, 1, 1, -1, -1, 0$ (marca dónde sube y dónde baja).

## Calcular F(ω) a partir de muestras

Como $\delta(t - nT) \leftrightarrow e^{-j\omega nT}$, si se cumple Nyquist:

$$F(\omega) = T\sum_n f(nT)\,e^{-j\omega nT}, \qquad \lvert\omega\rvert < \frac{\pi}{T}$$

$\pi/T$ es la **frecuencia de Nyquist**. Evaluar esta suma en muchas frecuencias es lo que hace la **FFT** de un analizador de espectro o de un programa como Python o MATLAB.

---

← [Anterior: Transformada de señales de potencia](C09-4-Senales-de-potencia) | [Índice del Cap. 9](C09-Indice) | [Siguiente: Formulario y autoevaluación →](C09-6-Formulario-y-autoevaluacion)
