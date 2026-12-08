# Cap. 5 · 2. Propiedades de H(ω)

← [Anterior: Respuesta en frecuencia](C05-1-Respuesta-en-frecuencia) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Respuesta a cosinusoides →](C05-3-Respuesta-a-cosinusoides)

La respuesta en frecuencia de **todo** circuito LTI cumple estas propiedades:

| # | Propiedad | Expresión |
|---|---|---|
| 1 | Simetría conjugada | $H(-\omega) = H^{\ast}(\omega)$ |
| 2 | Amplitud par | $\lvert H(-\omega)\rvert = \lvert H(\omega)\rvert$ |
| 3 | Fase impar | $\angle H(-\omega) = -\angle H(\omega)$ |
| 4 | Respuesta DC real | $H(0)$ es un número real |
| 5 | Respuesta a $e^{j\omega t}$ | $e^{j\omega t} \;\rightarrow\; H(\omega)\,e^{j\omega t}$ |

## Simetría conjugada (propiedades 1 a 4)

La frecuencia $\omega$ entra en $H(\omega)$ solo a través de las impedancias $j\omega L$ y $\frac{1}{j\omega C}$, y ambas cumplen

$$Z(-\omega) = Z^{\ast}(\omega), \qquad \text{por ejemplo} \quad -j\omega L = (j\omega L)^{\ast}$$

Como todas las demás cantidades del circuito son reales, cualquier combinación de estas impedancias hereda la misma propiedad. Lo mismo ocurre con las EDOs de **coeficientes reales**. De ahí:

- **Propiedad 2:** el módulo de un conjugado es el mismo, así que la amplitud es una **función par**.
- **Propiedad 3:** el conjugado tiene el ángulo opuesto, así que la fase es una **función impar**.
- **Propiedad 4:** con $\omega = 0$, la propiedad 1 da $H(0) = H^{\ast}(0)$, y solo los números reales son iguales a su conjugado.

![Simetría de la amplitud y de la fase del pasabajos](Capitulo-05/images/fig05_simetria.svg)

Por esta simetría basta con graficar $H(\omega)$ para $\omega \ge 0$, como se hace casi siempre en la práctica. Las frecuencias negativas solo aparecen al escribir señales reales con exponenciales complejas (por ejemplo $\cos\omega t = \frac12 e^{j\omega t} + \frac12 e^{-j\omega t}$).

> **Ejemplo 1 (comprobar la simetría).** Para el pasabajos $H(\omega) = \dfrac{1}{1 + j\omega/1000}$:
>
> $$H(-\omega) = \frac{1}{1 - j\omega/1000} = \left(\frac{1}{1 + j\omega/1000}\right)^{\ast} = H^{\ast}(\omega)$$
>
> La simetría se cumple ✔.
>
> Y $H(0) = 1$ es real ✔.

> **Ejemplo 2 (¿puede ser la respuesta en frecuencia de un circuito?).**
>
> - $H(\omega) = \dfrac{j}{2 + j\omega}$: **no**, porque $H(0) = j/2$ no es real.
> - $H(\omega) = \dfrac{1}{1 + \omega}$: **no**, porque $\lvert H(-\omega)\rvert = \dfrac{1}{\lvert 1 - \omega\rvert} \ne \lvert H(\omega)\rvert$: su amplitud no es par.
> - $H(\omega) = \dfrac{5 - \omega^2}{3 + j\omega}$: **sí** cumple la simetría conjugada ($\omega^2$ viene de $(j\omega)^2 = -\omega^2$), y $H(0) = 5/3$ es real.

## La exponencial compleja como "función propia" (propiedad 5)

La propiedad 5 resume, en una sola línea, la respuesta en estado estacionario a cosenos **y** a senos. Escribiendo $H(\omega)e^{j\omega t} = \lvert H\rvert e^{j(\omega t + \angle H)}$ y separando partes real e imaginaria:

$$\cos(\omega t) \;\rightarrow\; \lvert H(\omega)\rvert\cos(\omega t + \angle H(\omega))$$

$$\sin(\omega t) \;\rightarrow\; \lvert H(\omega)\rvert\sin(\omega t + \angle H(\omega))$$

Estas dos reglas también se deducen de $Y = H(\omega)F$ con $F = 1$ (coseno) y $F = -j$ (seno).

Como la salida ante $e^{j\omega t}$ es la **misma** señal multiplicada por una constante, $e^{j\omega t}$ se llama **función propia** (*eigenfunction*) del sistema LTI, y $H(\omega)$ es el correspondiente **valor propio**. Esta idea es la base de todo el análisis de Fourier.

> **Ejemplo 3 (entrada con exponenciales).** Un sistema con $H(\omega) = \dfrac{1}{1 + j\omega}$ recibe $f(t) = 3 + 2e^{j2t} + 2e^{-j2t}$. Calcula $y(t)$.
>
> Por superposición, cada exponencial se multiplica por $H$ evaluada en su frecuencia:
>
> $$y(t) = 3H(0) + 2H(2)e^{j2t} + 2H(-2)e^{-j2t}$$
>
> Con $H(0) = 1$ y $H(2) = \dfrac{1}{1 + j2} = 0{,}447\angle -63{,}43^\circ$, y como $H(-2) = H^{\ast}(2)$, los dos últimos términos son conjugados y su suma es el doble de la parte real de uno de ellos:
>
> $$y(t) = 3 + 2\,\mathrm{Re}\lbrace 2H(2)e^{j2t}\rbrace = 3 + 1{,}79\cos(2t - 63{,}43^\circ)$$
>
> Era de esperar: $2e^{j2t} + 2e^{-j2t} = 4\cos(2t)$, y la salida es real.

---

← [Anterior: Respuesta en frecuencia](C05-1-Respuesta-en-frecuencia) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Respuesta a cosinusoides →](C05-3-Respuesta-a-cosinusoides)
