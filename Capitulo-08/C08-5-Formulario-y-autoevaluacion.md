# Cap. 8 · 5. Formulario y autoevaluación

← [Anterior: Receptor superheterodino](C08-4-Receptor-superheterodino) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Capítulo 9 →](C09-Indice)

## Formulario del Capítulo 8

### Modulación

| Concepto | Fórmula |
|---|---|
| Señal AM (sin offset) | $f(t)\cos(\omega_c t)$ |
| Desplazamiento en el tiempo | $f(t - t_o) \leftrightarrow F(\omega)e^{-j\omega t_o}$ |
| Desplazamiento en frecuencia | $f(t)e^{j\omega_o t} \leftrightarrow F(\omega - \omega_o)$ |
| Propiedad de modulación | $f(t)\cos(\omega_c t) \leftrightarrow \frac12F(\omega - \omega_c) + \frac12F(\omega + \omega_c)$ |
| Producto de cosenos | $\cos a\cos b = \frac12\cos(b - a) + \frac12\cos(b + a)$ |
| Ancho de banda AM | el doble del ancho de banda del audio |
| Tamaño de antena (aprox.) | irradia bien si $f \gtrsim c/(4L)$ |
| Banda de AM (América) | ≈ 540 – 1700 kHz, canales cada 10 kHz, audio ≤ 5 kHz |

### Demodulación coherente

| Concepto | Fórmula |
|---|---|
| Canal ideal | $H_c(\omega) = ke^{-j\omega t_o}$ |
| Señal recibida | $r(t) = kf(t - t_o)\cos(\omega_c(t - t_o))$ |
| Mezclador del receptor | $m(t) = \frac{k}{2}f(t - t_o) + \frac{k}{2}f(t - t_o)\cos(2\omega_c(t - t_o))$ |
| Salida del pasabajos | $y(t) = \frac{k}{2}f(t - t_o)$ |
| Con error de fase $\varphi$ | $y(t) = \frac{k}{2}\cos\varphi\,f(t - t_o)$ |

### Detección de envolvente

| Concepto | Fórmula |
|---|---|
| Señal AM comercial | $r(t) = (f(t) + \alpha)\cos(\omega_c t)$ |
| Envolvente | $\lvert f(t) + \alpha\rvert = f(t) + \alpha$ si $\alpha > \max\lvert f\rvert$ |
| Índice de modulación | $m = \max\lvert f\rvert/\alpha \leq 1$ |
| Portadora rectificada | $\lvert\cos(\omega_c t)\rvert = \frac{2}{\pi} + \sum_{n\geq1}\frac{4}{\pi}\frac{(-1)^{n+1}}{4n^2 - 1}\cos(2n\omega_c t)$ |
| Ganancia DC del pasabajos | $H_{LPF}(0) = 2/a_0 = \pi/2$ |
| Detector con diodo | $2\pi/\omega_c \ll RC \ll 1/\Omega$ |
| Eficiencia con un tono (complemento) | $\eta = m^2/(2 + m^2)$ |

### Superheterodino

| Concepto | Fórmula |
|---|---|
| Frecuencia intermedia | $f_{IF} = 455$ kHz |
| Oscilador local (LO alto) | $f_{LO} = f_c + f_{IF}$ |
| Salida del mezclador | componentes en $f_{IF}$ y en $2f_c + f_{IF}$ |
| Emisora imagen | $f_c + 2f_{IF}$ |
| Oscilador LC | $1/\sqrt{LC} = 2\pi f_{LO}$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Modulación de amplitud | amplitude modulation (AM) |
| Portadora | carrier |
| Frecuencia de portadora | carrier frequency |
| Banda base | baseband |
| Banda lateral | sideband |
| Mezclador | mixer |
| Heterodinar | heterodyning |
| Demodulación coherente | coherent demodulation |
| Detección de envolvente | envelope detection |
| Envolvente | envelope |
| Rectificador de onda completa | full-wave rectifier |
| Índice de modulación | modulation index |
| Sobremodulación | overmodulation |
| Oscilador local | local oscillator (LO) |
| Frecuencia intermedia | intermediate frequency (IF) |
| Emisora imagen | image station |
| Preselector | preselector |
| Receptor superheterodino | superheterodyne receiver |
| Control automático de ganancia | automatic gain control (AGC) |
| Transductor | transducer |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Modulación

**1.** Un tono de 2 kHz modula una portadora de 800 kHz (sin offset). ¿Qué frecuencias tiene la señal AM?

<details>
<summary>Ver respuesta</summary>

Solo 798 kHz y 802 kHz, las dos bandas laterales: $\cos a\cos b = \frac12\cos(b - a) + \frac12\cos(b + a)$.
</details>

**2.** Una señal de audio de hasta 3 kHz modula una portadora de 1 MHz. ¿Qué banda ocupa la señal AM?

<details>
<summary>Ver respuesta</summary>

De 997 a 1003 kHz: un ancho de banda de 6 kHz, el doble que el del audio.
</details>

**3.** Si $F(0) = 4$, ¿qué altura tiene el espectro de $f(t)\cos(\omega_c t)$ en $\omega = \omega_c$ (suponiendo $\omega_c$ mucho mayor que el ancho de banda)?

<details>
<summary>Ver respuesta</summary>

$\frac12F(0) = 2$: cada copia tiene la mitad de la altura.
</details>

**4.** ¿Por qué la modulación no se puede describir con una respuesta en frecuencia $H(\omega)$?

<details>
<summary>Ver respuesta</summary>

Porque no es un sistema LTI: varía en el tiempo y crea frecuencias que no estaban en la entrada (traslada el espectro a $\pm\omega_c$).
</details>

