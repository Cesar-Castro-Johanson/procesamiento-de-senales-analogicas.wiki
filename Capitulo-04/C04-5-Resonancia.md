# Cap. 4 · 5. Resonancia

← [Anterior: Potencia promedio y disponible](C04-4-Potencia-promedio-y-disponible) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Formulario y autoevaluación →](C04-6-Formulario-y-autoevaluacion)

## ¿Puede oscilar un circuito sin fuentes?

![Circuitos RC y LC sin fuentes](Capitulo-04/images/fig15_sin_fuente.svg)

**Circuito RC sin fuente (a).** La KVL fasorial es

$$\left(R + \frac{1}{j\omega C}\right) I = 0$$

Como $R + \frac{1}{j\omega C}$ nunca vale cero (su parte real es $R > 0$), la única solución es $I = 0$: **no puede haber** corrientes cosinusoidales sin fuente.

**Circuito LC sin fuente (b).** La KVL fasorial es

$$\left(j\omega L + \frac{1}{j\omega C}\right) I = j\left(\omega L - \frac{1}{\omega C}\right) I = 0$$

que se cumple con **cualquier** $I$ si el paréntesis vale cero, es decir, si

$$\omega = \omega_0 = \frac{1}{\sqrt{LC}}$$

En ese caso son posibles las oscilaciones

$$i(t) = \lvert I\rvert\cos(\omega_0 t + \theta), \qquad v(t) = \frac{\lvert I\rvert}{\omega_0 C}\sin(\omega_0 t + \theta)$$

con cualquier amplitud y fase. $\omega_0$ es la **frecuencia de resonancia** y el fenómeno (oscilaciones cosinusoidales sostenidas en un circuito sin fuentes) se llama **resonancia**. En hertz: $f_0 = \dfrac{\omega_0}{2\pi} = \dfrac{1}{2\pi\sqrt{LC}}$.

La resonancia es posible porque el circuito LC **no es disipativo** (no tiene resistores, ver [Capítulo 3](C03-5-Sistemas-de-orden-n)): la energía pasa una y otra vez del campo eléctrico del capacitor al campo magnético del inductor, sin perderse.

## Circuitos RLC: resonancia serie y paralelo

![RLC en serie y en paralelo](Capitulo-04/images/fig16_rlc_serie_paralelo.svg)

Al agregar un resistor, el circuito se vuelve disipativo y las oscilaciones sin fuente desaparecen. Pero $\omega_0$ sigue siendo una frecuencia muy importante:

$$Z_s = R + j\left(\omega L - \frac{1}{\omega C}\right) \quad (\text{serie}), \qquad \frac{1}{Z_p} = \frac{1}{R} + j\left(\omega C - \frac{1}{\omega L}\right) \quad (\text{paralelo})$$

En $\omega = \omega_0$ las partes imaginarias se anulan y

$$Z_s = Z_p = R$$

| | RLC serie | RLC paralelo |
|---|---|---|
| L y C juntos en $\omega_0$ se comportan como | un **corto** ($j\omega_0 L + \frac{1}{j\omega_0 C} = 0$) | un **abierto** |
| $\lvert Z\rvert$ en $\omega_0$ | **mínima** ($= R$) | **máxima** ($= R$) |
| Con fuente de voltaje: la corriente es | **máxima** | — |
| Con fuente de corriente: el voltaje es | — | **máximo** |
| Nombre | resonancia serie | resonancia paralelo |

Esta sensibilidad a la frecuencia es la base de los **filtros** (Capítulos 5 y 11): por ejemplo, un circuito resonante deja pasar con facilidad las señales cercanas a $\omega_0$ y atenúa las demás.

## Ejemplo: RLC serie en resonancia

![RLC serie alimentado por una fuente cosenoidal](Capitulo-04/images/fig17_rlc_serie_resonancia.svg)

> **Ejemplo 1.** Una fuente $10\cos(\omega t)$ V alimenta en serie $R = 2\,\Omega$, $L = 10$ mH y $C = 100\,\mu$F. Calcula la corriente y los voltajes en resonancia.
>
> **Frecuencia de resonancia:**
>
> $$\omega_0 = \frac{1}{\sqrt{(10\times10^{-3})(100\times10^{-6})}} = 1000\ \text{rad/s} \qquad (f_0 \approx 159\ \text{Hz})$$
>
> **Reactancias en $\omega_0$:** $\;\omega_0 L = 10\,\Omega$ y $\;\dfrac{1}{\omega_0 C} = 10\,\Omega$: se cancelan.
>
> **Corriente:** $Z_s = 2\,\Omega$, así que $I = \dfrac{10}{2} = 5$ A, en fase con la fuente.
>
> **Voltajes:**
>
> $$V_R = 2 \cdot 5 = 10\ \text{V}, \qquad V_L = j10 \cdot 5 = j50\ \text{V}, \qquad V_C = -j10 \cdot 5 = -j50\ \text{V}$$
>
> $V_L + V_C = 0$: juntos, L y C se comportan como un corto. En el tiempo:
>
> $$v_R(t) = 10\cos(1000t)\ \text{V}, \qquad v_L(t) = 50\cos(1000t + 90^\circ)\ \text{V}, \qquad v_C(t) = -v_L(t)$$
>
> ![Voltajes del RLC serie en resonancia](Capitulo-04/images/fig19_formas_onda_resonancia.svg)
>
> **¡El inductor y el capacitor tienen 50 V de amplitud con una fuente de solo 10 V!** No se viola la KVL, porque $v_L + v_C = 0$ en todo instante y $v = v_R$. La razón $\omega_0 L / R = 5$ (que más adelante se llamará **factor de calidad** $Q$) indica cuánto se amplifican esos voltajes. En la práctica, los componentes deben soportarlos.

> **Ejemplo 2 (fuera de resonancia).** Con el mismo circuito a $\omega = 500$ rad/s:
>
> $$Z_s = 2 + j\left(5 - 20\right) = 2 - j15\,\Omega, \qquad \lvert I\rvert = \frac{10}{\lvert 2 - j15\rvert} = 0{,}66\ \text{A}$$
>
> A $\omega = 2000$ rad/s se obtiene $Z_s = 2 + j15\,\Omega$ y la misma amplitud, 0,66 A. En resonancia la corriente es casi **8 veces** mayor.
>
> ![Amplitud de la corriente en función de la frecuencia](Capitulo-04/images/fig18_corriente_vs_frecuencia.svg)
>
> Con un resistor mayor (5 Ω), el pico es más bajo y más ancho: más disipación significa una resonancia menos "selectiva".

---

← [Anterior: Potencia promedio y disponible](C04-4-Potencia-promedio-y-disponible) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Formulario y autoevaluación →](C04-6-Formulario-y-autoevaluacion)
