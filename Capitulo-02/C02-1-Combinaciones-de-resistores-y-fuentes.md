# Cap. 2 · 1. Combinaciones de resistores y transformación de fuentes

← [Índice del Cap. 2](C02-Indice) | [Siguiente: Método de nodos →](C02-2-Metodo-de-nodos)

Este capítulo trata el **análisis de circuitos resistivos lineales**: circuitos formados por resistores y fuentes (independientes y dependientes). Las técnicas que aquí se repasan se aplicarán después a circuitos con amplificadores operacionales, capacitores e inductores, y a circuitos con fuentes sinusoidales.

La primera estrategia es **simplificar** el circuito reemplazando partes de él por equivalentes más sencillos.

## Resistores en serie

Resistores que llevan **la misma corriente** (están en la misma rama) se pueden reemplazar por uno solo:

$$R_s = R_1 + R_2 + \cdots + R_N$$

## Resistores en paralelo

Resistores que soportan **el mismo voltaje** (conectados entre el mismo par de nodos) se pueden reemplazar por:

$$R_p = \left(\frac{1}{R_1} + \frac{1}{R_2} + \cdots + \frac{1}{R_N}\right)^{-1}$$

Para **dos** resistores en paralelo es muy cómodo usar "producto sobre suma":

$$R_p = \frac{R_1 R_2}{R_1 + R_2}$$

> **Atajos útiles.** Dos resistores iguales en paralelo dan la mitad: $R \parallel R = R/2$. La resistencia en paralelo siempre es **menor** que la menor de las resistencias.

![Reducción serie-paralelo](Capitulo-02/images/fig01_serie_paralelo_reduccion.svg)

> **Ejemplo 1 (reducción serie-paralelo).** Calcula la corriente $i$ de la fuente y las corrientes en cada rama.
>
> 1. Los resistores de 1 Ω y 2 Ω están en serie: $1 + 2 = 3\,\Omega$.
> 2. Esa rama de 3 Ω está en paralelo con el de 6 Ω: $\dfrac{6 \times 3}{6 + 3} = 2\,\Omega$.
> 3. Queda un lazo simple con $2 + 2 = 4\,\Omega$: $\;i = \dfrac{12}{4} = 3\,\text{A}$.
> 4. El voltaje del paralelo es $v = 3 \times 2 = 6\,\text{V}$, así que por el resistor de 6 Ω pasa $6/6 = 1\,\text{A}$ y por la rama de 3 Ω pasa $6/3 = 2\,\text{A}$ (y $1 + 2 = 3$ ✔).

## Divisor de voltaje y divisor de corriente

![Divisor de voltaje y divisor de corriente](Capitulo-02/images/fig02_divisores.svg)

**Divisor de voltaje** (resistores en serie con un voltaje total $v_s$):

$$v_1 = v_s\,\frac{R_1}{R_1 + R_2}, \qquad v_2 = v_s\,\frac{R_2}{R_1 + R_2}$$

El resistor **más grande** se lleva **más voltaje**.

**Divisor de corriente** (dos resistores en paralelo con una corriente total $i_s$):

$$i_1 = i_s\,\frac{R_2}{R_1 + R_2}, \qquad i_2 = i_s\,\frac{R_1}{R_1 + R_2}$$

Observa que en el numerador va la resistencia **de la otra rama**: por el resistor **más pequeño** pasa **más corriente**.

> **Ejemplo 2.**
>
> - Divisor de voltaje: 12 V aplicados a $R_1 = 4\,\Omega$ y $R_2 = 2\,\Omega$ en serie. $\;v_2 = 12 \cdot \dfrac{2}{4 + 2} = 4\,\text{V}$ y $v_1 = 8\,\text{V}$.
> - Divisor de corriente: 6 A entran a $R_1 = 3\,\Omega$ y $R_2 = 6\,\Omega$ en paralelo. $\;i_1 = 6 \cdot \dfrac{6}{3 + 6} = 4\,\text{A}$ e $i_2 = 6 \cdot \dfrac{3}{9} = 2\,\text{A}$.

## Transformación de fuentes

Una **fuente de voltaje $v_s$ en serie con un resistor $R_s$** es equivalente a una **fuente de corriente $i_s$ en paralelo con el mismo resistor $R_s$**, siempre que:

$$v_s = R_s\, i_s \qquad \Longleftrightarrow \qquad i_s = \frac{v_s}{R_s}$$

![Equivalencia de transformación de fuentes](Capitulo-02/images/fig03_transformacion_fuentes.svg)

"Equivalente" significa que, conectadas a **cualquier** circuito externo entre los terminales $a$ y $b$, ambas producen el mismo voltaje y la misma corriente en ese circuito. Se demuestra porque ambas cumplen la misma relación en sus terminales:

$$v = v_s - R_s\, i \quad (\text{serie}) \qquad\qquad v = R_s\, i_s - R_s\, i \quad (\text{paralelo})$$

**Precauciones**

- La flecha de la fuente de corriente debe apuntar hacia el terminal donde estaba el **+** de la fuente de voltaje.
- La equivalencia vale **hacia afuera** (en $a$-$b$), no dentro del bloque: la potencia en $R_s$ no es la misma en las dos versiones.

![Ejemplo de transformación de fuentes](Capitulo-02/images/fig04_ejemplo_transformacion.svg)

> **Ejemplo 3 (transformación de fuentes).** Calcula el voltaje $v$ en el circuito (a).
>
> 1. La fuente de 12 V en serie con 3 Ω se transforma en una fuente de $12/3 = 4\,\text{A}$ en paralelo con 3 Ω (circuito b).
> 2. Ahora todo está en paralelo: las dos fuentes de corriente suman $4 + 2 = 6\,\text{A}$ y los resistores dan $3 \parallel 6 = 2\,\Omega$.
> 3. Por la ley de Ohm, $v = 6 \times 2 = 12\,\text{V}$.
>
> **Comprobación** en el circuito original (KCL en el nodo superior): corriente que llega por el resistor de 3 Ω, $(12 - 12)/3 = 0$; más 2 A de la fuente; igual a la que baja por 6 Ω, $12/6 = 2\,\text{A}$ ✔.

Estas técnicas son prácticas en circuitos pequeños. Para circuitos grandes se necesitan métodos **sistemáticos**: el [método de nodos](C02-2-Metodo-de-nodos) y el [método de mallas](C02-3-Metodo-de-mallas).

---

← [Índice del Cap. 2](C02-Indice) | [Siguiente: Método de nodos →](C02-2-Metodo-de-nodos)
