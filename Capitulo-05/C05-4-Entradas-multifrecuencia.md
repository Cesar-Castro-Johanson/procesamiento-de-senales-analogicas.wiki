# Cap. 5 · 4. Entradas multifrecuencia

← [Anterior: Respuesta a cosinusoides y decibeles](C05-3-Respuesta-a-cosinusoides) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Sistemas resonantes y no disipativos →](C05-5-Sistemas-resonantes-y-no-disipativos)

## Superposición en frecuencia

Muchas señales reales (voz, música, una señal con ruido) son **sumas de cosinusoides de distintas frecuencias**. Como el sistema es lineal, cada componente se procesa **por separado** con el valor de $H$ en **su propia** frecuencia, y luego se suman las salidas:

> $$f(t) = \sum_{n} \lvert F_n\rvert\cos(\omega_n t + \theta_n) \;\rightarrow\; y(t) = \sum_{n} \lvert H(\omega_n)\rvert\,\lvert F_n\rvert\cos\big(\omega_n t + \theta_n + \angle H(\omega_n)\big)$$

Una componente constante (DC) es el caso $\omega_n = 0$ y se multiplica por $H(0)$.

```mermaid
flowchart LR
    F["f(t) = suma de cosenos"] --> S1["componente ω1<br/>× H(ω1)"]
    F --> S2["componente ω2<br/>× H(ω2)"]
    F --> S3["componente ω3<br/>× H(ω3)"]
    S1 --> Y["y(t) = suma de las salidas"]
    S2 --> Y
    S3 --> Y
```

Procedimiento:

1. Escribe la entrada como suma de cosenos (y/o senos) y de una constante.
2. Evalúa $H(\omega)$ en **cada** frecuencia presente.
3. Aplica la regla entrada–salida a cada término.
4. Suma.

> ⚠️ **Error típico.** No se puede usar un único $H(\omega)$ para toda la señal: cada frecuencia tiene su propia ganancia y su propio desfase.

## Ejemplos

> **Ejemplo 1 (inductor).** Una corriente $i(t) = 3\cos(4t) + \cos(10t)$ A circula por un inductor de 0,5 H. Con la salida igual al voltaje, $H(\omega) = V/I = j0{,}5\,\omega$.
>
> | $\omega$ | $H(\omega)$ | Entrada | Salida |
> |---|---|---|---|
> | 4 | $j2 = 2\angle 90^\circ$ | $3\cos(4t)$ | $6\cos(4t + 90^\circ)$ |
> | 10 | $j5 = 5\angle 90^\circ$ | $\cos(10t)$ | $5\cos(10t + 90^\circ)$ |
>
> $$v(t) = 6\cos(4t + 90^\circ) + 5\cos(10t + 90^\circ)\ \text{V}$$
>
> La componente de 10 rad/s entraba con un tercio de la amplitud de la otra y sale casi igual: el inductor **realza las frecuencias altas**.

> **Ejemplo 2 (señal + ruido en un pasabajos).** Al pasabajos de la página 1, $H(\omega) = \dfrac{1}{1 + j\omega/1000}$, llega una señal útil de 200 rad/s contaminada con "ruido" de 5000 rad/s:
>
> $$f(t) = \cos(200t) + 0{,}5\cos(5000t)$$
>
> - $H(200) = 0{,}981\angle -11{,}31^\circ$
> - $H(5000) = 0{,}196\angle -78{,}69^\circ$
>
> $$y(t) = 0{,}981\cos(200t - 11{,}31^\circ) + 0{,}098\cos(5000t - 78{,}69^\circ)$$
>
> ![Señal más ruido a través del pasabajos](Capitulo-05/images/fig08_senal_mas_ruido.svg)
>
> La señal útil pasa casi intacta, y el ruido baja de 0,5 a 0,098: la relación señal/ruido en amplitud mejora de 2 a 10. Esto es exactamente lo que hace un filtro.

> **Ejemplo 3 (DC + seno en un circuito RL).** En el circuito de la figura, la entrada es el voltaje $f(t) = 4 + 2\sin(3t)$ V y la salida $y(t)$ es el voltaje en el resistor.
>
> ![Circuito RL con entrada DC más seno](Capitulo-05/images/fig09_rl_dc_seno.svg)
>
> Por divisor de voltaje: $H(\omega) = \dfrac{2}{2 + j\omega}$.
>
> - DC: $H(0) = 1$, así que el término 4 sale como 4 (en DC el inductor es un cortocircuito).
> - $\omega = 3$: $H(3) = \dfrac{2}{2 + j3} = 0{,}555\angle -56{,}31^\circ$, así que $2\sin(3t) \to 1{,}109\sin(3t - 56{,}31^\circ)$.
>
> $$y(t) = 4 + 1{,}109\sin(3t - 56{,}31^\circ)\ \text{V}$$

> **Ejemplo 4 (pasabanda).** Al pasabanda RLC de la página 1, $H(\omega) = \dfrac{j2\omega}{(4 - \omega^2) + j\omega}$, entra la corriente $f(t) = \cos(t) + \cos(2t) + \cos(4t)$ A.
>
> | $\omega$ (rad/s) | $H(\omega)$ (Ω) | Término de salida (V) |
> |---|---|---|
> | 1 | $0{,}632\angle 71{,}57^\circ$ | $0{,}632\cos(t + 71{,}57^\circ)$ |
> | 2 | $2\angle 0^\circ$ | $2\cos(2t)$ |
> | 4 | $0{,}632\angle -71{,}57^\circ$ | $0{,}632\cos(4t - 71{,}57^\circ)$ |
>
> ![Espectro de entrada, H y espectro de salida](Capitulo-05/images/fig10_espectro_pasabanda.svg)
>
> Las tres componentes entran con la misma amplitud, pero la de 2 rad/s (la frecuencia central) sale más de tres veces mayor que las otras.

## Una idea clave: el espectro

Las gráficas de barras del Ejemplo 4 son un adelanto del **espectro** de una señal: cuánta amplitud tiene en cada frecuencia. En este lenguaje, un sistema LTI **multiplica el espectro de la entrada por** $H(\omega)$:

$$\text{amplitud de salida en } \omega_n = \lvert H(\omega_n)\rvert \times \text{amplitud de entrada en } \omega_n$$

Por eso un sistema LTI **nunca crea frecuencias nuevas**: solo puede reforzar, atenuar o desfasar las que ya existen. Los capítulos 6 y 7 (serie y transformada de Fourier) extienden esta idea a señales periódicas y no periódicas cualesquiera.

---

← [Anterior: Respuesta a cosinusoides y decibeles](C05-3-Respuesta-a-cosinusoides) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Sistemas resonantes y no disipativos →](C05-5-Sistemas-resonantes-y-no-disipativos)
