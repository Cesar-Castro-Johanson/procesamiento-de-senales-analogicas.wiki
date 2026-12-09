# Cap. 8 · 1. Modulación y mezcladores

← [Índice del Cap. 8](C08-Indice) | [Siguiente: Demodulación coherente →](C08-2-Demodulacion-coherente)

## ¿Qué es la modulación de amplitud (AM)?

En radio AM, la señal de un micrófono o de un reproductor, $f(t)$, **modula** (hace variar) la amplitud de una cosinusoide de alta frecuencia $\cos(\omega_c t)$, llamada **portadora**:

$$\text{señal AM} = f(t)\cos(\omega_c t)$$

![Señal de audio y señal AM](Capitulo-08/images/fig01_senal_am.svg)

- $\omega_c$ es la **frecuencia de la portadora**, la frecuencia de operación de la emisora.
- Normalmente $\omega_c \gg \Omega$, donde $\Omega$ es el ancho de banda del audio.
- La tarea del receptor es recuperar una salida proporcional a $f(t - t_o)$, donde $t_o$ es el pequeño retardo de propagación, para llevarla a un **transductor** (altavoz o audífonos).

```mermaid
flowchart LR
    A["Micrófono<br/>f(t)"] --> B["Mezclador<br/>× cos(ωc t)"] --> C["Antena<br/>transmisora"] --> D["Antena<br/>receptora"] --> E["Demodulador"] --> F["Altavoz<br/>∝ f(t − to)"]
```

## Propiedades de desplazamiento y de modulación

Las tres propiedades de la transformada de Fourier ([Capítulo 7](C07-3-Propiedades-de-la-transformada)) que sostienen todo el capítulo:

| Propiedad | Par | Demostración (idea) |
|---|---|---|
| Desplazamiento en el tiempo | $f(t - t_o) \leftrightarrow F(\omega)e^{-j\omega t_o}$ | cambio de variable $x = t - t_o$ en la integral |
| Desplazamiento en frecuencia | $f(t)e^{j\omega_o t} \leftrightarrow F(\omega - \omega_o)$ | $\int f e^{j\omega_o t}e^{-j\omega t}dt = \int f e^{-j(\omega - \omega_o)t}dt$ |
| Modulación | $f(t)\cos(\omega_c t) \leftrightarrow \frac12F(\omega - \omega_c) + \frac12F(\omega + \omega_c)$ | sumar el desplazamiento con $\pm\omega_c$ y dividir por 2 |

La **propiedad de modulación** sale de escribir $\cos(\omega_c t) = \frac12\left(e^{j\omega_c t} + e^{-j\omega_c t}\right)$ y aplicar dos veces el desplazamiento en frecuencia.

> **Interpretación:** multiplicar por $\cos(\omega_c t)$ **copia** el espectro de $f(t)$ en $+\omega_c$ y en $-\omega_c$, cada copia con **la mitad de la altura**. La energía de la señal pasa de la **banda base** (alrededor de $\omega = 0$) a una banda alrededor de la portadora.

![Propiedad de modulación](Capitulo-08/images/fig02_propiedad_de_modulacion.svg)

- Una señal **pasabajos** $f(t)$ se convierte en una señal **pasabanda** $f(t)\cos(\omega_c t)$ (izquierda).
- Si la señal ya es **pasabanda**, como $g(t)$, cada una de sus bandas se copia a la derecha y a la izquierda, y resulta una señal de **cuatro bandas** (derecha).

> ⚠️ La modulación **no** es un sistema LTI: es una operación que **varía en el tiempo** y que crea frecuencias nuevas. Por eso no se puede describir con una respuesta en frecuencia $H(\omega)$.

## El mezclador

El multiplicador se llama **mezclador** (*mixer*), y desplazar el contenido de frecuencias con un mezclador se llama **heterodinar**:

```mermaid
flowchart LR
    A["f(t)"] --> M(("×"))
    C["cos(ωc t)"] --> M
    M --> B["f(t)·cos(ωc t)"]
```