**5.** Con $L \approx c/(4f)$, ¿qué tamaño de antena corresponde a una portadora de 1,5 MHz?

<details>
<summary>Ver respuesta</summary>

$L = \frac{3\times 10^8}{4\times 1{,}5\times 10^6} = 50$ m.
</details>

**6.** ¿Cuántos canales de AM caben entre 600 y 700 kHz, inclusive, con separación de 10 kHz?

<details>
<summary>Ver respuesta</summary>

$\frac{700 - 600}{10} + 1 = 11$ canales.
</details>

**7.** En el mezclador con onda cuadrada $\pm 1$, ¿qué se obtiene si el pasabanda se centra en $3\omega_o$?

<details>
<summary>Ver respuesta</summary>

$-\frac{4}{3\pi}f(t)\cos(3\omega_o t)$: otra señal AM, con portadora $3\omega_o$ y ganancia $\frac{4}{3\pi} \approx 0{,}42$ (con signo negativo).
</details>

### Demodulación coherente

**8.** Con $k = 0{,}002$ y $f(t) = 3\cos(\omega_m t)$, ¿qué amplitud tiene la salida de un receptor coherente ideal?

<details>
<summary>Ver respuesta</summary>

$\frac{k}{2}\cdot 3 = 0{,}003$.
</details>

**9.** Si el oscilador local del receptor coherente tiene un error de fase de 45°, ¿cuánto cae la salida?

<details>
<summary>Ver respuesta</summary>

Se multiplica por $\cos 45^\circ = 0{,}707$, es decir, −3 dB.
</details>

**10.** El oscilador local está 1 Hz por encima de la portadora. ¿Qué se escucha?

<details>
<summary>Ver respuesta</summary>

El audio multiplicado por $\cos(2\pi\cdot 1\cdot t)$: su volumen sube y baja, y se anula 2 veces por segundo.
</details>

**11.** A 1 MHz, ¿cuánto debe moverse el receptor para que la fase de la portadora cambie 90°?

<details>
<summary>Ver respuesta</summary>

$\lambda = c/f = 300$ m, así que basta moverse $\lambda/4 = 75$ m.
</details>

### Detección de envolvente

**12.** Si $\max\lvert f(t)\rvert = 0{,}9$ V, ¿qué condición debe cumplir $\alpha$? ¿Cuál es $m$ si $\alpha = 1{,}5$ V?

<details>
<summary>Ver respuesta</summary>

$\alpha > 0{,}9$ V. Con $\alpha = 1{,}5$ V, $m = 0{,}9/1{,}5 = 0{,}6$.
</details>

**13.** Con $\alpha = 1$ y $\max\lvert f\rvert = 1{,}4$, ¿funciona el detector de envolvente?

<details>
<summary>Ver respuesta</summary>

No: $m = 1{,}4 > 1$, hay sobremodulación. La envolvente $\lvert f + \alpha\rvert$ se dobla donde $f + \alpha < 0$ y el audio sale distorsionado.
</details>

**14.** ¿Cuál es el valor medio de $\lvert\cos(\omega_c t)\rvert$ y qué ganancia DC necesita el pasabajos del detector ideal?

<details>
<summary>Ver respuesta</summary>

El valor medio es $2/\pi \approx 0{,}637$, así que el pasabajos necesita ganancia $\pi/2 \approx 1{,}57$ para entregar exactamente $f + \alpha$.
</details>

**15.** Portadora de 600 kHz y audio de hasta 4 kHz. ¿Entre qué valores debe estar $RC$ en un detector con diodo?

<details>
<summary>Ver respuesta</summary>

$\frac{1}{600\ \text{kHz}} = 1{,}67$ µs $\ll RC \ll \frac{1}{2\pi\cdot 4000} = 39{,}8$ µs. Por ejemplo, $RC \approx 10$ µs.
</details>

**16.** ¿Le afecta al detector de envolvente un retardo $t_o$ de la portadora?

<details>
<summary>Ver respuesta</summary>

No. $\lvert\cos(\omega_c(t - t_o))\rvert$ tiene las mismas amplitudes de Fourier que $\lvert\cos(\omega_c t)\rvert$, así que la salida sigue siendo $f + \alpha$.
</details>

**17.** Con un tono e índice $m = 0{,}5$, ¿qué fracción de la potencia transmitida lleva el audio?

<details>
<summary>Ver respuesta</summary>

$\eta = \frac{0{,}25}{2{,}25} \approx 11\ \%$; el resto está en la portadora.
</details>

### Superheterodino

**18.** Para sintonizar una emisora en 1010 kHz (FI de 455 kHz, LO alto), ¿cuál es la frecuencia del LO y dónde está la imagen?

<details>
<summary>Ver respuesta</summary>

$f_{LO} = 1465$ kHz. La imagen está en $1010 + 910 = 1920$ kHz, fuera de la banda de AM, pero el preselector debe atenuarla igual.
</details>

**19.** ¿Qué componentes hay a la salida del mezclador al sintonizar 900 kHz?

<details>
<summary>Ver respuesta</summary>

Con $f_{LO} = 1355$ kHz: $1355 - 900 = 455$ kHz (pasa por la FI) y $1355 + 900 = 2255$ kHz (se elimina).
</details>

**20.** ¿Por qué el preselector puede ser un filtro ancho y barato?

<details>
<summary>Ver respuesta</summary>

Porque solo tiene que separar la emisora deseada de la imagen, que están a $2f_{IF} = 910$ kHz. La selectividad fina entre canales vecinos (10 kHz) la da el filtro de FI, que es fijo.
</details>

---

← [Anterior: Receptor superheterodino](C08-4-Receptor-superheterodino) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Capítulo 9 →](C09-Indice)
