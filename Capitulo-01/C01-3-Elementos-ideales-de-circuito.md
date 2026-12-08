# Cap. 1 · 3. Elementos ideales de circuito

← [Anterior: Leyes de Kirchhoff](C01-2-Leyes-de-Kirchhoff) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Números complejos →](C01-4-Numeros-complejos)

Los circuitos reales se modelan con pocos **elementos ideales de dos terminales**, cada uno con una relación $v$–$i$ propia:

| Elemento | Función en el modelo | Relación $v$–$i$ |
|---|---|---|
| Resistor | Disipa energía | $v = R\,i$ |
| Fuente independiente de voltaje | Inyecta energía | $v = v_s$ (fijo) |
| Fuente independiente de corriente | Inyecta energía | $i = i_s$ (fija) |
| Fuentes dependientes | Inyectan energía controlada por otra variable | $v_s$ ó $i_s$ dependen de $v_x$ ó $i_y$ |
| Capacitor | Almacena energía | $i = C\,\dfrac{dv}{dt}$ |
| Inductor | Almacena energía | $v = L\,\dfrac{di}{dt}$ |

## Resistor ideal

![Resistor ideal, cortocircuito y circuito abierto](Capitulo-01/images/fig10_resistor.svg)

**Ley de Ohm:**

$$v = R\,i, \qquad R \ge 0 \;\;(\text{unidad: ohmio, } \Omega = \text{V/A})$$

donde $v$ es la **caída** de voltaje en el sentido de la corriente $i$. Su potencia absorbida nunca es negativa:

$$p = v\,i = i^2 R = \frac{v^2}{R} \ge 0$$

Por eso un resistor **solo puede disipar** energía (la convierte en calor); nunca la inyecta.

> **Ejemplo 1 (atención al sentido de la flecha).** Un resistor tiene una caída de 10 V (+ a la izquierda) y la flecha de su corriente apunta de derecha a izquierda con $i = -2\,\text{A}$. Calcula $R$ y la potencia.
>
> La ley de Ohm exige usar la corriente **en el sentido de la caída** (de izquierda a derecha). Ese valor es $+2\,\text{A}$ (el signo se invierte al invertir la flecha). Entonces:
>
> $$R = \frac{10\,\text{V}}{2\,\text{A}} = 5\,\Omega, \qquad p = v\,i = 10 \times 2 = 20\,\text{W}$$

### Corto circuito y circuito abierto

| Caso | Resistencia | Consecuencia |
|---|---|---|
| **Corto** | $R = 0$ | $v = 0$ para cualquier corriente. Los dos extremos son **el mismo nodo**. |
| **Abierto** | $R = \infty$ | $i = 0$ para cualquier voltaje. |

En ambos casos la potencia absorbida es cero.

## Fuentes independientes

![Símbolos de fuentes ideales](Capitulo-01/images/fig11_fuentes.svg)

- **Fuente de voltaje independiente**: mantiene una diferencia de potencial $v_s$ entre sus terminales, **sin importar la corriente**. La corriente la determina el resto del circuito.
- **Fuente de corriente independiente**: mantiene una corriente $i_s$, **sin importar el voltaje** entre sus terminales. El voltaje lo determina el resto del circuito.

Los signos + / − de una fuente de voltaje solo fijan la referencia: $v_s$ puede ser positivo o negativo. Del mismo modo, $i_s$ puede ser negativa si la flecha se dibuja al revés.

### Circuitos mal especificados

Algunas conexiones **violan KVL o KCL** y no tienen solución:

- Dos **fuentes de voltaje de valores distintos en paralelo** (por ejemplo 5 V y 8 V): KVL exigiría que el mismo par de nodos tenga 5 V y 8 V a la vez.
- Dos **fuentes de corriente distintas en serie** (o una fuente de corriente en serie con un circuito abierto): KCL exigiría que la misma corriente tenga dos valores.

> **Ejemplo 2 (fuentes de corriente y KCL).** En el circuito, una fuente de 5 A entrega corriente hacia arriba al nodo superior, y una fuente de 1 A extrae corriente hacia abajo. Calcula $v$.
>
> ![Circuito con dos fuentes de corriente y dos resistores](Capitulo-01/images/fig12_fuentes_corriente.svg)
>
> El tramo superior es un único nodo (un corto), y el inferior otro. Los dos resistores y las dos fuentes están **en paralelo**, así que comparten el mismo voltaje $v$ (caída de arriba hacia abajo). Corrientes de los resistores: $v/2$ y $v/3$.
>
> **KCL en el nodo superior** (entra 5 A; salen $v/2$, $v/3$ y 1 A):
>
> $$5 = \frac{v}{2} + \frac{v}{3} + 1 \;\;\Rightarrow\;\; \frac{5v}{6} = 4 \;\;\Rightarrow\;\; v = 4{,}8\,\text{V}$$
>
> Corrientes: $i_{2\Omega} = 2{,}4\,\text{A}$, $i_{3\Omega} = 1{,}6\,\text{A}$ (y $2{,}4 + 1{,}6 + 1 = 5$ ✔).
>
> **Potencias:** resistor de 2 Ω: $+11{,}52\,\text{W}$; resistor de 3 Ω: $+7{,}68\,\text{W}$; fuente de 1 A: $+4{,}8\,\text{W}$ (absorbe); fuente de 5 A: $-24\,\text{W}$ (entrega). Suma: $11{,}52 + 7{,}68 + 4{,}8 - 24 = 0$ ✔.

## Fuentes dependientes (controladas)

