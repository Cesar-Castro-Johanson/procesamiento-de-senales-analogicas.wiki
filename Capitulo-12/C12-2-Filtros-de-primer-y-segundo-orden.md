# Cap. 12 · 2. Filtros de 1er y 2º orden con op-amps

← [Anterior: Filtros ideales](C12-1-Filtros-ideales) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Sistemas de 2º orden y factor Q →](C12-3-Sistemas-de-segundo-orden-y-factor-Q)

---

## 2.1 El punto de partida: el RC de primer orden

El filtro más simple es el divisor RC que ya estudiamos en el [Cap. 5](C05-Indice):

![Pasabajos RC pasivo](Capitulo-12/images/fig05_rc_pasabajos.svg)

$$\hat H(s) = \frac{1/RC}{s + 1/RC}, \qquad H(\omega) = \frac{1}{1 + j\omega/\omega_c}, \qquad \omega_c = \frac{1}{RC}.$$

> **Ejemplo 1.** Con $R = 1{,}6$ kΩ y $C = 100$ nF, el corte es $\omega_c = 1/(1600\cdot 10^{-7}) = 6250$ rad/s, es decir, $f_c \approx 995$ Hz.
>
> | $\omega/\omega_c$ | $\lvert H\rvert$ | dB | fase |
> |---|---|---|---|
> | 0,5 | 0,894 | −0,97 | −26,6° |
> | 1 | 0,707 | −3,01 | −45° |
> | 2 | 0,447 | −6,99 | −63,4° |
> | 10 | 0,0995 | −20,0 | −84,3° |
>
> Una octava por encima del corte, la señal solo baja unos 4 dB más (de −3 a −7 dB). La caída es lenta: **−20 dB/década**.

![Primer y segundo orden comparados con el ideal](Capitulo-12/images/fig06_primer_segundo_orden_vs_ideal.svg)

*Figura 1. (a) Amplitud y (b) fase del pasabajos de 1er orden y de un 2º orden con $Q = 0{,}707$, frente al pasabajos ideal (línea discontinua).*

El 1er orden está lejos del rectángulo ideal. Una sección de 2º orden mejora la caída (−40 dB/década), pero tampoco alcanza. Necesitamos **orden alto**. La estrategia práctica es escribir $\hat H(s)$ de orden $n$ como **producto de secciones de 2º orden** (y una de 1er orden si $n$ es impar) e implementar cada factor por separado:

$$\hat H(s) = \hat H_1(s)\,\hat H_2(s)\cdots \hat H_k(s).$$

## 2.2 ¿Por qué filtros activos?

Si conectamos dos filtros RC pasivos en cascada, el segundo **carga** al primero y la función de transferencia total **no** es el producto de las dos. Ya lo vimos en el [Cap. 3](C03-Indice).

Un op-amp (casi) no toma corriente en sus entradas y tiene una salida de impedancia muy baja. Por eso cada **sección activa** se comporta igual conectada o aislada, y la cascada vale exactamente el producto $\hat H_1\hat H_2\cdots$.

## 2.3 Pasabajos activo de 1er orden

![Pasabajos activo de primer orden](Capitulo-12/images/fig07_activo_primer_orden.svg)

*Figura 2. Un RC seguido de un amplificador no inversor de ganancia $K$.*

El RC fija el polo y el amplificador no inversor fija la ganancia:

$$\hat H_a(s) = \frac{K/RC}{s + 1/RC}, \qquad K = 1 + \frac{R_1}{R_2}.$$

Si $R_1 = 0$ y $R_2 = \infty$ (seguidor de voltaje), entonces $K = 1$.

> **Ejemplo 2.** Con $R = 10$ kΩ, $C = 15$ nF y $R_1 = R_2 = 10$ kΩ:
>
> - polo en $s = -1/RC = -6667$ rad/s, es decir, $f_c \approx 1061$ Hz;
> - ganancia de continua $K = 2$ (+6 dB);
> - $\hat H_a(s) = \dfrac{13\,333}{s + 6667}$.

## 2.4 Pasabajos activo de 2º orden: circuito Sallen-Key

![Circuito Sallen-Key pasabajos](Capitulo-12/images/fig08_sallen_key.svg)

*Figura 3. Pasabajos Sallen-Key. $C_1$ lleva realimentación desde la salida al nodo entre $R_3$ y $R_4$.*

Su función de transferencia tiene la forma estándar de 2º orden:

$$\hat H_b(s) = \frac{K\omega_o^2}{s^2 + 2\alpha s + \omega_o^2},$$

con

$$K = 1 + \frac{R_1}{R_2},\qquad \omega_o = \frac{1}{\sqrt{R_3R_4C_1C_2}},\qquad \alpha = \frac{1}{2R_3C_1} + \frac{1}{2R_4C_1} + \frac{1-K}{2R_4C_2}.$$

La deducción con KCL en los dos nodos es un buen ejercicio; aquí usamos el resultado.

- $\omega_o$ es la **frecuencia de resonancia no amortiguada**.
- $\alpha$ es el **coeficiente de amortiguamiento**.
- Su cociente define el **factor de calidad** $Q = \omega_o/2\alpha$, que estudiaremos en la página siguiente.

> **Ejemplo 3 (análisis).** Sea $R_3 = R_4 = 10$ kΩ, $C_1 = 22$ nF y $C_2 = 10$ nF.
>
> - $\omega_o = \dfrac{1}{10^4\sqrt{22\cdot10^{-9}\cdot 10\cdot10^{-9}}} \approx 6742$ rad/s, es decir, $f_o \approx 1073$ Hz.
> - Con **$K = 1$** (seguidor): $\alpha = \dfrac{1}{R C_1} = \dfrac{1}{10^4\cdot 22\cdot10^{-9}} \approx 4545$ s⁻¹, por lo que $Q = \dfrac{6742}{2\cdot 4545} \approx 0{,}742$.
> - Con **$K = 1{,}5$** ($R_1 = 5$ kΩ, $R_2 = 10$ kΩ): el último término de $\alpha$ resta $\dfrac{0{,}5}{2\cdot 10^4\cdot 10^{-8}} = 2500$, así que $\alpha \approx 2045$ s⁻¹ y $Q \approx 1{,}65$.
>
> Sin tocar los capacitores, **subir la ganancia sube el $Q$**. Con estos valores, $\alpha$ se anula para $K \approx 1{,}91$. Por encima de ese valor los polos pasan al RHP y el circuito **oscila**.

Los dos circuitos son estables (con $\alpha > 0$) y tienen ganancia de continua $K \geq 1$. Su respuesta se ajusta solo con resistencias y capacitores. En la [Página 5](C12-5-Implementacion-en-cascada) los usaremos como bloques para armar filtros de orden alto.

> **Conexión con acústica/audio.** El Sallen-Key con ganancia unitaria es el bloque más usado en los filtros de audio analógicos: crossovers activos, filtros antialiasing antes de un conversor A/D y filtros de reconstrucción después de un D/A. Como el op-amp está en configuración de seguidor, el ruido y la distorsión que agrega son muy bajos.

---

← [Anterior: Filtros ideales](C12-1-Filtros-ideales) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Sistemas de 2º orden y factor Q →](C12-3-Sistemas-de-segundo-orden-y-factor-Q)
