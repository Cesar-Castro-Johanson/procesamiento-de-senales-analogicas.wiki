# Cap. 1 · 1. Voltaje, corriente y potencia

← [Índice del Cap. 1](C01-Indice) | [Siguiente: Leyes de Kirchhoff →](C01-2-Leyes-de-Kirchhoff)

## La idea física

Las cargas eléctricas se atraen y se repelen. Cuando una carga se mueve **contra** la fuerza electrostática **gana** energía potencial, igual que una piedra que levantamos contra la gravedad. Cuando se mueve **a favor** de esa fuerza la **pierde**.

En un **modelo de circuito** describimos ese movimiento con dos tipos de variables:

- la **corriente** dice cuánta carga se mueve por segundo;
- el **voltaje** lleva la cuenta de la energía que las cargas ganan o pierden.

Los caminos por donde circulan las cargas se representan con **elementos de dos terminales**, como resistores ($R$), inductores ($L$) y capacitores ($C$). Cada uno se distingue por su **relación voltaje–corriente** ($v$–$i$). Esas relaciones, junto con las leyes de Kirchhoff, bastan para analizar cualquier circuito.

![Convención de signos de un elemento de dos terminales](Capitulo-01/images/fig01_convencion.svg)

## Definiciones

| Variable | Definición | Significado | Unidad SI |
|---|---|---|---|
| Voltaje $v$ | $v = \dfrac{dw}{dq}$ | Energía que **pierde** cada coulomb al ir del terminal + al − | volt: $1\,\text{V} = 1\,\text{J/C}$ |
| Corriente $i$ | $i = \dfrac{dq}{dt}$ | Carga **neta** que cruza el elemento por segundo, en el sentido de la flecha | ampere: $1\,\text{A} = 1\,\text{C/s}$ |
| Potencia absorbida $p$ | $p = v\,i = \dfrac{dw}{dt}$ | Energía que el elemento recibe por segundo | watt: $1\,\text{W} = 1\,\text{J/s}$ |

> **Conservación.** La carga y la energía no se crean ni se destruyen. Cuando decimos que un elemento "genera" o "consume" energía, en realidad la **convierte** entre energía eléctrica y otra forma: calor, energía química, mecánica, etc.

## Voltaje

### Polaridad

Los signos **+** y **−** dibujados en un elemento indican la **polaridad de referencia** de su voltaje. **No** dicen si el voltaje es positivo o negativo: eso lo dice el número.

- $v > 0$: el terminal + está a **mayor** potencial que el terminal −.
- $v < 0$: el terminal + está a **menor** potencial que el terminal −.

![Dos polaridades para la misma situación física](Capitulo-01/images/fig02_polaridad.svg)

En (a) y (b) el elemento es el mismo y su estado también. Al invertir la polaridad se invierte el signo del número, y la descripción física no cambia.

### Caída y subida de voltaje

- Recorrer un elemento de **+ a −** es una **caída** de voltaje.
- Recorrer un elemento de **− a +** es una **subida** de voltaje.

![Caída y subida de voltaje](Capitulo-01/images/fig03_subida_caida.svg)

Un elemento con $v = 4\,\text{V}$ es a la vez una caída de 4 V de izquierda a derecha y una subida de 4 V de derecha a izquierda. Esta idea es la base de la [ley de voltajes de Kirchhoff](C01-2-Leyes-de-Kirchhoff).

> **Ejemplo 1 (leer el signo).** Un elemento tiene $v = -3\,\text{V}$ con el + arriba. ¿Qué terminal está a mayor potencial?
>
> Como $v < 0$, el terminal + (arriba) está **3 V por debajo** del terminal −. Por lo tanto el terminal de **abajo** está a mayor potencial. Si redibujamos la polaridad con el + abajo, el mismo elemento tendrá $v = +3\,\text{V}$.

## Nodos y voltaje de nodo

Los puntos donde se unen los terminales de los elementos se llaman **nodos**. Se elige uno como **nodo de referencia**, marcado con el símbolo de tierra, y se le asigna potencial cero. La elección es **arbitraria**, como tomar el nivel del mar como altura cero, y no implica que ese nodo esté conectado a la tierra física.

El **voltaje de nodo** (o **potencial eléctrico**) $v_n$ es la energía que gana cada coulomb al ir del nodo de referencia al nodo $n$. El voltaje de cualquier elemento es la **diferencia** entre los potenciales de sus terminales:

$$v_{\text{elemento}} = v_{(+)} - v_{(-)}$$

![Voltajes de nodo con dos referencias distintas](Capitulo-01/images/fig04_nodos_referencia.svg)

