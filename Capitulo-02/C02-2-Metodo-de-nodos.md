# Cap. 2 · 2. Método de voltajes de nodo

← [Anterior: Combinaciones y transformaciones](C02-1-Combinaciones-de-resistores-y-fuentes) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Método de mallas →](C02-3-Metodo-de-mallas)

El **método de nodos** aplica la **KCL** de forma sistemática usando como incógnitas los **voltajes de nodo**. Sirve para cualquier circuito resistivo, por complicado que sea; por eso es la base de simuladores como **SPICE**.

## Procedimiento

1. En un circuito con $N + 1$ nodos, elige un **nodo de referencia** (tierra, 0 V) y declara $N$ voltajes de nodo $v_1, v_2, \ldots, v_N$.
   - Si una fuente de voltaje conecta un nodo con la referencia, ese voltaje de nodo **ya es conocido**.
2. En cada nodo con voltaje desconocido, escribe la **KCL** expresando cada corriente con los voltajes de nodo. La corriente que **sale** de un nodo $n$ hacia un nodo $m$ por un resistor $R$ es:

$$i = \frac{v_n - v_m}{R}$$

3. Resuelve el sistema de ecuaciones.

Con los voltajes de nodo conocidos, cualquier voltaje o corriente de elemento se calcula fácilmente.

> **Truco práctico.** Escribe cada ecuación como "suma de corrientes que **salen** del nodo = suma de corrientes de fuente que **entran**". Así no te confundes con los signos.

![Ejemplo del método de nodos](Capitulo-02/images/fig05_nodos.svg)

> **Ejemplo 1 (dos nodos desconocidos).** Calcula $v_1$ y $v_2$.
>
> El nodo 3 está conectado a la referencia por la fuente de 12 V, así que $v_3 = 12\,\text{V}$ es conocido. Las incógnitas son $v_1$ y $v_2$.
>
> **Nodo 1** (entran 3 A; salen corrientes por 6 Ω y por 2 Ω):
>
> $$3 = \frac{v_1}{6} + \frac{v_1 - v_2}{2}$$
>
> **Nodo 2** (salen corrientes por 2 Ω, 6 Ω y 3 Ω):
>
> $$0 = \frac{v_2 - v_1}{2} + \frac{v_2}{6} + \frac{v_2 - 12}{3}$$
>
> Multiplicando por 6 para quitar fracciones:
>
> $$4v_1 - 3v_2 = 18, \qquad -3v_1 + 6v_2 = 24$$
>
> Solución: $\;v_1 = 12\,\text{V}, \quad v_2 = 10\,\text{V}$.
>
> **Corrientes:** por el resistor de 2 Ω pasan $(12 - 10)/2 = 1\,\text{A}$ del nodo 1 al 2; por el resistor de 3 Ω pasan $(12 - 10)/3 \approx 0{,}67\,\text{A}$ de la fuente hacia el nodo 2.

## Fuentes dependientes en el método de nodos

Una fuente dependiente se trata igual que una independiente, pero su valor se **escribe en función de los voltajes de nodo**. Por ejemplo, si una fuente de corriente vale $2v_x$ y $v_x$ es el voltaje entre el nodo 3 y la referencia, en la ecuación se escribe $2v_3$.

## Supernodo

Cuando una **fuente de voltaje conecta dos nodos que no son la referencia**, no se puede escribir directamente la corriente que pasa por ella (depende del resto del circuito). En ese caso:

1. Se usa la fuente para relacionar los dos voltajes: por ejemplo $v_2 = v_1 + 6$.
2. Se encierra la fuente y sus dos nodos en un **supernodo** y se escribe **una sola KCL** para toda esa región: la suma de corrientes que salen de la región es cero (o igual a las que entran).

![Supernodo](Capitulo-02/images/fig06_supernodo.svg)

> **Ejemplo 2 (supernodo).** Calcula $v_1$ y $v_2$.
>
> La fuente de 6 V tiene el + del lado del nodo 2, así que $v_2 = v_1 + 6$.
>
> **KCL en el supernodo** (entran 3 A; salen corrientes por 3 Ω y por 6 Ω):
>
> $$3 = \frac{v_1}{3} + \frac{v_2}{6} = \frac{v_1}{3} + \frac{v_1 + 6}{6}$$
>
> $$3 = \frac{v_1}{2} + 1 \;\;\Rightarrow\;\; v_1 = 4\,\text{V}, \qquad v_2 = 10\,\text{V}$$
>
> Comprobación: $4/3 + 10/6 = 1{,}33 + 1{,}67 = 3\,\text{A}$ ✔.

## Errores frecuentes

- Olvidar un resistor en una ecuación de nodo: cuenta **todos** los elementos conectados al nodo.
- Escribir $(v_m - v_n)/R$ cuando la corriente sale del nodo $n$: el voltaje del nodo **propio** va primero.
- Escribir una KCL en un nodo cuyo voltaje ya se conoce (no hace falta).
- Intentar escribir la corriente de una fuente de voltaje con la ley de Ohm: usa un supernodo.

---

← [Anterior: Combinaciones y transformaciones](C02-1-Combinaciones-de-resistores-y-fuentes) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Método de mallas →](C02-3-Metodo-de-mallas)
