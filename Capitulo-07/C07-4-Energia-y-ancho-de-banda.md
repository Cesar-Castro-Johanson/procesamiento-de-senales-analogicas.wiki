# Cap. 7 · 4. Energía, espectro de energía y ancho de banda

← [Anterior: Propiedades](C07-3-Propiedades-de-la-transformada) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Respuesta de sistemas LTI →](C07-5-Respuesta-LTI-a-senales-de-energia)

## Energía de una señal

Una señal aperiódica no tiene periodo sobre el cual promediar, así que la "potencia promedio" del Capítulo 6 no sirve: tiende a cero. Se usa la **energía total** (en 1 Ω):

$$W = \int_{-\infty}^{\infty}\lvert f(t)\rvert^2\,dt$$

Las señales con $W < \infty$ se llaman **señales de energía**. Toda señal real de laboratorio, de duración y amplitud finitas, lo es.

## Teorema de Parseval (o de Rayleigh)

> $$W = \int_{-\infty}^{\infty}\lvert f(t)\rvert^2\,dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}\lvert F(\omega)\rvert^2\,d\omega$$

La función $\lvert F(\omega)\rvert^2$ es el **espectro de energía**: dice cómo se reparte la energía de la señal entre las frecuencias. La energía en una banda $\omega_1 < \omega < \omega_2$ es $\frac{1}{2\pi}\int\lvert F\rvert^2d\omega$ en esa banda (más la banda negativa correspondiente, por simetría).

> **Ejemplo 1 (verificar Parseval).** $f(t) = e^{-2t}u(t) \leftrightarrow \frac{1}{2 + j\omega}$.
>
> - **En el tiempo:** $W = \int_0^{\infty}e^{-4t}dt = \dfrac14$.
> - **En frecuencia:** $\dfrac{1}{2\pi}\int_{-\infty}^{\infty}\dfrac{d\omega}{4 + \omega^2} = \dfrac{1}{2\pi}\cdot\dfrac{\pi}{2} = \dfrac14$ ✔ (usando $\int\frac{d\omega}{a^2 + \omega^2} = \frac{\pi}{a}$).

> **Ejemplo 2.** El pulso $\mathrm{rect}(t/\tau)$ tiene $W = \int_{-\tau/2}^{\tau/2}1\,dt = \tau$. Calcularlo con $\frac{1}{2\pi}\int\tau^2\mathrm{sinc}^2(\omega\tau/2)\,d\omega$ es mucho más difícil: a veces conviene el tiempo y a veces la frecuencia.

## Señales pasabajos y pasabanda

Según la forma de su espectro de energía, las señales se clasifican en:

- **Pasabajos:** la energía está concentrada cerca de $\omega = 0$. Ejemplos: un pulso, la salida de un micrófono, una señal de audio.
- **Pasabanda:** la energía está en una banda alrededor de alguna $\omega_c \neq 0$, y es casi nula en DC y en frecuencias muy altas. Ejemplos: un pulso modulado, una señal de radio.

![Espectros de energía pasabajos y pasabanda](Capitulo-07/images/fig07_espectros_de_energia.svg)

Esta clasificación permite diseñar sistemas sin conocer la señal exacta. Un transmisor de radio debe funcionar igual con cualquier música, porque todas las señales de audio tienen espectros de energía parecidos: pasabajos, prácticamente nulos por encima de unos 15–20 kHz.

## Ancho de banda

El **ancho de banda** $\Omega = 2\pi B$ (en rad/s; $B$ en Hz) mide el ancho del espectro de energía, **solo en frecuencias positivas**. Para señales pasabajos hay dos definiciones usuales:

| Definición | Condición |
|---|---|
| **De 3 dB** | $\dfrac{\lvert F(\Omega)\rvert^2}{\lvert F(0)\rvert^2} = \dfrac12$ (el espectro de energía cae a la mitad) |
| **Del r %** (por ejemplo 95 %) | $\dfrac{1}{2\pi}\int_{-\Omega}^{\Omega}\lvert F(\omega)\rvert^2d\omega = r\,W$ |