Tienen la misma característica que las independientes, pero su valor **depende de un voltaje $v_x$ o de una corriente $i_y$ medidos en otra parte del circuito**. Se dibujan con un **rombo**.

| Tipo | Relación | Constante |
|---|---|---|
| Voltaje controlado por voltaje | $v_s = A\,v_x$ | $A$ (sin unidades) |
| Voltaje controlado por corriente | $v_s = B\,i_y$ | $B$ (en Ω) |
| Corriente controlada por voltaje | $i_s = C\,v_x$ | $C$ (en siemens, S = Ω⁻¹) |
| Corriente controlada por corriente | $i_s = D\,i_y$ | $D$ (sin unidades) |

![Circuito con una fuente de voltaje dependiente](Capitulo-01/images/fig13_dependiente.svg)

> **Ejemplo 3 (fuente de voltaje controlada por corriente).** Una fuente de 12 V alimenta un resistor de 2 Ω (corriente $i_x$) en serie con una fuente dependiente $v_s = 3\,i_x$ (con el + arriba). Calcula $i_x$ y las potencias.
>
> **KVL** (sentido horario; la fuente de 12 V es una subida y los otros dos elementos son caídas):
>
> $$12 = 2\,i_x + 3\,i_x \;\;\Rightarrow\;\; i_x = 2{,}4\,\text{A}, \qquad v_s = 3 \times 2{,}4 = 7{,}2\,\text{V}$$
>
> | Elemento | Potencia absorbida |
> |---|---|
> | Resistor 2 Ω | $2 \times 2{,}4^2 = +11{,}52\,\text{W}$ |
> | Fuente dependiente | $7{,}2 \times 2{,}4 = +17{,}28\,\text{W}$ |
> | Fuente 12 V | $-12 \times 2{,}4 = -28{,}8\,\text{W}$ |
> | **Suma** | $\mathbf{0}$ ✔ |
>
> Observa que la fuente dependiente aquí **absorbe** potencia: una fuente dependiente no siempre entrega energía.

## Capacitor e inductor

![Símbolos del capacitor y del inductor](Capitulo-01/images/fig14_capacitor_inductor.svg)

$$i = C\,\frac{dv}{dt} \;\;(\text{capacitor}), \qquad v = L\,\frac{di}{dt} \;\;(\text{inductor})$$

- **Capacitancia** $C \ge 0$, en farads: $1\,\text{F} = 1\,\text{A·s/V}$.
- **Inductancia** $L \ge 0$, en henrios: $1\,\text{H} = 1\,\text{V·s/A}$.
- En ambos, $v$ es la caída en el sentido de la corriente $i$.

### Almacenan energía (no la disipan)

Para el capacitor, $p = v\,i = \dfrac{d}{dt}\!\left(\tfrac12 C v^2\right)$. La energía almacenada es:

$$w_C = \tfrac{1}{2}\,C\,v^2 \qquad\qquad w_L = \tfrac{1}{2}\,L\,i^2$$

Cuando $p > 0$ el elemento **toma** energía del circuito; cuando $p < 0$ la **devuelve**. El capacitor almacena energía en el campo eléctrico (separación de cargas entre sus placas) y el inductor en el campo magnético creado por su corriente.

### Comportamiento en DC y en AC

- **DC** (voltajes y corrientes constantes): $\frac{dv}{dt} = 0$ y $\frac{di}{dt} = 0$, por lo tanto el **capacitor se comporta como un abierto** ($i = 0$) y el **inductor como un corto** ($v = 0$).
- **AC** (señales que varían en el tiempo): ambos responden de forma distinta a un abierto o un corto y almacenan y devuelven energía. Su análisis comienza en el Capítulo 3 del libro.

> **Ejemplo 4 (relaciones $v$–$i$ y energía).**
>
> - Un capacitor de $C = 2\,\mu\text{F}$ ve crecer su voltaje linealmente de 0 a 5 V en 1 ms. Su corriente es $i = C\,\dfrac{\Delta v}{\Delta t} = 2\times10^{-6} \times \dfrac{5}{10^{-3}} = 10\,\text{mA}$, y a los 5 V almacena $\tfrac12 C v^2 = \tfrac12 (2\times10^{-6})(25) = 25\,\mu\text{J}$.
> - Un inductor de $L = 10\,\text{mH}$ ve crecer su corriente linealmente de 0 a 2 A en 4 ms. Su voltaje es $v = L\,\dfrac{\Delta i}{\Delta t} = 10\times10^{-3} \times \dfrac{2}{4\times10^{-3}} = 5\,\text{V}$, y a los 2 A almacena $\tfrac12 L i^2 = \tfrac12 (10\times10^{-3})(4) = 20\,\text{mJ}$.

![Circuito DC con inductor y capacitor](Capitulo-01/images/fig15_dc_L_C.svg)

> **Ejemplo 5 (circuito DC con L y C).** La fuente es de 12 V constante. Calcula la corriente de la fuente y el voltaje del capacitor.
>
> En DC reemplazamos el inductor por un **corto** y el capacitor por un **abierto**. Queda un lazo simple de 12 V con resistores de 4 Ω y 2 Ω en serie:
>
> $$i = \frac{12}{4 + 2} = 2\,\text{A}$$
>
> El capacitor está en paralelo con el resistor de 2 Ω, así que $v_C = 2 \times 2 = 4\,\text{V}$.

---

← [Anterior: Leyes de Kirchhoff](C01-2-Leyes-de-Kirchhoff) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Números complejos →](C01-4-Numeros-complejos)
