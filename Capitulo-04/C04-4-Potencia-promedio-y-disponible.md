# Cap. 4 · 4. Potencia promedio y potencia disponible

← [Anterior: Análisis en estado estacionario](C04-3-Analisis-en-estado-estacionario) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Resonancia →](C04-5-Resonancia)

## Potencia instantánea y potencia promedio

En estado estacionario sinusoidal, la potencia que absorbe un elemento, $p(t) = v(t)\,i(t)$, varía con el tiempo: es la **potencia instantánea**. Lo que normalmente interesa es su **valor promedio** en un periodo $T = 2\pi/\omega$:

$$P = \frac{1}{T}\int_0^T v(t)\,i(t)\,dt$$

Por ejemplo, una ampolleta de 60 W absorbe **en promedio** 60 W, aunque su potencia instantánea oscile entre 0 y 120 W.

### La fórmula fasorial

Escribiendo $v(t) = \mathrm{Re}\lbrace Ve^{j\omega t}\rbrace$ e $i(t) = \mathrm{Re}\lbrace Ie^{j\omega t}\rbrace$ y usando $\mathrm{Re}\lbrace C\rbrace = \frac{C + C^{\ast}}{2}$, la potencia instantánea resulta

$$p(t) = \frac12\mathrm{Re}\lbrace V I^{\ast}\rbrace + \frac12\mathrm{Re}\lbrace V I\, e^{j2\omega t}\rbrace$$

El primer término es **constante** y el segundo es una cosinusoide de frecuencia $2\omega$, cuyo promedio es cero. Por lo tanto, la **potencia promedio absorbida** es

$$P = \frac12\,\mathrm{Re}\lbrace V I^{\ast}\rbrace = \frac12\,\lvert V\rvert\,\lvert I\rvert\cos(\theta_V - \theta_I)$$

donde $V$ es la caída de voltaje en el sentido de $I$, y $\theta_V$, $\theta_I$ son sus ángulos. La potencia promedio depende del **desfase** entre voltaje y corriente.

![Potencia instantánea en un resistor y en un inductor](Capitulo-04/images/fig13_potencia_instantanea.svg)

## Resistores: valores rms

Para un resistor, $V = RI$, y entonces

$$P = \frac{R\,\lvert I\rvert^2}{2} = \frac{\lvert V\rvert^2}{2R} = R\,I_{\text{rms}}^2 = \frac{V_{\text{rms}}^2}{R}$$

donde

$$I_{\text{rms}} = \frac{\lvert I\rvert}{\sqrt2}, \qquad V_{\text{rms}} = \frac{\lvert V\rvert}{\sqrt2}$$

son las amplitudes **rms** (o **eficaces**). Con valores rms, las fórmulas de potencia son las mismas que en DC.

> **Ejemplo 1 (red eléctrica).** En una red de 220 V rms (como la de Perú), un calefactor de 100 W tiene una resistencia
>
> $$R = \frac{V_{\text{rms}}^2}{P} = \frac{220^2}{100} = 484\,\Omega$$
>
> El voltaje pico del tomacorriente es $\lvert V\rvert = \sqrt2 \cdot 220 \approx 311$ V. Cuando un tomacorriente dice "220 V", se refiere al valor rms, no al pico.

> **Ejemplo 2 (conviene memorizarlo).** Una señal $f(t) = A\cos(\omega t + \theta)$, aplicada a un resistor de **1 Ω**, entrega una potencia promedio
>
> $$P = \frac{A^2}{2}$$
>
> Esta idea de "potencia de una señal" se usará mucho en los capítulos de Fourier.

## Inductores y capacitores: potencia promedio cero

Para L y C, $V = jXI$ con $X$ real, así que

$$P = \frac12\,\mathrm{Re}\lbrace jX\,\lvert I\rvert^2\rbrace = 0$$

Inductores y capacitores **no absorben potencia neta**: durante medio ciclo toman energía del circuito y durante el otro medio ciclo la devuelven (figura anterior, derecha).

