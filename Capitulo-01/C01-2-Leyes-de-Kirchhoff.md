# Cap. 1 · 2. Leyes de Kirchhoff (KVL y KCL)

← [Anterior: Voltaje, corriente y potencia](C01-1-Voltaje-corriente-y-potencia) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Elementos ideales →](C01-3-Elementos-ideales-de-circuito)

Las leyes de Kirchhoff son los **axiomas** del análisis de circuitos. Expresan, en términos de voltajes y corrientes de elementos, dos principios fundamentales:

| Ley | Principio físico | Se aplica a |
|---|---|---|
| **KVL** (ley de voltajes) | Conservación de la **energía** | Lazos (caminos cerrados) |
| **KCL** (ley de corrientes) | Conservación de la **carga** | Nodos |

Junto con las relaciones $v$–$i$ de cada elemento ([página 3](C01-3-Elementos-ideales-de-circuito)) bastan para determinar cómo funciona cualquier circuito.

## Ley de voltajes de Kirchhoff (KVL)

> **En cualquier lazo cerrado de un circuito: la suma de las subidas de voltaje es igual a la suma de las caídas de voltaje.**
>
> $$\sum v_{\text{subida}} = \sum v_{\text{caída}}$$

### Método para plantear KVL

1. Elige un **lazo cerrado** y un **sentido de recorrido** (horario o antihorario).
2. Recorre el lazo elemento por elemento:
   - si **entras por − y sales por +** → es una **subida**;
   - si **entras por + y sales por −** → es una **caída**.
3. Escribe cada voltaje **en un solo lado** de la ecuación según sea subida o caída.
4. Sustituye las relaciones $v$–$i$ (por ejemplo $v = R\,i$) y resuelve.

El resultado **no depende del sentido de recorrido**: al invertirlo obtienes la misma ecuación reescrita.

![Circuito de un lazo con una fuente y dos resistores](Capitulo-01/images/fig07_kvl_lazo.svg)

> **Ejemplo 1 (circuito de un solo lazo).** Una fuente de 10 V alimenta en serie un resistor de 2 Ω y otro de 3 Ω. Calcula la corriente y los voltajes.
>
> Al ser un solo lazo, todos los elementos están en serie y comparten la misma corriente $i$ (sentido horario). Las polaridades de los resistores son $+$ donde entra la corriente.
>
> **KVL en sentido horario:** la fuente es una subida (entramos por − y salimos por +); los resistores son caídas:
>
> $$10 = v_1 + v_2 = 2\,i + 3\,i = 5\,i \;\;\Rightarrow\;\; i = 2\,\text{A}$$
>
> Entonces $v_1 = 2 \times 2 = 4\,\text{V}$ y $v_2 = 3 \times 2 = 6\,\text{V}$.
>
> **Verificación con potencias:**
>
> | Elemento | Potencia absorbida |
> |---|---|
> | Resistor 2 Ω | $v_1 i = 4 \times 2 = +8\,\text{W}$ |
> | Resistor 3 Ω | $v_2 i = 6 \times 2 = +12\,\text{W}$ |
> | Fuente 10 V | $-10 \times 2 = -20\,\text{W}$ |
> | **Suma** | $\mathbf{0}$ ✔ |

## Ley de corrientes de Kirchhoff (KCL)

> **En cualquier nodo de un circuito: la suma de las corrientes que entran es igual a la suma de las corrientes que salen.**
>
> $$\sum i_{\text{entran}} = \sum i_{\text{salen}}$$

Solo hay que fijarse en el **sentido de las flechas** de las corrientes de elemento en ese nodo. (Si una corriente resulta negativa, simplemente fluye al revés de lo dibujado.)

![Nodo con cuatro corrientes](Capitulo-01/images/fig08_kcl_nodo.svg)

> **Ejemplo 2 (un nodo).** En la figura entran $i_1 = 5\,\text{A}$ e $i_2 = 2\,\text{A}$, y salen $i_3$ e $i_4 = 1\,\text{A}$. Calcula $i_3$.
>
> $$i_1 + i_2 = i_3 + i_4 \;\;\Rightarrow\;\; i_3 = 5 + 2 - 1 = 6\,\text{A}$$

Cuando solo **dos elementos** comparten un nodo, KCL dice que tienen la misma corriente: es la propiedad de los elementos **en serie**.

![Fuente de 12 V alimentando dos resistores en paralelo](Capitulo-01/images/fig09_paralelo_fuente.svg)

> **Ejemplo 3 (resistores en paralelo).** Una fuente de 12 V alimenta un resistor de 6 Ω y otro de 3 Ω conectados en paralelo. Calcula las corrientes.
>
> Los dos resistores están en paralelo con la fuente, por lo tanto **ambos tienen 12 V** (KVL en cada lazo). Con la ley de Ohm ($i = v/R$):
>
> $$i_1 = \frac{12}{6} = 2\,\text{A}, \qquad i_2 = \frac{12}{3} = 4\,\text{A}$$
>
> **KCL en el nodo superior:** la corriente de la fuente se reparte entre los dos resistores:
>
> $$i_s = i_1 + i_2 = 2 + 4 = 6\,\text{A}$$
>
> **Verificación con potencias:** $p_{6\Omega} = 12 \times 2 = 24\,\text{W}$, $p_{3\Omega} = 12 \times 4 = 48\,\text{W}$, $p_{\text{fuente}} = -12 \times 6 = -72\,\text{W}$. Suma: $24 + 48 - 72 = 0$ ✔.

## Errores frecuentes

- **Olvidar el signo** de una variable cuando la flecha o la polaridad se dibujaron al revés. Un resultado negativo no es un error: significa que el sentido real es contrario al de referencia.
- **Mezclar subidas y caídas**: cada voltaje va en un solo lado de la ecuación de KVL.
- **Calcular una potencia con el signo equivocado**: revisa si la corriente entra por el terminal + o por el −.
- **No comprobar el balance de potencias**: es la forma más rápida de detectar un error de signo.

---

← [Anterior: Voltaje, corriente y potencia](C01-1-Voltaje-corriente-y-potencia) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Elementos ideales →](C01-3-Elementos-ideales-de-circuito)