> **Ejemplo 3 (exponencial).** Para $e^{-at}u(t)$: $\lvert F\rvert^2 = \dfrac{1}{a^2 + \omega^2}$ y $W = \dfrac{1}{2a}$.
>
> - **3 dB:** $\lvert F(\Omega)\rvert^2 = \frac12\lvert F(0)\rvert^2$ da $a^2 + \Omega^2 = 2a^2$, es decir, $\Omega = a$.
> - **Fracción de energía hasta $\Omega$:** $\dfrac{1}{2\pi}\int_{-\Omega}^{\Omega}\dfrac{d\omega}{a^2 + \omega^2}\Big/\dfrac{1}{2a} = \dfrac{2}{\pi}\tan^{-1}\left(\dfrac{\Omega}{a}\right)$.
>   - En $\Omega = a$ (3 dB) solo hay el **50 %** de la energía.
>   - El 90 % se alcanza en $\Omega = a\tan(0{,}45\pi) = 6{,}31a$.
>   - El 95 % en $\Omega = a\tan(0{,}475\pi) = 12{,}7a$.
>
> El salto en $t = 0$ hace que el espectro decaiga lentamente: el ancho de banda depende mucho de la definición elegida.

> **Ejemplo 4 (pulso rectangular).** Para $\mathrm{rect}(t/\tau)$, $\lvert F\rvert^2 = \tau^2\mathrm{sinc}^2(\omega\tau/2)$ y $W = \tau$. Integrando numéricamente:
>
> | Banda $\lvert\omega\rvert < \Omega$ | Fracción de la energía |
> |---|---|
> | hasta el 1.er cero, $\Omega = 2\pi/\tau$ | 90,3 % |
> | hasta el 2.º cero, $\Omega = 4\pi/\tau$ | 95,0 % |
>
> ![Fracción de energía dentro de la banda](Capitulo-07/images/fig08_fraccion_de_energia.svg)
>
> **Regla práctica:** un pulso de duración $\tau$ tiene un ancho de banda del 90 % de aproximadamente $B = 1/\tau$ Hz.
>
> | Duración del pulso | Ancho de banda (90 %) |
> |---|---|
> | 1 ms | ≈ 1 kHz |
> | 10 µs | ≈ 100 kHz |
> | 1 ns | ≈ 1 GHz |
>
> Para ver un pulso de 10 µs en un osciloscopio sin deformarlo, el instrumento necesita un ancho de banda bastante mayor que 100 kHz.

### Señales pasabanda

Para señales pasabanda, el ancho de banda es $\Omega = \omega_u - \omega_l$, donde $0 < \omega_l < \omega_u$ delimitan la banda positiva. Por ejemplo, la banda del 95 % cumple

$$\frac{1}{2\pi}\int_{\omega_l}^{\omega_u}\lvert F(\omega)\rvert^2d\omega = 0{,}95\,\frac{W}{2}$$

(el $W/2$ aparece porque solo se integra la mitad positiva del espectro).

> **Ejemplo 5 (pulso modulado).** $g(t) = \mathrm{rect}(t)\cos(20t)$. Su espectro de energía es (casi) el de $\mathrm{rect}(t)$ trasladado a $\pm 20$ rad/s ([Ejemplo 3 de la página 3](C07-3-Propiedades-de-la-transformada)).
>
> - El lóbulo principal va de $20 - 2\pi$ a $20 + 2\pi$ rad/s, así que su ancho de banda (≈ 90 %) es $\Omega = 4\pi$ rad/s ($B = 2$ Hz), **el doble** que el del pulso sin modular ($2\pi$ rad/s, 1 Hz).
> - Su energía es $\int_{-1/2}^{1/2}\cos^2(20t)\,dt = \frac12\left(1 + \frac{\sin 20}{20}\right) \approx 0{,}52$: casi la mitad de la del pulso (el coseno tiene valor cuadrático medio $\frac12$).
>
> Modular duplica el ancho de banda: cada lado de la portadora lleva una copia del espectro. Esto se aprovecha y se discute en el Capítulo 8.

> **Conexión con acústica.** Un analizador de espectro de audio muestra (una estimación de) $\lvert F(\omega)\rvert^2$ en frecuencias positivas. Un golpe corto, como un aplauso o una claqueta, tiene un espectro muy ancho; un tono sostenido, uno muy angosto. Por eso se usan disparos de pistola de fogueo o globos para medir la respuesta de una sala: excitan todas las frecuencias a la vez.

---

← [Anterior: Propiedades](C07-3-Propiedades-de-la-transformada) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Respuesta de sistemas LTI →](C07-5-Respuesta-LTI-a-senales-de-energia)
