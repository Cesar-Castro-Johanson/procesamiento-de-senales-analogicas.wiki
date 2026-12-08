# Cap. 5 · 3. Respuesta a cosinusoides y decibeles

← [Anterior: Propiedades de H(ω)](C05-2-Propiedades-de-H) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Entradas multifrecuencia →](C05-4-Entradas-multifrecuencia)

## La regla entrada–salida

Por linealidad (escalar la entrada escala la salida) e invariancia en el tiempo (retrasar la entrada retrasa la salida), las reglas de la [página anterior](C05-2-Propiedades-de-H) se generalizan a cualquier amplitud y fase:

> $$\lvert F\rvert\cos(\omega t + \theta) \;\rightarrow\; \lvert H(\omega)\rvert\,\lvert F\rvert\cos\big(\omega t + \theta + \angle H(\omega)\big)$$
>
> y lo mismo con senos. Es decir, en estado estacionario:
>
> 1. **Amplitud de salida** = amplitud de entrada **multiplicada** por $\lvert H(\omega)\rvert$.
> 2. **Fase de salida** = fase de entrada **más** $\angle H(\omega)$.
> 3. La **frecuencia no cambia**.

```mermaid
flowchart LR
    A["A cos(ωt + θ)"] --> B["Sistema LTI<br/>H(ω) = M∠φ"] --> C["M·A cos(ωt + θ + φ)"]
```

Conocer $H(\omega)$ basta para saber cómo responde el sistema a **cualquier** cosinusoide, sin volver a analizar el circuito.

> **Consecuencia importante.** Si la respuesta de estado estacionario a una cosinusoide **no** es una cosinusoide de la misma frecuencia, el sistema **no es LTI**. Un sistema LTI no puede crear frecuencias que no estén en su entrada.

## Ejemplos con los filtros de la página 1

> **Ejemplo 1 (pasabajos).** El pasabajos $H(\omega) = \dfrac{1}{1 + j\omega/1000}$ recibe $f_1(t) = 2\cos(500t)$ y, por separado, $f_2(t) = 2\cos(3000t)$.
>
> - $H(500) = \dfrac{1}{1 + j0{,}5} = 0{,}894\angle -26{,}57^\circ$, así que $\;y_1(t) = 1{,}789\cos(500t - 26{,}57^\circ)$.
> - $H(3000) = \dfrac{1}{1 + j3} = 0{,}316\angle -71{,}57^\circ$, así que $\;y_2(t) = 0{,}632\cos(3000t - 71{,}57^\circ)$.
>
> ![Respuesta del pasabajos a dos cosenos](Capitulo-05/images/fig06_pasabajos_dos_entradas.svg)
>
> La entrada de frecuencia alta sale atenuada a menos de un tercio, mientras que la de frecuencia baja casi no cambia.

> **Ejemplo 2 (pasaaltos y seno).** El pasaaltos $H(\omega) = \dfrac{j\omega/1000}{1 + j\omega/1000}$ recibe $f(t) = 3\sin(1000t)$.
>
> $H(1000) = \dfrac{j}{1 + j} = 0{,}707\angle 45^\circ$, así que $\;y(t) = 2{,}12\sin(1000t + 45^\circ)$.
>
> La regla funciona igual con senos: se multiplica la amplitud y se suma la fase.

## Frecuencia de media potencia

Según el [Capítulo 4](C04-4-Potencia-promedio-y-disponible), una cosinusoide de amplitud $A$ entrega $A^2/2$ W a un resistor de 1 Ω. Por eso la razón entre la potencia de la salida y la de la entrada es

$$\frac{P_y}{P_f} = \frac{\lvert H(\omega)\rvert^2\lvert F\rvert^2/2}{\lvert F\rvert^2/2} = \lvert H(\omega)\rvert^2$$

La frecuencia donde $\lvert H(\omega)\rvert^2 = \frac12$ (es decir, $\lvert H\rvert = 1/\sqrt2 \approx 0{,}707$) se llama **frecuencia de media potencia**: es la **frecuencia de corte** $\omega_c$ de los filtros de la página 1. En el Ejemplo 2, la salida entrega exactamente la mitad de la potencia de la entrada.

