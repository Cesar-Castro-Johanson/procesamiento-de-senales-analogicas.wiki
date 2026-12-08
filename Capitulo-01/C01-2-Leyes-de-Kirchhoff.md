# Cap. 1 · 2. Leyes de Kirchhoff (KVL y KCL)

← [Anterior: Voltaje, corriente y potencia](C01-1-Voltaje-corriente-y-potencia) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Elementos ideales →](C01-3-Elementos-ideales-de-circuito)

Las leyes de Kirchhoff son los **axiomas** del análisis de circuitos. Expresan, con voltajes y corrientes de elementos, dos principios de la física:

| Ley | Principio físico | Se aplica a | Enunciado |
|---|---|---|---|
| **KVL** (ley de voltajes) | Conservación de la **energía** | Cualquier lazo cerrado | $\sum v_{\text{subida}} = \sum v_{\text{caída}}$ |
| **KCL** (ley de corrientes) | Conservación de la **carga** | Cualquier nodo | $\sum i_{\text{entran}} = \sum i_{\text{salen}}$ |

Con estas dos leyes y la relación $v$–$i$ de cada elemento ([página 3](C01-3-Elementos-ideales-de-circuito)) se puede analizar cualquier circuito.

## Ley de voltajes de Kirchhoff (KVL)

> **En cualquier lazo cerrado, la suma de las subidas de voltaje es igual a la suma de las caídas de voltaje.**

**¿Por qué?** Una carga que recorre un lazo completo vuelve al mismo punto, con el mismo potencial: toda la energía que ganó en las subidas la tuvo que perder en las caídas.

### Método para plantear una KVL

1. Elige un **lazo cerrado** y un **sentido de recorrido** (horario o antihorario).
2. Recorre el lazo elemento por elemento:
   - si **entras por − y sales por +**, es una **subida** → va al lado izquierdo;
   - si **entras por + y sales por −**, es una **caída** → va al lado derecho.
3. Cada voltaje aparece **una sola vez**, en un solo lado de la ecuación.
4. Sustituye los valores conocidos o las relaciones $v$–$i$ y resuelve.

El sentido de recorrido **no** cambia el resultado: al invertirlo, subidas y caídas intercambian sus papeles y se obtiene la misma ecuación reordenada.

![Circuito de cuatro elementos con sus voltajes y dos lazos](Capitulo-01/images/fig09_cuatro_elementos_voltajes.svg)

> **Ejemplo 1 (KVL en dos lazos).** En la figura, $v_b = 6\,\text{V}$ y $v_c = -2\,\text{V}$. Calcula $v_a$ y $v_d$.
>
> **Lazo 1, sentido horario.** Subimos por $a$ (entramos por −, salimos por +): subida $v_a$. Cruzamos $b$ de + a −: caída $v_b$. Bajamos por $c$ de + a −: caída $v_c$.
>
> $$v_a = v_b + v_c = 6 + (-2) = 4\,\text{V}$$
>
> **Lazo 2, sentido horario.** Subimos por $c$ (de − a +): subida $v_c$. Bajamos por $d$ (de + a −): caída $v_d$.
>
> $$v_c = v_d \;\;\Rightarrow\;\; v_d = -2\,\text{V}$$
>
> **Lazo exterior.** Combinando ambos resultados: $v_a = v_b + v_d = 6 - 2 = 4\,\text{V}$ ✔. Era de esperar: $c$ y $d$ están **en paralelo**, así que tienen el mismo voltaje.

## Ley de corrientes de Kirchhoff (KCL)

> **En cualquier nodo, la suma de las corrientes que entran es igual a la suma de las corrientes que salen.**

**¿Por qué?** Un nodo no puede acumular carga: toda la carga que llega por segundo tiene que irse por algún otro lado.

Para aplicarla solo hay que mirar el **sentido de las flechas** de las corrientes que tocan el nodo. Si una corriente resulta negativa, simplemente circula al revés de su flecha.

![Circuito de cuatro elementos con sus corrientes y nodos](Capitulo-01/images/fig10_cuatro_elementos_corrientes.svg)

