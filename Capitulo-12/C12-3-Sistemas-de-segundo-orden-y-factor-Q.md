# Cap. 12 · 3. Sistemas de 2º orden y factor Q

← [Anterior: Filtros de 1er y 2º orden](C12-2-Filtros-de-primer-y-segundo-orden) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Filtros Butterworth →](C12-4-Filtros-Butterworth)

---

## 3.1 Polinomio característico y tipos de respuesta

Un sistema LTIC estable de 2º orden tiene polinomio característico

$$P(s) = (s-p_1)(s-p_2) = s^2 + 2\alpha s + \omega_o^2,$$

con

$$\omega_o = \sqrt{p_1p_2}, \qquad 2\alpha = -(p_1+p_2), \qquad p_{1,2} = -\alpha \pm \sqrt{\alpha^2-\omega_o^2}.$$

Según la relación entre $\omega_o$ (frecuencia de resonancia no amortiguada) y $\alpha$ (coeficiente de amortiguamiento), la respuesta a entrada cero toma una de tres formas:

| Caso | Condición | Polos | Respuesta a entrada cero |
|---|---|---|---|
| Subamortiguado | $\omega_o > \alpha$ | complejos conjugados | $A e^{-\alpha t}\cos(\omega_d t + \theta)$, con $\omega_d = \sqrt{\omega_o^2-\alpha^2}$ |
| Críticamente amortiguado | $\omega_o = \alpha$ | real doble en $-\alpha$ | $e^{-\alpha t}(A + Bt)$ |
| Sobreamortiguado | $\omega_o < \alpha$ | dos reales distintos | $A e^{p_1 t} + B e^{p_2 t}$ |

![Polos y respuestas a entrada cero](Capitulo-12/images/fig09_respuestas_entrada_cero.svg)

*Figura 1. Polos (izquierda) y respuesta a entrada cero con $y(0)=1$ y $y'(0)=0$ (derecha), para $\omega_o = 300$ rad/s. El círculo punteado tiene radio $\omega_o$.*

> **Ejemplo 1.** Con $\omega_o = 300$ rad/s:
>
> - $\alpha = 60$: polos $-60 \pm j293{,}9$. Subamortiguado, oscila a $\omega_d \approx 294$ rad/s.
> - $\alpha = 300$: polo doble en $-300$. Críticamente amortiguado.
> - $\alpha = 750$: polos en $-62{,}6$ y $-1437{,}4$. Sobreamortiguado. El polo cercano al eje $j\omega$ domina la cola lenta.
>
> En el caso subamortiguado los polos están sobre el círculo de radio $\omega_o$. En el sobreamortiguado cumplen $p_1p_2 = \omega_o^2$.

## 3.2 El factor de calidad Q

$$Q \equiv \frac{\omega_o}{2\alpha}.$$

- $Q > 1/2$: subamortiguado.
- $Q = 1/2$: críticamente amortiguado.
- $Q < 1/2$: sobreamortiguado.

$Q$ tiene tres interpretaciones útiles: como ancho de banda, como energía y como número de oscilaciones. Las tres últimas filas son aproximaciones válidas para $Q \gg 1$.

| Interpretación | Expresión |
|---|---|
| Definición | $Q = \omega_o/2\alpha$ |
| Pasabanda | frecuencia central ÷ ancho de banda de 3 dB |
| Energía | $\approx 2\pi\ \times$ (energía almacenada ÷ energía disipada por ciclo) |
| Conteo | $\approx$ número de ciclos visibles de la oscilación libre |

### 3.2.1 Interpretación como ancho de banda

El RLC serie de la Figura 2, tomando la salida en $R$, es un **pasabanda**:

![RLC serie pasabanda](Capitulo-12/images/fig10_rlc_pasabanda.svg)

$$\hat H(s) = \frac{R}{Ls + R + \frac{1}{Cs}} = \frac{(R/L)\,s}{s^2 + (R/L)s + \frac{1}{LC}},$$

de donde $2\alpha = R/L$ y $\omega_o = 1/\sqrt{LC}$. Su respuesta en frecuencia es

$$H(\omega) = \frac{2\alpha\omega}{2\alpha\omega + j(\omega^2-\omega_o^2)}.$$

- **Pico.** Vale $\lvert H(\omega_o)\rvert = 1$ en la frecuencia central $\omega_o$.
- **Frecuencias de 3 dB.** Imponiendo $\lvert H\rvert^2 = 1/2$ resulta $\lvert\omega^2-\omega_o^2\rvert = 2\alpha\omega$, cuyas raíces positivas son

$$\omega_{u} = \alpha + \sqrt{\alpha^2+\omega_o^2}, \qquad \omega_{l} = -\alpha + \sqrt{\alpha^2+\omega_o^2}.$$

- **Ancho de banda.** Es exactamente $\omega_u - \omega_l = 2\alpha$. Por eso

$$Q = \frac{\omega_o}{2\alpha} = \frac{\text{frecuencia central}}{\text{ancho de banda de 3 dB}}.$$

Además, $\omega_u\omega_l = \omega_o^2$: la frecuencia central es la **media geométrica** de las de 3 dB. Por eso $\omega_u$ y $\omega_l$ no están a la misma distancia de $\omega_o$, salvo cuando $Q$ es grande.

