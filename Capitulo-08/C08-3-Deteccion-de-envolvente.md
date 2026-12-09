# Cap. 8 · 3. Detección de envolvente

← [Anterior: Demodulación coherente](C08-2-Demodulacion-coherente) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Receptor superheterodino →](C08-4-Receptor-superheterodino)

## Transmisor con offset

```mermaid
flowchart LR
    A["f(t)"] --> S(("Σ"))
    B["α (offset DC)"] --> S
    S --> M(("×"))
    C["cos(ωc t)"] --> M
    M --> D["Antena<br/>(f(t) + α)·cos(ωc t)"]
```

Suponiendo $k = 1$ y $t_o = 0$, la señal recibida es $r(t) = \big(f(t) + \alpha\big)\cos(\omega_c t)$. Su **envolvente** es $\lvert f(t) + \alpha\rvert$, la curva que une los picos de la portadora.

- Si $\alpha > \max\lvert f(t)\rvert$, entonces $f + \alpha > 0$ siempre y la envolvente es $f(t) + \alpha$: **el audio más una constante**.
- Si $\alpha = 0$, la envolvente es $\lvert f(t)\rvert$, una versión "rectificada" que **no** se parece a $f(t)$.
- Si $0 < \alpha < \max\lvert f\rvert$ hay **sobremodulación**: la envolvente se dobla donde $f + \alpha < 0$ y el audio sale distorsionado.

Es común describir esto con el **índice de modulación** $m = \max\lvert f(t)\rvert/\alpha$: la detección de envolvente funciona si $m \leq 1$.

![Envolvente con y sin offset](Capitulo-08/images/fig06_offset_y_envolvente.svg)

En la figura, $\max\lvert f\rvert = 1{,}2$. Con $\alpha = 1{,}5$ ($m = 0{,}8$) la envolvente reproduce el audio; con $\alpha = 0{,}6$ ($m = 2$) no.

## Detector de envolvente ideal: rectificador + pasabajos

```mermaid
flowchart LR
    A["r(t) = (f + α)·cos(ωc t)"] --> B["Rectificador de<br/>onda completa"] --> C["p(t) = abs(r(t))"] --> D["Pasabajos<br/>H_LPF(ω)"] --> E["q(t) = f(t) + α"]
```

**1. Rectificar.** Si $f + \alpha > 0$:

$$p(t) = \lvert r(t)\rvert = \big(f(t) + \alpha\big)\,\lvert\cos(\omega_c t)\rvert$$

**2. Serie de Fourier de la portadora rectificada.** $\lvert\cos(\omega_c t)\rvert$ tiene periodo $\pi/\omega_c$, es decir, frecuencia fundamental $2\omega_c$:

$$\lvert\cos(\omega_c t)\rvert = \frac{a_0}{2} + \sum_{n=1}^{\infty}a_n\cos(2n\omega_c t), \qquad a_0 = \frac{4}{\pi},\quad a_n = \frac{4}{\pi}\cdot\frac{(-1)^{n+1}}{4n^2 - 1}$$

Su valor medio es $\frac{a_0}{2} = \frac{2}{\pi} \approx 0{,}637$.

**3. Filtrar.** Entonces

$$p(t) = \frac{a_0}{2}\big(f(t) + \alpha\big) + \sum_{n=1}^{\infty}a_n\big(f(t) + \alpha\big)\cos(2n\omega_c t)$$

El primer término está en banda base y los demás alrededor de $\pm 2\omega_c, \pm 4\omega_c, \ldots$ (propiedad de modulación). Un pasabajos con ganancia $H_{LPF}(0) = \frac{2}{a_0} = \frac{\pi}{2}$ en la banda del audio, y cero en $2n\omega_c$, deja

> $$q(t) = f(t) + \alpha$$

![Detector de envolvente ideal](Capitulo-08/images/fig07_detector_ideal.svg)