> **Ejemplo 3 (deducir $\lvert H\rvert$ de una medición).** Un pasabajos convierte $4\sin(50t)$ en $2\sqrt2\sin(50t + \theta)$. Entonces $\lvert H(50)\rvert = \dfrac{2\sqrt2}{4} = \dfrac{1}{\sqrt2}$, y $\omega = 50$ rad/s es su frecuencia de media potencia.

> **Ejemplo 4 (¿es LTI?).** Un sistema convierte $4\cos(10t)$ en $2\cos(10t + 30^\circ) + 0{,}5\cos(20t)$. **No es LTI**: el término de 20 rad/s no estaba en la entrada.

## Respuesta en DC

Con $\omega = 0$, $e^{j0t} = 1$, y la regla dice que una entrada constante $F_0$ produce la salida constante

$$F_0 \;\rightarrow\; H(0)\,F_0$$

donde $H(0)$ es real (propiedad 4).

> **Ejemplo 5.** El sistema $H(\omega) = \dfrac{6 + j\omega}{3 + j\omega}$ recibe $f(t) = 3$. Como $H(0) = 2$, la salida es $y(t) = 6$.

## Medir H(ω) en el laboratorio

La regla entrada–salida sugiere un procedimiento experimental:

1. Con un **generador de señales** de frecuencia variable, aplica $f(t) = \cos(\omega t)$ al circuito y obsérvala en un **osciloscopio**.
2. Para cada frecuencia, mide en la salida la amplitud $\lvert H(\omega)\rvert$ y el desfase $\angle H(\omega)$ respecto de la entrada.
3. Repite para muchas frecuencias y grafica los resultados.

Si la salida no es una cosinusoide pura de la misma frecuencia, el sistema no es LTI. Si tiene componentes que no decaen aunque se apague la entrada, no es disipativo. En ambos casos $H(\omega)$ no describe bien al sistema.

## Decibeles

La amplitud se suele graficar en **decibeles (dB)**:

$$\lvert H(\omega)\rvert_{\mathrm{dB}} = 10\log_{10}\lvert H(\omega)\rvert^2 = 20\log_{10}\lvert H(\omega)\rvert$$

| Amplitud $\lvert H\rvert$ | Potencia $\lvert H\rvert^2$ | dB |
|---|---|---|
| $0{,}01$ | $0{,}0001$ | −40 |
| $0{,}1$ | $0{,}01$ | −20 |
| $1/2$ | $1/4$ | −6 |
| $1/\sqrt2$ | $1/2$ | −3 |
| $1$ | $1$ | 0 |
| $\sqrt2$ | $2$ | 3 |
| $2$ | $4$ | 6 |
| $\sqrt{10}$ | $10$ | 10 |
| $10$ | $100$ | 20 |

Reglas para recordar: **×2 en amplitud = +6 dB**, **×10 en amplitud = +20 dB**, y **media potencia = −3 dB**. Por eso la frecuencia de corte también se llama **frecuencia de −3 dB**. (El decibel es la décima parte de un *bel*, unidad nombrada en honor de Alexander Graham Bell.)

![Amplitud en escala lineal y en decibeles](Capitulo-05/images/fig07_decibeles.svg)

La escala en dB, con el eje de frecuencias **logarítmico**, muestra detalles que la escala lineal oculta: las dos respuestas se ven casi iguales en la escala lineal, pero en dB se aprecia que la de segundo orden cae el doble de rápido (−40 dB por década en lugar de −20). En un buen filtro, la atenuación en la banda bloqueada puede ser de un factor 1000 o más (−60 dB), invisible en una gráfica lineal.

> **Ejemplo 6.** Para el pasabajos de la página 1: $\lvert H(1000)\rvert_{\mathrm{dB}} = 20\log_{10}(0{,}707) = -3$ dB y $\lvert H(3000)\rvert_{\mathrm{dB}} = 20\log_{10}(0{,}316) = -10$ dB.

---

← [Anterior: Propiedades de H(ω)](C05-2-Propiedades-de-H) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Entradas multifrecuencia →](C05-4-Entradas-multifrecuencia)
