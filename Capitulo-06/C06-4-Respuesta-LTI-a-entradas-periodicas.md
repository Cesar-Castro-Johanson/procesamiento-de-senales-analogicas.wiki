# Cap. 6 · 4. Respuesta de sistemas LTI a entradas periódicas

← [Anterior: Propiedades y fenómeno de Gibbs](C06-3-Propiedades-y-fenomeno-de-Gibbs) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Potencia, Parseval y distorsión →](C06-5-Potencia-Parseval-y-distorsion)

## La regla: multiplicar cada coeficiente por H(nω_o)

Para un sistema LTI disipativo, $e^{j\omega t} \rightarrow H(\omega)e^{j\omega t}$ ([Capítulo 5](C05-2-Propiedades-de-H)). Con $\omega = n\omega_o$ y superposición:

> $$f(t) = \sum_{n=-\infty}^{\infty} F_n e^{jn\omega_o t} \;\longrightarrow\; y(t) = \sum_{n=-\infty}^{\infty} H(n\omega_o)\,F_n\, e^{jn\omega_o t}$$
>
> Es decir, los coeficientes de la salida son
>
> $$Y_n = H(n\omega_o)\,F_n$$

```mermaid
flowchart LR
    A["f(t) periódica<br/>coeficientes Fn"] --> B["Sistema LTI<br/>H(ω)"] --> C["y(t) periódica<br/>Yn = H(nωo)·Fn"]
```

En forma compacta (señales reales), cada armónico se trata con la regla del Capítulo 5:

$$c_n\cos(n\omega_o t + \theta_n) \;\rightarrow\; \lvert H(n\omega_o)\rvert\,c_n\cos\big(n\omega_o t + \theta_n + \angle H(n\omega_o)\big)$$

Consecuencias:

- La salida es **periódica con el mismo periodo** que la entrada.
- La salida **no tiene frecuencias nuevas**: solo los armónicos que ya estaban en la entrada, con amplitudes y fases modificadas.
- Basta conocer $H(\omega)$ **en los armónicos** $\omega = 0, \omega_o, 2\omega_o, \ldots$

## Ejemplos con un circuito RC

![Circuito RC pasabajos](Capitulo-06/images/fig09_rc_pasabajos.svg)

Con $R = 1$ kΩ y $C = 1$ mF, $RC = 1$ s y, por divisor de voltaje, $H(\omega) = \dfrac{1}{1 + j\omega}$ (pasabajos con $\omega_c = 1$ rad/s). La entrada es la onda cuadrada de la [página 2](C06-2-Coeficientes-de-Fourier): $\pm 2$ V, $T = 2\pi$ s, $\omega_o = 1$ rad/s, $c_n = \frac{8}{\pi n}$ ($n$ impar) y $\theta_n = -90^\circ$.

> **Ejemplo 1 (cuadrada por un pasabajos).**
>
> | $n$ | $c_n$ entrada | $H(n)$ | $c_n\lvert H(n)\rvert$ salida | $\theta_n + \angle H(n)$ |
> |---|---|---|---|---|
> | 1 | 2,546 | $0{,}707\angle -45^\circ$ | 1,801 | $-135^\circ$ |
> | 3 | 0,849 | $0{,}316\angle -71{,}57^\circ$ | 0,268 | $-161{,}57^\circ$ |
> | 5 | 0,509 | $0{,}196\angle -78{,}69^\circ$ | 0,100 | $-168{,}69^\circ$ |
>
> Escribiendo con senos (fase de entrada $-90^\circ$ ↔ seno):
>
> $$y(t) = 1{,}80\sin(t - 45^\circ) + 0{,}268\sin(3t - 71{,}57^\circ) + 0{,}100\sin(5t - 78{,}69^\circ) + \cdots\ \text{V}$$
>
> En forma exponencial, en una sola línea: $Y_n = \dfrac{1}{1 + jn}\cdot\dfrac{-j4}{\pi n}$ para $n$ impar.
>
> ![Espectros de entrada y salida del pasabajos](Capitulo-06/images/fig11_espectros_pasabajos.svg)
>
> El 3.er armónico pasa de ser un tercio de la fundamental a cerca de una séptima parte. Con menos contenido en alta frecuencia, la salida **no puede tener saltos**: los bordes se redondean (es la carga y descarga exponencial del capacitor, vista desde la frecuencia).

