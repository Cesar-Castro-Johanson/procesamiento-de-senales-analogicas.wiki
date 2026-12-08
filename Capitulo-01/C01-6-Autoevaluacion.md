# Cap. 1 · 6. Autoevaluación

← [Anterior: Formulario y glosario](C01-5-Formulario-y-glosario) | [Índice del Cap. 1](C01-Indice)

Intenta resolver cada pregunta **antes** de abrir la respuesta. Haz clic en el triángulo para ver la solución.

## Voltaje, corriente y potencia

**1.** Un elemento tiene $v = -6\,\text{V}$ con el terminal + a la izquierda. ¿Qué terminal está a mayor potencial?

<details>
<summary>Ver respuesta</summary>

El **derecho**. Como $v<0$, el terminal + (izquierdo) está 6 V por debajo del terminal −.
</details>

**2.** La flecha de la corriente de un elemento apunta de izquierda a derecha y $i = -3\,\text{A}$. ¿Hacia dónde fluye realmente la carga neta?

<details>
<summary>Ver respuesta</summary>

De **derecha a izquierda**, a razón de 3 C/s.
</details>

**3.** Un elemento tiene una caída de $5\,\text{V}$ en el sentido de su corriente $i$. ¿Qué potencia absorbe si $i = 2\,\text{A}$? ¿Y si $i = -2\,\text{A}$? ¿En cada caso absorbe o entrega energía?

<details>
<summary>Ver respuesta</summary>

Con $i = +2\,\text{A}$: $p = 5 \times 2 = +10\,\text{W}$ (absorbe). Con $i = -2\,\text{A}$: $p = 5 \times (-2) = -10\,\text{W}$ (**entrega** energía).
</details>

**4.** Los voltajes de nodo son $v_1 = 8\,\text{V}$ y $v_2 = 3\,\text{V}$. Un elemento tiene el + en el nodo 2 y el − en el nodo 1. ¿Cuánto vale su voltaje?

<details>
<summary>Ver respuesta</summary>

$v = v_2 - v_1 = 3 - 8 = -5\,\text{V}$.
</details>

## Leyes de Kirchhoff

**5.** A un nodo entran 3 A y 7 A, y sale una corriente de 4 A por una rama. ¿Cuánto sale por la otra rama?

<details>
<summary>Ver respuesta</summary>

KCL: $3 + 7 = 4 + i \Rightarrow i = 6\,\text{A}$.
</details>

**6.** Una fuente de 9 V alimenta en serie resistores de 1 Ω y 2 Ω. Calcula la corriente y el voltaje del resistor de 2 Ω.

<details>
<summary>Ver respuesta</summary>

KVL: $9 = 1\cdot i + 2\cdot i \Rightarrow i = 3\,\text{A}$, y $v_{2\Omega} = 2 \times 3 = 6\,\text{V}$.
</details>

**7.** En el circuito de la pregunta 6, ¿cuánta potencia entrega la fuente y cuánta absorben los resistores?

<details>
<summary>Ver respuesta</summary>

Fuente: $-9 \times 3 = -27\,\text{W}$ (entrega 27 W). Resistores: $1\cdot 3^2 = 9\,\text{W}$ y $2 \cdot 3^2 = 18\,\text{W}$. Suma: $9 + 18 - 27 = 0$ ✔.
</details>

## Elementos ideales

**8.** Un resistor de $100\,\Omega$ soporta una caída de 5 V. ¿Cuánto valen la corriente y la potencia?

<details>
<summary>Ver respuesta</summary>

$i = 5/100 = 50\,\text{mA}$ y $p = v\,i = 5 \times 0{,}05 = 0{,}25\,\text{W}$.
</details>

**9.** ¿Por qué un resistor no puede entregar potencia, pero una fuente sí?

<details>
<summary>Ver respuesta</summary>

Porque $p = i^2 R = v^2/R \ge 0$ cuando $R \ge 0$: el resistor siempre absorbe (convierte energía en calor). Una fuente puede tener corriente saliendo por su terminal +, lo que da $p<0$.
</details>

**10.** ¿Cómo se comportan un capacitor y un inductor ideales en un circuito de DC?

<details>
<summary>Ver respuesta</summary>

El **capacitor como un circuito abierto** ($i = 0$) y el **inductor como un corto** ($v = 0$), porque las derivadas $dv/dt$ y $di/dt$ valen cero.
</details>

**11.** El voltaje de un capacitor de $10\,\mu\text{F}$ sube linealmente de 0 a 10 V en 5 ms. ¿Cuál es la corriente?

<details>
<summary>Ver respuesta</summary>

$i = C\,\dfrac{\Delta v}{\Delta t} = 10\times10^{-6}\times\dfrac{10}{5\times10^{-3}} = 20\,\text{mA}$.
</details>

**12.** ¿Qué conexión viola KVL: dos fuentes de 5 V y 8 V en paralelo, o dos resistores en serie?

<details>
<summary>Ver respuesta</summary>

Las dos fuentes de **5 V y 8 V en paralelo**: el mismo par de nodos tendría dos voltajes distintos a la vez.
</details>

## Números complejos

**13.** Expresa $z = 1 - j1$ en forma exponencial.

<details>
<summary>Ver respuesta</summary>

$|z| = \sqrt2$, $\theta = -45^\circ = -\pi/4$ → $z = \sqrt2\,e^{-j\pi/4}$.
</details>

**14.** Calcula $\left(2e^{j\pi/6}\right)\left(3e^{j\pi/3}\right)$ y $e^{j\pi}+1$.

<details>
<summary>Ver respuesta</summary>

El producto es $6\,e^{j\pi/2} = 6j$, y $e^{j\pi}+1 = 0$.
</details>

**15.** Si $A = 3 + j4$, ¿cuánto vale $A\,A^*$?

<details>
<summary>Ver respuesta</summary>

$A\,A^* = |A|^2 = 3^2 + 4^2 = 25$.
</details>

**16.** ¿Qué trayectoria describe $e^{j\omega t}$ en el plano complejo al variar $t$? ¿Y $e^{(-\sigma + j\omega)t}$ con $\sigma>0$?

<details>
<summary>Ver respuesta</summary>

El primero **gira** sobre el círculo unitario con velocidad angular $\omega$. El segundo describe una **espiral que se contrae hacia el origen**.
</details>

---

← [Anterior: Formulario y glosario](C01-5-Formulario-y-glosario) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Capítulo 2 →](C02-1-Combinaciones-de-resistores-y-fuentes)
