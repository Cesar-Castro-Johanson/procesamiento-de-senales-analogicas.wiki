# Cap. 1 · 1. Voltaje, corriente y potencia

← [Índice del Cap. 1](C01-Indice) | [Siguiente: Leyes de Kirchhoff →](C01-2-Leyes-de-Kirchhoff)

Los modelos de circuitos se construyen con **elementos de dos terminales**. Cada elemento representa un posible camino para el flujo de carga eléctrica y se describe con tres variables: **voltaje**, **corriente** y **potencia**.

![Convención de signos de un elemento de dos terminales](Capitulo-01/images/fig01_convencion.svg)

*Un elemento con su polaridad (+ / −) y el sentido de referencia de la corriente.*

## Definiciones

| Variable | Símbolo | Definición | Unidad (SI) |
|---|---|---|---|
| Voltaje | $v$ | $v = \dfrac{dw}{dq}$ (energía perdida por unidad de carga que va de + a −) | Volt: $1\,\text{V} = 1\,\text{J/C}$ |
| Corriente | $i$ | $i = \dfrac{dq}{dt}$ (carga neta que cruza el elemento por unidad de tiempo) | Ampere: $1\,\text{A} = 1\,\text{C/s}$ |
| Potencia absorbida | $p$ | $p = v\,i = \dfrac{dw}{dt}$ | Watt: $1\,\text{W} = 1\,\text{J/s}$ |

## Voltaje

El voltaje $v$ de un elemento es la **energía que pierden las cargas por cada coulomb** que se mueve del terminal marcado con **+** al terminal marcado con **−**. Equivalentemente, es la energía que **ganan** por coulomb al ir de − a +.

### La polaridad y el signo

Los signos + y − **no** indican si el voltaje es positivo o negativo: solo fijan la **referencia** con la que se define la variable. El signo numérico de $v$ lo dice todo:

- $v > 0$: el terminal + está a mayor potencial que el terminal −.
- $v < 0$: el terminal + está a menor potencial que el terminal −.

![Dos polaridades para la misma situación física](Capitulo-01/images/fig02_polaridad.svg)

*Invertir la polaridad cambia el signo del número, pero describe exactamente lo mismo.*

### Subida y caída de voltaje

- **Caída**: al recorrer un elemento de **+ a −**.
- **Subida**: al recorrer un elemento de **− a +**.

Un elemento con $v = 4\,\text{V}$ es una **caída de 4 V** de + a − y a la vez una **subida de 4 V** de − a +. Esta idea es la base de la ley de voltajes de Kirchhoff.

> **Ejemplo 1.** Un elemento tiene $v = -3\,\text{V}$ con el + arriba. ¿Qué terminal tiene mayor potencial?
>
> Como $v<0$, el terminal + (arriba) está 3 V **por debajo** del terminal −. Entonces el terminal de **abajo** tiene mayor potencial. Si invertimos la polaridad (+ abajo), el mismo elemento tiene $v = +3\,\text{V}$.

## Voltaje de nodo (potencial eléctrico)

Los puntos donde se conectan los terminales de los elementos se llaman **nodos**. Se elige uno como **nodo de referencia** (símbolo de tierra) con potencial $0\,\text{V}$; es una elección arbitraria, como tomar el nivel del mar como altura cero. El **voltaje de nodo** $v_n$ es la energía ganada por unidad de carga al ir del nodo de referencia al nodo $n$.

El voltaje de un elemento es la diferencia de potencial entre sus terminales:

$$v_{\text{elemento}} = v_{(+)} - v_{(-)}$$

![Nodos y voltajes de nodo](Capitulo-01/images/fig03_nodos.svg)

