# Cap. 7 · 3. Propiedades de la transformada de Fourier

← [Anterior: Pares de transformadas](C07-2-Pares-de-transformadas) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Energía y ancho de banda →](C07-4-Energia-y-ancho-de-banda)

## Tabla de propiedades

| # | Propiedad | Condición | Resultado |
|---|---|---|---|
| 1 | Escalamiento de amplitud | constante $K$ | $Kf(t) \leftrightarrow KF(\omega)$ |
| 2 | Suma | | $f(t) + g(t) \leftrightarrow F(\omega) + G(\omega)$ |
| 3 | Hermítica | $f$ real | $F(-\omega) = F^{\ast}(\omega)$ |
| 4 | Par | $f$ real y par | $F$ real y par |
| 5 | Impar | $f$ real e impar | $F$ imaginaria e impar |
| 6 | Simetría (dualidad) | | $F(t) \leftrightarrow 2\pi f(-\omega)$ |
| 7 | Escalamiento en el tiempo | $c$ real | $f(ct) \leftrightarrow \frac{1}{\lvert c\rvert}F\left(\frac{\omega}{c}\right)$ |
| 8 | Desplazamiento en el tiempo | | $f(t - t_o) \leftrightarrow F(\omega)e^{-j\omega t_o}$ |
| 9 | Desplazamiento en frecuencia | | $f(t)e^{j\omega_o t} \leftrightarrow F(\omega - \omega_o)$ |
| 10 | Modulación | | $f(t)\cos(\omega_o t) \leftrightarrow \frac12F(\omega - \omega_o) + \frac12F(\omega + \omega_o)$ |
| 11 | Derivada en el tiempo | $f$ derivable | $\frac{df}{dt} \leftrightarrow j\omega F(\omega)$ |
| 12 | Derivada en frecuencia | | $-jtf(t) \leftrightarrow \frac{d}{d\omega}F(\omega)$ |
| 13 | Convolución en el tiempo | | $f(t) \ast g(t) \leftrightarrow F(\omega)G(\omega)$ |
| 14 | Convolución en frecuencia | | $f(t)g(t) \leftrightarrow \frac{1}{2\pi}F(\omega) \ast G(\omega)$ |
| 15 | Forma compacta | $f$ real | $f(t) = \frac{1}{2\pi}\int_0^{\infty}2\lvert F(\omega)\rvert\cos(\omega t + \angle F(\omega))\,d\omega$ |
| 16 | Parseval (energía) | | $W = \int_{-\infty}^{\infty}\lvert f\rvert^2dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}\lvert F\rvert^2d\omega$ |

Las convoluciones (13 y 14) se estudian en el Capítulo 9, y Parseval en la [página 4](C07-4-Energia-y-ancho-de-banda).

Casi todas se demuestran en una o dos líneas a partir de las definiciones:

- **Derivada:** derivar $f(t) = \frac{1}{2\pi}\int F e^{j\omega t}d\omega$ dentro de la integral da $\frac{1}{2\pi}\int (j\omega F)e^{j\omega t}d\omega$.
- **Desplazamiento en el tiempo:** en $\int f(t - t_o)e^{-j\omega t}dt$, el cambio $x = t - t_o$ saca el factor $e^{-j\omega t_o}$.
- **Simetría:** en la inversa, cambia $t$ por $-\omega$ y renombra la variable de integración.

## Ejemplos

> **Ejemplo 1 (desplazamiento: pulso retrasado).** Encuentra la transformada de $g(t) = \mathrm{rect}\left(\frac{t - 1}{2}\right)$, un pulso de ancho 2 que empieza en $t = 0$.
>
> Con $\mathrm{rect}(t/2) \leftrightarrow 2\,\mathrm{sinc}(\omega)$ y un retardo $t_o = 1$:
>
> $$G(\omega) = 2\,\mathrm{sinc}(\omega)\,e^{-j\omega}$$
>
> El módulo $\lvert G\rvert = 2\lvert\mathrm{sinc}(\omega)\rvert$ es el mismo que sin retardo: **retrasar solo cambia la fase**, y lo hace **linealmente** con $\omega$ ($-\omega t_o$).