> **Ejemplo 2 (cuadrada por un pasaaltos).** Si se intercambian R y C (salida en el resistor), $H(\omega) = \dfrac{j\omega}{1 + j\omega}$:
>
> - $H(1) = 0{,}707\angle 45^\circ$
> - $H(3) = 0{,}949\angle 18{,}43^\circ$
> - $H(5) = 0{,}981\angle 11{,}31^\circ$
>
> $$y(t) = 1{,}80\sin(t + 45^\circ) + 0{,}805\sin(3t + 18{,}43^\circ) + 0{,}499\sin(5t + 11{,}31^\circ) + \cdots\ \text{V}$$
>
> Los armónicos altos pasan casi intactos, por eso los **saltos se conservan**. Además, $H(0) = 0$ elimina cualquier componente DC: la salida siempre tiene media cero.
>
> ![Cuadrada a través del pasabajos y del pasaaltos](Capitulo-06/images/fig10_cuadrada_por_filtros.svg)

> **Ejemplo 3 (extraer un armónico con un pasabanda).** Un pasabanda angosto centrado en 3 rad/s:
>
> $$H(\omega) = \frac{j0{,}3\,\omega}{(9 - \omega^2) + j0{,}3\,\omega}$$
>
> | $n$ | $H(n)$ | Amplitud de salida |
> |---|---|---|
> | 1 | $0{,}0375\angle 87{,}85^\circ$ | 0,095 |
> | 3 | $1\angle 0^\circ$ | 0,849 |
> | 5 | $0{,}0933\angle -84{,}64^\circ$ | 0,048 |
> | 7 | $0{,}0524\angle -86{,}99^\circ$ | 0,019 |
>
> $$y(t) \approx 0{,}849\sin(3t) + \text{(términos pequeños)}$$
>
> ![El pasabanda selecciona el tercer armónico](Capitulo-06/images/fig12_pasabanda_tercer_armonico.svg)
>
> La salida es casi una cosinusoide pura de **3 rad/s**, el triple de la frecuencia de entrada. Así funcionan los **multiplicadores de frecuencia** y los **analizadores de espectro** de banco de filtros (como los analizadores por bandas de octava o de tercio de octava que se usan en acústica): cada filtro "mide" un armónico o una banda.

> **Ejemplo 4 (solo con coeficientes).** El diente de sierra de la [página 2](C06-2-Coeficientes-de-Fourier) ($F_0 = \frac12$, $F_n = \frac{j}{2\pi n}$, $\omega_o = 2\pi$) entra a $H(\omega) = \dfrac{2}{2 + j\omega}$:
>
> $$Y_0 = H(0)F_0 = \frac12, \qquad Y_n = \frac{2}{2 + j2\pi n}\cdot\frac{j}{2\pi n} = \frac{j}{2\pi n(1 + j\pi n)}$$
>
> No hace falta resolver ninguna ecuación diferencial: la salida queda completamente determinada por sus coeficientes de Fourier.

## ¿Y si el sistema no es lineal?

Un sistema no lineal **sí** puede crear frecuencias nuevas: con una entrada de frecuencia $\omega_o$, la salida suele contener armónicos $2\omega_o, 3\omega_o, \ldots$ Eso se llama **distorsión armónica** y se cuantifica en la [página siguiente](C06-5-Potencia-Parseval-y-distorsion).

---

← [Anterior: Propiedades y fenómeno de Gibbs](C06-3-Propiedades-y-fenomeno-de-Gibbs) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Potencia, Parseval y distorsión →](C06-5-Potencia-Parseval-y-distorsion)