> **Ejemplo 2 (voltajes de elemento a partir de voltajes de nodo).** En la figura (a), con la referencia abajo, $v_1 = 5\,\text{V}$, $v_2 = 2\,\text{V}$ y $v_3 = -1\,\text{V}$. Calcula $v_A$ y $v_B$.
>
> - $v_A = v_1 - v_2 = 5 - 2 = 3\,\text{V}$
> - $v_B = v_2 - v_3 = 2 - (-1) = 3\,\text{V}$
>
> Ahora toma el **nodo 2 como referencia** (figura b). Todos los potenciales bajan 2 V: el nodo 1 pasa a 3 V, el nodo 3 a −3 V y el nodo inferior a −2 V. Pero:
>
> - $v_A = 3 - 0 = 3\,\text{V}$ y $v_B = 0 - (-3) = 3\,\text{V}$: **no cambian**.
>
> Cambiar la referencia desplaza todos los voltajes de nodo en la misma cantidad, así que las **diferencias** (los voltajes de los elementos) se mantienen.

## Corriente

La corriente $i$ de un elemento es la **carga neta** que lo atraviesa por segundo **en el sentido de la flecha** dibujada junto a él.

- $i > 0$: la carga neta fluye en el sentido de la flecha.
- $i < 0$: la carga neta fluye en sentido contrario.

### Carga *neta*

La corriente mide el flujo **neto** de carga. Cargas positivas moviéndose hacia la derecha y cargas negativas moviéndose hacia la izquierda contribuyen **en el mismo sentido**: ambas aumentan la carga del lado derecho. En cambio, cantidades iguales de cargas positivas y negativas que avanzan juntas en el mismo sentido dan corriente **cero**.

![Corriente neta producida por cargas positivas y negativas](Capitulo-01/images/fig05_corriente_neta.svg)

> **Ejemplo 3 (corriente neta).** En un conductor, cada segundo pasan 1 C de cargas positivas hacia la derecha y 0,5 C de cargas negativas (electrones) hacia la izquierda. ¿Cuánto vale la corriente con la flecha hacia la derecha?
>
> Mover −0,5 C hacia la izquierda equivale a mover +0,5 C hacia la derecha. Entonces $i = 1 + 0{,}5 = 1{,}5\,\text{A}$.
>
> Si la flecha apuntara hacia la izquierda, la misma situación se describiría con $i = -1{,}5\,\text{A}$. La corriente no dice **qué** cargas se mueven, solo cuál es el flujo neto.

### Elementos en serie y en paralelo

![Elementos en serie y en paralelo](Capitulo-01/images/fig06_serie_paralelo.svg)

| Conexión | Qué comparten | Consecuencia |
|---|---|---|
| **Serie**: en la misma rama, un solo camino | La misma **corriente** | $i_A = i_B$ (con flechas en el mismo sentido) |
| **Paralelo**: entre el mismo par de nodos | El mismo **voltaje** | $v_C = v_D$ (con polaridades coincidentes) |

## Potencia absorbida

Si $v$ es la **caída** de voltaje en el sentido de la corriente $i$ (es decir, la corriente **entra por el terminal +**), la potencia que absorbe el elemento es

$$p = v\,i$$

Si las referencias se dibujaron al revés (la corriente entra por el **−**), entonces $p = -v\,i$.

![Regla de signos para la potencia absorbida](Capitulo-01/images/fig07_potencia_convencion.svg)

| Resultado | Significado | Ejemplo típico |
|---|---|---|
| $p > 0$ | El elemento **absorbe** energía: la disipa o la almacena | Resistor |
| $p < 0$ | El elemento **entrega** energía al circuito | Fuente, batería |

Los elementos capaces de entregar energía se llaman **fuentes**. Los capacitores e inductores pueden **almacenar** energía y devolverla más tarde, y los resistores **siempre** la disipan.

### Balance de potencia

En todo instante, la energía que entregan unos elementos es exactamente la que absorben los demás:

$$\sum_{\text{todos los elementos}} p_{\text{absorbida}} = 0$$

![Fuente de 12 V con un resistor de 4 ohmios](Capitulo-01/images/fig08_fuente_resistor.svg)

> **Ejemplo 4 (balance de potencia).** Una fuente de 12 V alimenta un resistor de 4 Ω. Por la ley de Ohm ([página 3](C01-3-Elementos-ideales-de-circuito)), la corriente es $i = 12/4 = 3\,\text{A}$ en sentido horario.
>
> | Elemento | ¿Por dónde entra $i$? | Potencia absorbida |
> |---|---|---|
> | Resistor | por el + (arriba) | $p_R = 12 \times 3 = +36\,\text{W}$: absorbe |
> | Fuente | por el − (abajo) | $p_V = -12 \times 3 = -36\,\text{W}$: entrega |
> | **Suma** | | $\mathbf{0}$ ✔ |

---

← [Índice del Cap. 1](C01-Indice) | [Siguiente: Leyes de Kirchhoff →](C01-2-Leyes-de-Kirchhoff)