> **Ejemplo 2.** Con $L = 10$ mH y $C = 1$ µF, $\omega_o = 1/\sqrt{10^{-8}} = 10^4$ rad/s ($f_o \approx 1592$ Hz). Para obtener un $Q$ dado se necesita $R = 2\alpha L = \omega_o L/Q = 100/Q$ Ω.
>
> | $Q$ | $R$ | $2\alpha$ [rad/s] | $\omega_l$ [rad/s] | $\omega_u$ [rad/s] |
> |---|---|---|---|---|
> | 8 | 12,5 Ω | 1250 | 9395 | 10 645 |
> | 1 | 100 Ω | 10 000 | 6180 | 16 180 |
> | 0,4 | 250 Ω | 25 000 | 3508 | 28 508 |
>
> Con $Q = 8$, las frecuencias de 3 dB quedan casi simétricas: $\omega_u$ está 645 rad/s por encima de $\omega_o$ y $\omega_l$ está 605 rad/s por debajo. Con $Q = 1$ la asimetría ya es fuerte.

![Pasabanda para distintos Q](Capitulo-12/images/fig11_pasabanda_Q.svg)

*Figura 3. $\lvert H(\omega)\rvert$ del pasabanda del Ejemplo 2 para $Q = 8$, $1$ y $0{,}4$. Todas las curvas valen 1 en $\omega_o$. Al subir $Q$, la banda se angosta.*

### 3.2.2 Interpretación energética

En el caso subamortiguado con $Q\gg1$, la potencia instantánea $\lvert y(t)\rvert^2$ tiene envolvente $\propto e^{-2\alpha t}$, con constante de tiempo $\tau_d = 1/2\alpha$. El período de oscilación es $T = 2\pi/\sqrt{\omega_o^2-\alpha^2}\approx 2\pi/\omega_o$. Entonces

$$Q = \frac{\omega_o}{2\alpha} \approx 2\pi\frac{\tau_d}{T} = 2\pi\,\frac{\text{energía almacenada}}{\text{energía disipada en un ciclo}}.$$

> **Ejemplo 3.** Un diapasón de 440 Hz pierde el 0,5 % de su energía en cada ciclo. Entonces
>
> - $Q \approx 2\pi/0{,}005 \approx 1257$;
> - $\alpha = \omega_o/2Q = 2\pi\cdot 440/(2\cdot 1257) \approx 1{,}1$ s⁻¹;
> - la energía decae con constante $\tau_d = 1/2\alpha \approx 0{,}45$ s;
> - la amplitud decae como $e^{-1{,}1t}$.

### 3.2.3 Interpretación de conteo

Con $Q\gg1$, la oscilación libre tiene período $T\approx 2\pi/\omega_o$. En un intervalo $\pi/\alpha$ caben

$$\frac{\pi/\alpha}{2\pi/\omega_o} = \frac{\omega_o}{2\alpha} = Q \ \text{ciclos}.$$

Al cabo de $\pi/\alpha$, la envolvente vale $e^{-\pi} \approx 4{,}3\,\%$ de la inicial, que ya cuesta distinguir. Por eso **$Q$ es aproximadamente el número de ciclos visibles** antes de que la oscilación se apague.

![Interpretación de conteo del factor Q](Capitulo-12/images/fig12_conteo_Q.svg)

*Figura 4. Oscilación libre con $Q = 10$ y $f_o = 100$ Hz. En $\pi/\alpha = 100$ ms caben unos 10 ciclos.*

> **Ejemplo 4.** Un panel de madera golpeado oscila con período $T = 5$ ms, y en el registro de un acelerómetro se ven unos 12 ciclos antes de que la oscilación se pierda. Entonces
>
> - $Q \approx 12$;
> - $\alpha = \omega_o/2Q = (2\pi/0{,}005)/24 \approx 52$ s⁻¹;
> - la oscilación dura unos $\pi/\alpha \approx 60$ ms, que equivale a 12 períodos de 5 ms.
>
> El ejemplo del diapasón (Ejemplo 3) da el mismo resultado: en $\pi/\alpha \approx 2{,}86$ s caben $440\cdot 2{,}86 \approx 1257$ ciclos, igual a su $Q$.

Cuando $Q\to\infty$ (sin disipación), el circuito es **resonante puro** ([Cap. 5](C05-Indice)). Los sistemas de $Q$ alto son "casi resonantes". En la página siguiente veremos que **los buenos pasabajos de orden alto necesitan secciones de $Q$ alto**.

> **Conexión con acústica/audio.** El $Q$ aparece en todo el audio: es el parámetro "Q" o "ancho de banda" de un ecualizador paramétrico, la selectividad de una caja bass-reflex, el $Q_{ts}$ de un altavoz en los parámetros de Thiele-Small y la duración del decaimiento de los modos de una sala. Un modo con $Q$ alto se oye como una nota que "cuelga". La interpretación de conteo permite estimarlo a ojo sobre una respuesta al impulso.

---

← [Anterior: Filtros de 1er y 2º orden](C12-2-Filtros-de-primer-y-segundo-orden) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Filtros Butterworth →](C12-4-Filtros-Butterworth)