> **Ejemplo 1 (tono modulado).** Un tono de 1 kHz, $f(t) = \cos(2\pi\cdot 1000\,t)$, modula una portadora de 600 kHz. Con la identidad $\cos a\cos b = \frac12\cos(b - a) + \frac12\cos(b + a)$:
>
> $$f(t)\cos(\omega_c t) = \frac12\cos(2\pi\cdot 599\,000\,t) + \frac12\cos(2\pi\cdot 601\,000\,t)$$
>
> La señal AM no contiene 1 kHz ni 600 kHz: tiene dos componentes, en **599 kHz** y **601 kHz**, llamadas **bandas laterales** inferior y superior.

> **Ejemplo 2 (ancho de banda de una señal AM).** Una señal de voz con espectro hasta 4 kHz modula una portadora de 900 kHz. La señal AM ocupa de **896 a 904 kHz**: su ancho de banda es **8 kHz**, el **doble** que el del audio, porque contiene las dos bandas laterales.

> **Ejemplo 3 (mezclador con onda cuadrada).** En la práctica, multiplicar por un coseno exacto es difícil. Es más fácil **conmutar** la señal: multiplicarla por una onda cuadrada $s(t)$ de valores $\pm 1$ y frecuencia $\omega_o$. Su serie de Fourier ([Capítulo 6](C06-3-Propiedades-y-fenomeno-de-Gibbs)) es
>
> $$s(t) = \frac{4}{\pi}\left[\cos(\omega_o t) - \frac13\cos(3\omega_o t) + \frac15\cos(5\omega_o t) - \cdots\right]$$
>
> Por la propiedad de modulación, el producto $m(t) = f(t)s(t)$ tiene copias de $F(\omega)$ en $\pm\omega_o, \pm 3\omega_o, \pm 5\omega_o, \ldots$, con alturas $\frac{2}{\pi} = 0{,}637$, $-\frac{2}{3\pi} = -0{,}212$, $\frac{2}{5\pi} = 0{,}127$…
>
> ![Mezclador con onda cuadrada](Capitulo-08/images/fig03_mezclador_cuadrada.svg)
>
> Un **filtro pasabanda** centrado en $\omega_o$ deja solo $\frac{4}{\pi}f(t)\cos(\omega_o t)$: una señal AM perfecta, con ganancia $4/\pi \approx 1{,}27$. Un pasabajos, en cambio, no recupera $f(t)$, porque $s(t)$ no tiene componente DC.

## ¿Por qué modular?

1. **Tamaño de la antena.** Una antena de tamaño $L$ se comporta aproximadamente como un filtro pasaaltos: irradia bien solo frecuencias con $\omega \gtrsim \frac{\pi c}{2L}$, es decir, $f \gtrsim \frac{c}{4L}$ ($c = 3\times 10^8$ m/s, para una antena monopolo sobre un plano de tierra).

   | Frecuencia a transmitir | Tamaño necesario $L = c/(4f)$ |
   |---|---|
   | 1 kHz (audio) | 75 km |
   | 20 kHz (audio) | 3,75 km |
   | 730 kHz (portadora AM) | ≈ 103 m |

   Ninguna antena práctica irradia audio directamente; una portadora de cientos de kHz sí.

2. **Compartir el espectro.** Si todas las emisoras transmitieran en la banda de audio, sus señales se superpondrían y no se podrían separar. Con portadoras distintas, cada emisora ocupa **su propia banda**. En América, las emisoras de AM se ubican cada **10 kHz**, aproximadamente entre 540 y 1700 kHz, lo que da unos $(1700 - 540)/10 + 1 = 117$ canales. Como la señal AM ocupa el doble del ancho de banda del audio, cada emisora puede transmitir audio de hasta **5 kHz**.

> **Conexión con audio.** Ese límite de 5 kHz explica el sonido "telefónico" de la radio AM: faltan los armónicos altos que dan brillo a la voz y a la música (recuerda el timbre en el [Capítulo 6](C06-1-Senales-periodicas-y-series-de-Fourier)).

---

← [Índice del Cap. 8](C08-Indice) | [Siguiente: Demodulación coherente →](C08-2-Demodulacion-coherente)