> **Ejemplo 3 (balance de potencia).** Una fuente $10\cos(2t)$ V alimenta en serie un inductor de 2 H y un resistor de 3 Ω. Calcula la potencia promedio de cada elemento.
>
> Con $\omega = 2$: $\;Z_L = j4\,\Omega$ e $\;I = \dfrac{10}{3 + j4} = 2\angle -53{,}13^\circ$ A.
>
> | Elemento | Potencia promedio absorbida |
> |---|---|
> | Resistor | $\dfrac{3 \cdot 2^2}{2} = 6$ W |
> | Inductor | 0 W |
> | Fuente (caída de −10 V en el sentido de $I$) | $\dfrac12\mathrm{Re}\lbrace (-10)(1{,}2 + j1{,}6)\rbrace = -6$ W |
> | **Suma** | **0** ✔ |

## Potencia disponible y máxima transferencia de potencia

¿Cuánta potencia promedio puede entregar una red a una carga externa $Z_L = R_L + jX_L$? Reemplazamos la red por su equivalente de Thevenin, con $Z_T = R_T + jX_T$:

![Red de Thevenin con una carga](Capitulo-04/images/fig14_thevenin_carga.svg)

$$I_L = \frac{V_T}{Z_T + Z_L} \;\;\Rightarrow\;\; P_L = \frac{\lvert V_T\rvert^2\,R_L}{2\,\lvert (R_T + R_L) + j(X_T + X_L)\rvert^2}$$

1. Para cualquier $R_L$, el denominador es mínimo cuando $X_L = -X_T$: la reactancia de la carga **cancela** la de la red.
2. Con eso, $P_L = \dfrac{\lvert V_T\rvert^2 R_L}{2(R_T + R_L)^2}$, que es máxima con $R_L = R_T$, como en el [Capítulo 2](C02-5-Maxima-transferencia-de-potencia).

> **Teorema de máxima transferencia de potencia.** La carga recibe la máxima potencia promedio cuando
>
> $$Z_L = R_T - jX_T = Z_T^{\ast} \qquad (\text{carga adaptada})$$
>
> y esa potencia es la **potencia disponible** de la red:
>
> $$P_a = \frac{\lvert V_T\rvert^2}{8\,R_T}$$

La potencia disponible solo depende de $\lvert V_T\rvert$ y de la parte **real** de $Z_T$. (Aparece un 8 en lugar del 4 del Capítulo 2 porque $\lvert V_T\rvert$ es una amplitud pico: en rms sería $V_{T,\text{rms}}^2/(4R_T)$.)

> **Ejemplo 4 (carga adaptada).** La red del [Ejemplo 5 de Thevenin](C04-3-Analisis-en-estado-estacionario) tiene $V_T = 3 - j3$ V y $Z_T = 1 - j\,\Omega$.
>
> - Carga adaptada: $Z_L = Z_T^{\ast} = 1 + j\,\Omega$ (un resistor de 1 Ω en serie con una inductancia).
> - Potencia disponible: $P_a = \dfrac{\lvert 3 - j3\rvert^2}{8 \cdot 1} = \dfrac{18}{8} = 2{,}25$ W.
>
> Otras cargas reciben menos:
>
> | Carga $Z_L$ | Potencia recibida |
> |---|---|
> | $1 + j\,\Omega$ (adaptada) | 2,25 W |
> | $2 + j\,\Omega$ | 2,00 W |
> | $\sqrt2\,\Omega$ (resistiva, $= \lvert Z_T\rvert$) | 1,86 W |
> | $1\,\Omega$ (resistiva, $= R_T$) | 1,80 W |
>
> Con una carga puramente resistiva no se puede cancelar la reactancia de la red, así que nunca se alcanza $P_a$.

---

← [Anterior: Análisis en estado estacionario](C04-3-Analisis-en-estado-estacionario) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Resonancia →](C04-5-Resonancia)
