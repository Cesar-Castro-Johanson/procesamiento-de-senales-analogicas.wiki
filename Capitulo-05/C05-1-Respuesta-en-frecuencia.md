# Cap. 5 · 1. La respuesta en frecuencia H(ω)

← [Índice del Cap. 5](C05-Indice) | [Siguiente: Propiedades de H(ω) →](C05-2-Propiedades-de-H)

## La idea central del capítulo

En el [Capítulo 4](C04-2-Impedancia-y-metodo-fasorial) aprendimos a calcular la respuesta de un circuito a **una** cosinusoide. Pero las señales que interesan en la práctica (una voz, una canción, un pulso rectangular) no son cosinusoides puras. La estrategia para analizarlas se basa en dos hechos:

1. Toda señal práctica se puede expresar como una **suma de cosinusoides** de distintas frecuencias, amplitudes y fases (Capítulos 6 y 7).
2. La salida de un sistema LTI es la **suma** de las respuestas a cada una de esas cosinusoides (superposición).

Para aplicar el punto 2 necesitamos saber cómo responde el sistema a una cosinusoide de **cualquier** frecuencia. Esa información cabe en una sola función: la **respuesta en frecuencia** $H(\omega)$.

```mermaid
flowchart LR
    A["Cap. 4<br/>una cosinusoide"] --> B["Cap. 5<br/>H(ω): todas las frecuencias<br/>sumas de cosinusoides"]
    B --> C["Cap. 6<br/>señales periódicas"]
    C --> D["Cap. 7<br/>señales arbitrarias"]
```

## Definición

En un circuito LTI **disipativo** con una sola fuente cosinusoidal de fasor $F$, el fasor $Y$ de cualquier respuesta (un voltaje o una corriente) es **proporcional** a $F$. La constante de proporcionalidad depende de la frecuencia, porque las impedancias dependen de $\omega$:

$$Y = H(\omega)\,F \qquad\Longleftrightarrow\qquad H(\omega) = \frac{Y}{F}$$

La función $H(\omega)$ es la **respuesta en frecuencia** del sistema. Como es compleja, se describe con dos funciones reales:

$$H(\omega) = \lvert H(\omega)\rvert\,\angle H(\omega)$$

| Función | Nombre | Qué indica |
|---|---|---|
| $\lvert H(\omega)\rvert$ | **Respuesta de amplitud** | Por cuánto se **multiplica** la amplitud de una cosinusoide de frecuencia $\omega$ |
| $\angle H(\omega)$ | **Respuesta de fase** | Cuánto se **desplaza** su fase |

Según cuáles sean la entrada y la salida, $H(\omega)$ puede no tener unidades (voltaje/voltaje), estar en ohmios (voltaje/corriente) o en siemens (corriente/voltaje).

### Cómo obtener H(ω)

- **En un circuito:** se construye el circuito fasorial, se resuelve para el fasor de salida $Y$ en función del de entrada $F$ (divisores, nodos, etc.) y se calcula $Y/F$.
- **A partir de una EDO:** se reemplaza cada derivada $\frac{d^n}{dt^n}$ por $(j\omega)^n$ (principio de la derivada) y se despeja $Y/F$.

## Ejemplo 1: filtro pasabajos RC

![Circuito RC: sistema y circuito fasorial](Capitulo-05/images/fig01_rc_pasabajos.svg)

> La entrada es $v_i(t)$ y la salida es el voltaje del capacitor $v_o(t)$, con $R = 1\ \text{k}\Omega$ y $C = 1\ \mu\text{F}$.
>
> Por divisor de voltaje en el circuito fasorial:
>
> $$V_o = \frac{\frac{1}{j\omega C}}{R + \frac{1}{j\omega C}}\,V_i = \frac{1}{1 + j\omega RC}\,V_i$$
>
> Con $RC = 10^{-3}$ s:
>
> $$H(\omega) = \frac{1}{1 + j\omega/1000}, \qquad \lvert H(\omega)\rvert = \frac{1}{\sqrt{1 + (\omega/1000)^2}}, \qquad \angle H(\omega) = -\arctan\frac{\omega}{1000}$$
>
> ![Amplitud y fase del pasabajos](Capitulo-05/images/fig02_pasabajos_amp_fase.svg)
>
> - A frecuencias **bajas** ($\omega \ll 1000$), $\lvert H\rvert \approx 1$: la señal pasa casi sin cambios.
> - A frecuencias **altas** ($\omega \gg 1000$), $\lvert H\rvert \approx 0$: la señal se atenúa mucho, y su fase se retrasa casi 90°.
>
> Por eso se llama **filtro pasabajos**. La frecuencia $\omega_c = 1/RC = 1000$ rad/s, donde $\lvert H\rvert = 1/\sqrt2 \approx 0{,}707$, es su **frecuencia de corte**. En hertz, $f_c = \omega_c/2\pi \approx 159$ Hz.