> **Ejemplo 2 (escalamiento: comprimir ensancha).** Con $e^{-\lvert t\rvert} \leftrightarrow \frac{2}{1 + \omega^2}$, la señal comprimida $e^{-2\lvert t\rvert}$ (con $c = 2$) tiene
>
> $$\frac12\cdot\frac{2}{1 + (\omega/2)^2} = \frac{4}{4 + \omega^2}$$
>
> que coincide con el Ejemplo 3 de la [página 2](C07-2-Pares-de-transformadas) ✔.
>
> ![Escalamiento en el tiempo](Capitulo-07/images/fig05_escalamiento.svg)
>
> Comprimir en el tiempo por un factor $c$ **ensancha** el espectro por $c$ (y lo baja por $1/c$).
>
> **En audio:** reproducir una grabación al doble de velocidad ($c = 2$) sube todas las frecuencias una octava; reproducirla a mitad de velocidad las baja una octava.

> **Ejemplo 3 (modulación).** Un pulso $\mathrm{rect}(t)$ multiplicado por $\cos(20t)$:
>
> $$\mathrm{rect}(t)\cos(20t) \leftrightarrow \frac12\mathrm{sinc}\left(\frac{\omega - 20}{2}\right) + \frac12\mathrm{sinc}\left(\frac{\omega + 20}{2}\right)$$
>
> ![Modulación](Capitulo-07/images/fig06_modulacion.svg)
>
> Multiplicar por un coseno de frecuencia $\omega_o$ **traslada** el espectro a $\pm\omega_o$, con la mitad de altura. Es la base de la radio AM (Capítulo 8): una señal de audio (de baja frecuencia) se "sube" a la frecuencia de la portadora.

> **Ejemplo 4 (derivada).** Como $e^{-2\lvert t\rvert}$ es continua, su derivada $-2\,\mathrm{sgn}(t)\,e^{-2\lvert t\rvert}$ tiene transformada
>
> $$j\omega\cdot\frac{4}{4 + \omega^2} = \frac{j4\omega}{4 + \omega^2}$$
>
> Es imaginaria e impar, como debe ser para una señal real e impar (propiedad 5) ✔.

> **Ejemplo 5 (comprobar la propiedad hermítica).** Para $F(\omega) = \dfrac{1}{2 + j\omega}$:
>
> $$F(-\omega) = \frac{1}{2 - j\omega} = \left(\frac{1}{2 + j\omega}\right)^{\ast} = F^{\ast}(\omega)$$
>
> Por eso, para señales reales basta graficar $\omega \geq 0$: la parte negativa es la conjugada.

> **Ejemplo 6 (desplazamiento en frecuencia).** $e^{-2t}u(t)\,e^{j5t} \leftrightarrow \dfrac{1}{2 + j(\omega - 5)}$: el pico de $\lvert F\rvert$ se mueve de $\omega = 0$ a $\omega = 5$ rad/s.

## Forma compacta: solo frecuencias positivas

Para $f$ real, juntando $\omega$ y $-\omega$ (como en la forma compacta de la serie):

$$f(t) = \frac{1}{2\pi}\int_0^{\infty} 2\lvert F(\omega)\rvert\cos\big(\omega t + \angle F(\omega)\big)\,d\omega$$

Una señal real es una "suma" (integral) de cosinusoides de frecuencias $\omega \geq 0$, con amplitud proporcional a $2\lvert F(\omega)\rvert$ y fase $\angle F(\omega)$. Por eso el **ancho de banda** se mide solo en frecuencias positivas.

---

← [Anterior: Pares de transformadas](C07-2-Pares-de-transformadas) | [Índice del Cap. 7](C07-Indice) | [Siguiente: Energía y ancho de banda →](C07-4-Energia-y-ancho-de-banda)