> **Ejemplo 2.** En la figura, los voltajes de nodo son $v_1 = 5\,\text{V}$, $v_2 = 2\,\text{V}$, $v_3 = -1\,\text{V}$. Supón que los elementos A y B tienen el + a la izquierda y los elementos C, D y E tienen el + arriba. Calcula los voltajes de los elementos.
>
> - $v_A = v_1 - v_2 = 5 - 2 = 3\,\text{V}$
> - $v_B = v_2 - v_3 = 2 - (-1) = 3\,\text{V}$
> - $v_C = v_1 - 0 = 5\,\text{V}$, $v_D = v_2 - 0 = 2\,\text{V}$, $v_E = v_3 - 0 = -1\,\text{V}$
>
> **Cambiar de referencia no cambia los voltajes de los elementos.** Si tomamos el nodo 2 como referencia, los voltajes de nodo pasan a ser $3\,\text{V}$, $0\,\text{V}$ y $-3\,\text{V}$ (todos se desplazan lo mismo), pero $v_A = 3 - 0 = 3\,\text{V}$ sigue igual.

## Corriente

La corriente $i$ de un elemento mide la **carga neta por unidad de tiempo** que lo atraviesa **en el sentido de la flecha** dibujada junto a él.

- $i > 0$: la carga neta fluye en el sentido de la flecha.
- $i < 0$: la carga neta fluye en sentido contrario a la flecha.

> **Ejemplo 3.** Por un elemento pasan 6 C de carga neta de izquierda a derecha en 3 s. Si la flecha de $i$ apunta de izquierda a derecha, $i = 6/3 = 2\,\text{A}$. Si la flecha apuntara de derecha a izquierda, la misma situación física se describiría con $i = -2\,\text{A}$.

La corriente es **flujo neto**: si cruzaran el elemento cantidades iguales de cargas positivas y negativas en el mismo sentido, la corriente sería cero. Además, $i$ no dice *cómo* se transporta la carga, solo cuánta carga neta pasa.

### Elementos en serie y en paralelo

![Elementos en serie y en paralelo](Capitulo-01/images/fig04_serie_paralelo.svg)

- **En serie**: comparten un único camino de corriente → tienen **la misma corriente** (con flechas en el mismo sentido).
- **En paralelo**: están conectados entre el mismo par de nodos → tienen **el mismo voltaje** (con polaridades coincidentes).

## Potencia absorbida

La **potencia absorbida** por un elemento es

$$p = v\,i$$

donde $v$ es la **caída** de voltaje en el sentido de la corriente $i$ (es decir, la corriente **entra por el terminal +**).

![Elementos que absorben y que entregan potencia](Capitulo-01/images/fig05_absorbe_entrega.svg)

| Resultado | Significado |
|---|---|
| $p > 0$ | El elemento **absorbe** energía (la disipa o la almacena). Ej.: un resistor. |
| $p < 0$ | El elemento **entrega** energía al circuito. Ej.: una fuente. |

**Regla práctica para cualquier elemento:**

- Si la corriente **entra por el terminal +**: $p = v\,i$.
- Si la corriente **entra por el terminal −**: $p = -v\,i$.

### Conservación de la energía

En cualquier instante, la energía que entregan las fuentes es exactamente la que absorben los demás elementos, por lo tanto:

$$\sum p_{\text{absorbidas}} = 0$$

(sumando **todos** los elementos del circuito, con su signo).

![Fuente de 12 V con un resistor de 4 ohmios](Capitulo-01/images/fig06_fuente_resistor.svg)

> **Ejemplo 4.** Una fuente de 12 V alimenta un resistor de 4 Ω. La corriente (en sentido horario) es $i = 12/4 = 3\,\text{A}$ (el cálculo se justifica con la ley de Ohm y KVL; ver [página 2](C01-2-Leyes-de-Kirchhoff) y [página 3](C01-3-Elementos-ideales-de-circuito)).
>
> - **Resistor**: la corriente entra por el terminal + (arriba) → $p_R = v\,i = 12 \times 3 = +36\,\text{W}$ (absorbe).
> - **Fuente**: la corriente entra por el terminal − (abajo) y sale por el +, por eso $p_V = -v\,i = -12 \times 3 = -36\,\text{W}$ (entrega).
> - **Balance**: $36 + (-36) = 0$ ✔.

---

← [Índice del Cap. 1](C01-Indice) | [Siguiente: Leyes de Kirchhoff →](C01-2-Leyes-de-Kirchhoff)