## Ejemplo 2: filtro pasaaltos CR

![Circuito CR pasaaltos](Capitulo-05/images/fig03_cr_pasaaltos.svg)

> Si se intercambian el resistor y el capacitor y la salida se toma en el resistor:
>
> $$H(\omega) = \frac{R}{R + \frac{1}{j\omega C}} = \frac{j\omega RC}{1 + j\omega RC}$$
>
> Con los mismos valores ($RC = 10^{-3}$ s):
>
> $$\lvert H(\omega)\rvert = \frac{\lvert\omega\rvert/1000}{\sqrt{1 + (\omega/1000)^2}}, \qquad \angle H(\omega) = \arctan\frac{1000}{\omega} \quad (\omega > 0)$$
>
> ![Amplitud y fase del pasaaltos](Capitulo-05/images/fig03b_pasaaltos_amp_fase.svg)
>
> Ahora las frecuencias **bajas** se bloquean ($\lvert H(0)\rvert = 0$, el capacitor es un abierto en DC) y las **altas** pasan: es un **filtro pasaaltos**. Su frecuencia de corte también es $\omega_c = 1000$ rad/s.

## Ejemplo 3: filtro pasabanda RLC

![Circuito RLC paralelo con entrada de corriente](Capitulo-05/images/fig04_rlc_pasabanda.svg)

> La entrada es la corriente $f(t)$ de la fuente y la salida el voltaje $y(t)$ del paralelo. Entonces $Y = Z_p F$, y la respuesta en frecuencia es la impedancia del paralelo:
>
> $$H(\omega) = Z_p = \frac{1}{\frac12 + \frac{1}{j0{,}5\omega} + j0{,}5\omega} = \frac{j2\omega}{(4 - \omega^2) + j\omega}\ \Omega$$
>
> ![Amplitud y fase del pasabanda](Capitulo-05/images/fig04b_pasabanda_amp_fase.svg)
>
> La amplitud es máxima en $\omega_0 = 1/\sqrt{LC} = 2$ rad/s, la frecuencia de [resonancia](C04-5-Resonancia) del paralelo LC. Ahí L y C juntos son un abierto, toda la corriente pasa por el resistor y $H(2) = 2\ \Omega$. A frecuencias muy bajas el inductor es un corto y a frecuencias muy altas lo es el capacitor, y en ambos casos la salida tiende a cero. Solo pasan las frecuencias cercanas a $\omega_0$: es un **filtro pasabanda**.

## Ejemplo 4: H(ω) a partir de una EDO

> Un sistema cumple $\;\dfrac{dy}{dt} + 3y(t) = \dfrac{df}{dt} + 6f(t)$. Calcula $H(\omega)$.
>
> Reemplazando las derivadas por $j\omega$:
>
> $$j\omega Y + 3Y = j\omega F + 6F \;\;\Rightarrow\;\; H(\omega) = \frac{6 + j\omega}{3 + j\omega}$$
>
> $$\lvert H(\omega)\rvert = \frac{\sqrt{36 + \omega^2}}{\sqrt{9 + \omega^2}}, \qquad \angle H(\omega) = \arctan\frac{\omega}{6} - \arctan\frac{\omega}{3}$$
>
> En DC, $H(0) = 2$; a frecuencias muy altas, $H \to 1$. Este sistema amplifica más las frecuencias bajas que las altas.

## Resumen de los tres filtros básicos

| Filtro | Deja pasar | Bloquea | Ejemplo |
|---|---|---|---|
| **Pasabajos** | Frecuencias bajas | Frecuencias altas | RC con salida en C |
| **Pasaaltos** | Frecuencias altas | Frecuencias bajas | CR con salida en R |
| **Pasabanda** | Frecuencias cerca de $\omega_0$ | Frecuencias bajas y altas | RLC resonante |

En audio, por ejemplo, el *crossover* de un parlante de dos vías usa un pasabajos para enviar los graves al woofer y un pasaaltos para enviar los agudos al tweeter.

---

← [Índice del Cap. 5](C05-Indice) | [Siguiente: Propiedades de H(ω) →](C05-2-Propiedades-de-H)