> **Ejemplo 2 (KCL en dos nodos).** En el mismo circuito, $i_b = 3\,\text{A}$ e $i_c = 1\,\text{A}$. Calcula $i_a$ e $i_d$.
>
> - **Nodo 1:** entra $i_a$ y sale $i_b$ → $\;i_a = i_b = 3\,\text{A}$. (Dos elementos que solo comparten un nodo están **en serie**.)
> - **Nodo 2:** entra $i_b$; salen $i_c$ e $i_d$ → $\;i_b = i_c + i_d \Rightarrow i_d = 3 - 1 = 2\,\text{A}$.
> - **Nodo 3 (abajo), para comprobar:** entran $i_c + i_d = 3\,\text{A}$ y sale $i_a = 3\,\text{A}$ ✔.

## Juntando KVL, KCL y potencia

![Circuito de cuatro elementos resuelto](Capitulo-01/images/fig11_cuatro_elementos_resuelto.svg)

> **Ejemplo 3 (balance de potencia).** Con todos los valores hallados, calcula la potencia que absorbe cada elemento.
>
> | Elemento | ¿Por dónde entra la corriente? | Potencia absorbida |
> |---|---|---|
> | $a$ | por el − ($i_a$ sube por $a$) | $p_a = -v_a i_a = -4 \times 3 = -12\,\text{W}$ |
> | $b$ | por el + | $p_b = v_b i_b = 6 \times 3 = +18\,\text{W}$ |
> | $c$ | por el + | $p_c = v_c i_c = (-2)(1) = -2\,\text{W}$ |
> | $d$ | por el + | $p_d = v_d i_d = (-2)(2) = -4\,\text{W}$ |
> | **Suma** | | $-12 + 18 - 2 - 4 = \mathbf{0}$ ✔ |
>
> **Interpretación:** $a$, $c$ y $d$ entregan en total 18 W, que absorbe el elemento $b$.

## Dos casos clásicos

![Fuente de 10 V con dos resistores en serie](Capitulo-01/images/fig12_kvl_lazo.svg)

> **Ejemplo 4 (un solo lazo).** Una fuente de 10 V alimenta en serie resistores de 2 Ω y 3 Ω. Calcula la corriente, los voltajes y las potencias.
>
> Todos los elementos están en serie y llevan la misma corriente $i$. **KVL en sentido horario** (la fuente es una subida y los resistores son caídas, con $v = R\,i$):
>
> $$10 = 2\,i + 3\,i = 5\,i \;\;\Rightarrow\;\; i = 2\,\text{A}, \qquad v_1 = 4\,\text{V}, \qquad v_2 = 6\,\text{V}$$
>
> Potencias: resistor de 2 Ω, $+8\,\text{W}$; resistor de 3 Ω, $+12\,\text{W}$; fuente, $-10 \times 2 = -20\,\text{W}$. Suma $= 0$ ✔.

![Nodo con cuatro corrientes](Capitulo-01/images/fig13_kcl_nodo.svg)

> **Ejemplo 5 (un nodo).** Entran $i_1 = 5\,\text{A}$ e $i_2 = 2\,\text{A}$; salen $i_3$ e $i_4 = 1\,\text{A}$.
>
> $$5 + 2 = i_3 + 1 \;\;\Rightarrow\;\; i_3 = 6\,\text{A}$$

![Fuente de 12 V con dos resistores en paralelo](Capitulo-01/images/fig14_paralelo_fuente.svg)

> **Ejemplo 6 (paralelo).** Una fuente de 12 V alimenta resistores de 6 Ω y 3 Ω en paralelo.
>
> - **KVL** en cada lazo: los dos resistores tienen 12 V.
> - **Ohm:** $i_1 = 12/6 = 2\,\text{A}$ e $i_2 = 12/3 = 4\,\text{A}$.
> - **KCL** en el nodo superior: $i_s = i_1 + i_2 = 6\,\text{A}$.
> - **Potencias:** $24\,\text{W} + 48\,\text{W} - 72\,\text{W} = 0$ ✔.

## Errores frecuentes

- **Mezclar subidas y caídas.** Decide primero el sentido de recorrido y clasifica cada elemento antes de escribir.
- **Creer que un resultado negativo es un error.** Solo significa que el sentido real es contrario a la referencia dibujada.
- **Equivocar el signo de una potencia.** Pregúntate siempre por qué terminal entra la corriente.
- **No verificar.** Comprobar con un lazo o nodo extra, y con el balance de potencias, detecta casi todos los errores de signo.

---

← [Anterior: Voltaje, corriente y potencia](C01-1-Voltaje-corriente-y-potencia) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Elementos ideales →](C01-3-Elementos-ideales-de-circuito)
