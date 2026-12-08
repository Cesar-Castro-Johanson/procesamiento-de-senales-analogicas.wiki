# Cap. 2 · 3. Método de corrientes de lazo (mallas)

← [Anterior: Método de nodos](C02-2-Metodo-de-nodos) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Superposición, Thevenin y Norton →](C02-4-Superposicion-Thevenin-y-Norton)

El **método de corrientes de lazo** (o de mallas) aplica la **KVL** de forma sistemática. Las incógnitas son **corrientes de lazo** que circulan por cada lazo elemental. En circuitos **planares** (que se pueden dibujar sin cruces) con muchas fuentes de voltaje, suele ser más rápido que el método de nodos.

## Idea clave

- Un **lazo elemental** (malla) es un lazo que no contiene otros lazos dentro.
- A cada malla se le asigna una corriente de lazo $i_1, i_2, \ldots$ (normalmente todas en sentido **horario**).
- Un elemento que pertenece a **una sola** malla lleva esa corriente de lazo.
- Un elemento **compartido** por dos mallas lleva la **diferencia** de las corrientes de lazo. Por ejemplo, la caída en un resistor compartido $R$, recorrido en el sentido de $i_1$, es $R\,(i_1 - i_2)$.

## Procedimiento

1. En un circuito planar con $N$ mallas, declara $N$ corrientes de lazo.
   - Si una **fuente de corriente** está en el borde exterior de una malla, esa corriente de lazo **ya es conocida**.
2. En cada malla con corriente desconocida, escribe la **KVL** expresando cada voltaje con las corrientes de lazo.
3. Resuelve el sistema.

![Ejemplo del método de mallas](Capitulo-02/images/fig07_mallas.svg)

> **Ejemplo 1 (dos mallas).** Calcula $i_1$, $i_2$ y la corriente del resistor de 3 Ω.
>
> **Malla 1** (horario): la fuente de 12 V es una subida; los resistores son caídas. El resistor de 3 Ω lleva $i_1 - i_2$ hacia abajo:
>
> $$12 = 2\,i_1 + 3\,(i_1 - i_2) \;\;\Rightarrow\;\; 5\,i_1 - 3\,i_2 = 12$$
>
> **Malla 2** (horario): sube por el resistor de 3 Ω, cruza el de 2 Ω y baja por la fuente de 4 V, entrando por su +, es decir, una **caída** de 4 V:
>
> $$0 = 3\,(i_2 - i_1) + 2\,i_2 + 4 \;\;\Rightarrow\;\; -3\,i_1 + 5\,i_2 = -4$$
>
> Solución: $\;i_1 = 3\,\text{A}, \quad i_2 = 1\,\text{A}$.
>
> Por el resistor de 3 Ω pasan $i_1 - i_2 = 2\,\text{A}$ hacia abajo (caída de 6 V).
>
> **Comprobación:** malla 1: $2(3) + 3(2) = 12$ ✔; malla 2: $3(1 - 3) + 2(1) + 4 = 0$ ✔.

## Fuentes dependientes en el método de mallas

Se escriben en función de las corrientes de lazo. Por ejemplo, si una fuente vale $3\,i_x$ e $i_x$ es la corriente de un resistor compartido, $i_x = i_1 - i_2$ (respetando la flecha de $i_x$).

## Fuentes de corriente y supermalla

- Si una fuente de corriente está en el **borde exterior** de una malla, fija directamente esa corriente de lazo (por ejemplo $i_3 = 2\,\text{A}$).
- Si una fuente de corriente está **compartida por dos mallas**, relaciona sus corrientes: por ejemplo $i_3 - i_2 = 2\,\text{A}$. Como no se conoce el voltaje de esa fuente, en lugar de dos KVL se escribe **una sola KVL alrededor del contorno de ambas mallas**, evitando pasar por la fuente. Ese contorno se llama **supermalla** (es la idea análoga al supernodo).

## ¿Nodos o mallas?

| Situación | Método recomendado |
|---|---|
| Muchas fuentes de corriente, pocos nodos | **Nodos** |
| Muchas fuentes de voltaje, pocas mallas | **Mallas** |
| Circuito no planar | **Nodos** (mallas no se aplica) |
| Cualquier caso general | **Nodos** (siempre funciona) |

Una regla rápida: cuenta las ecuaciones que necesita cada método (nodos desconocidos frente a mallas con corriente desconocida) y elige el que dé menos.

---

← [Anterior: Método de nodos](C02-2-Metodo-de-nodos) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Superposición, Thevenin y Norton →](C02-4-Superposicion-Thevenin-y-Norton)