Luego, un capacitor de acople en el amplificador de audio elimina la constante $\alpha$. En los receptores comerciales, ese mismo nivel DC se aprovecha para el **control automático de ganancia** (AGC): si la señal se debilita, por ejemplo al alejarse de la emisora, $\alpha$ baja y el receptor sube la ganancia de RF y de FI.

### Propiedades

- **Insensible a la fase de la portadora.** Si llega $(f + \alpha)\cos(\omega_c(t - t_o))$, la salida sigue siendo $f + \alpha$, porque $\lvert\cos(\omega_c(t - t_o))\rvert$ tiene los mismos coeficientes de amplitud. Es la gran ventaja frente al receptor coherente: no hace falta sincronizar nada.
- **Es no lineal.** La envolvente de $(f_1 + f_2)\cos(\omega_c t)$ es $\lvert f_1 + f_2\rvert$, que en general **no** es $\lvert f_1\rvert + \lvert f_2\rvert$. Por ejemplo, si en un instante $f_1 = 0{,}5$ y $f_2 = -0{,}8$: $\lvert f_1 + f_2\rvert = 0{,}3$, pero $\lvert f_1\rvert + \lvert f_2\rvert = 1{,}3$. Solo coinciden cuando $f_1$ y $f_2$ tienen siempre el mismo signo.

## Detector práctico con diodo

![Detector de envolvente con diodo](Capitulo-08/images/fig08_detector_diodo.svg)

Un diodo en serie y un circuito RC en paralelo aproximan muy bien al detector ideal:

- Cuando $r(t) > q(t)$, el diodo conduce y el capacitor se carga hasta el pico de $r(t)$.
- Cuando $r(t)$ baja de $q(t)$, el diodo se abre y el capacitor se descarga lentamente a través de R, con constante de tiempo $RC$.
- El ciclo se repite en cada periodo de la portadora. El pequeño **rizado** que queda está cerca de $\omega_c$ y por encima, y ni el altavoz ni el oído lo reproducen.

Para elegir $RC$:

$$\frac{2\pi}{\omega_c} \;\ll\; RC \;\ll\; \frac{1}{\Omega}$$

$RC$ debe ser mucho mayor que el periodo de la portadora (para no seguirla) y mucho menor que el tiempo en que cambia la envolvente (para poder seguirla).

![Efecto de la constante de tiempo RC](Capitulo-08/images/fig09_detector_diodo_rc.svg)

> **Ejemplo 1 (diseño).** Portadora de 1 MHz y audio de hasta 5 kHz ($\Omega = 2\pi\cdot 5000$ rad/s).
>
> $$1\ \mu\text{s} \;\ll\; RC \;\ll\; \frac{1}{2\pi\cdot 5000} = 31{,}8\ \mu\text{s}$$
>
> Una elección razonable es $RC = 10$ µs, por ejemplo $R = 10$ kΩ y $C = 1$ nF.
>
> **Complemento (criterio práctico, fuera del libro).** Para que la descarga no "corte en diagonal" los valles de un tono de frecuencia $\omega_m$ con índice $m$, se usa $RC \leq \dfrac{\sqrt{1 - m^2}}{m\,\omega_m}$. Con $m = 0{,}8$ y 5 kHz da $RC \leq 23{,}9$ µs, así que 10 µs cumple.

> **Complemento: el costo del offset (fuera del libro).** Con un tono, $f(t) = m\alpha\cos(\omega_m t)$, la señal AM tiene una portadora de amplitud $\alpha$ y dos bandas laterales de amplitud $m\alpha/2$. La fracción de la potencia transmitida que lleva el audio es
>
> $$\eta = \frac{m^2}{2 + m^2}$$
>
> Vale 33 % con $m = 1$ y solo 15 % con $m = 0{,}6$. La radio AM "gasta" la mayor parte de su potencia en la portadora a cambio de receptores muy simples y baratos.

---

← [Anterior: Demodulación coherente](C08-2-Demodulacion-coherente) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Receptor superheterodino →](C08-4-Receptor-superheterodino)
