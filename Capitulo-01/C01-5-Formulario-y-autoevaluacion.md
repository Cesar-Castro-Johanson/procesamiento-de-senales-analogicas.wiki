# Cap. 1 · 5. Formulario y autoevaluación

← [Anterior: Números complejos](C01-4-Numeros-complejos) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Capítulo 2 →](C02-Indice)

## Formulario del Capítulo 1

### Variables básicas

| Magnitud | Fórmula | Unidad |
|---|---|---|
| Voltaje | $v = \dfrac{dw}{dq}$ | V = J/C |
| Corriente | $i = \dfrac{dq}{dt}$ | A = C/s |
| Potencia absorbida | $p = v\,i = \dfrac{dw}{dt}$ | W = J/s |
| Voltaje de un elemento a partir de los nodos | $v = v_{(+)} - v_{(-)}$ | V |

**Regla de signos:** si la corriente **entra por el +** del elemento, $p = v\,i$; si entra por el **−**, $p = -v\,i$. Con $p > 0$ el elemento absorbe y con $p < 0$ entrega.

### Leyes y balance

| Ley | Enunciado |
|---|---|
| KVL | $\sum v_{\text{subida}} = \sum v_{\text{caída}}$ en cualquier lazo |
| KCL | $\sum i_{\text{entran}} = \sum i_{\text{salen}}$ en cualquier nodo |
| Balance de potencia | $\sum p_{\text{absorbidas}} = 0$ sumando **todos** los elementos |
| Serie | misma corriente |
| Paralelo | mismo voltaje |

### Elementos ideales

| Elemento | Relación $v$–$i$ | Potencia o energía | En DC |
|---|---|---|---|
| Resistor | $v = R\,i$ | $p = i^2R = v^2/R \ge 0$ | — |
| Corto | $v = 0$ | $p = 0$ | — |
| Abierto | $i = 0$ | $p = 0$ | — |
| Fuente de voltaje | $v = v_s$ | puede ser $\gtrless 0$ | — |
| Fuente de corriente | $i = i_s$ | puede ser $\gtrless 0$ | — |
| Capacitor | $i = C\,\dfrac{dv}{dt}$ | $w = \tfrac12 C v^2$ | abierto |
| Inductor | $v = L\,\dfrac{di}{dt}$ | $w = \tfrac12 L i^2$ | corto |

**Fuentes dependientes:** $v_s = A v_x$ o $B i_y$; $\;i_s = C v_x$ o $D i_y$ ($A$, $D$ sin unidad; $B$ en Ω; $C$ en S).

### Números complejos

| Concepto | Fórmula |
|---|---|
| Unidad imaginaria | $j^2 = -1$, $\;1/j = -j$ |
| Módulo y ángulo | $r = \sqrt{a^2 + b^2}$, $\;\theta = \arctan(b/a)$ ajustado al cuadrante |
| De polar a rectangular | $a = r\cos\theta$, $\;b = r\sin\theta$ |
| Euler | $e^{j\theta} = \cos\theta + j\sin\theta$ |
| Producto | $r_1 r_2\,e^{j(\theta_1 + \theta_2)}$ |
| Cociente | $\dfrac{r_1}{r_2}\,e^{j(\theta_1 - \theta_2)}$ |
| Conjugado | $z^{\ast} = a - jb = r\,e^{-j\theta}$, $\;z\,z^{\ast} = r^2$ |
| Coseno y seno | $\cos\theta = \dfrac{e^{j\theta} + e^{-j\theta}}{2}$, $\;\sin\theta = \dfrac{e^{j\theta} - e^{-j\theta}}{2j}$ |
| Señal sinusoidal | $\cos\omega t = \mathrm{Re}\lbrace e^{j\omega t}\rbrace$ |

## Glosario (español – inglés)

| Español | English | Significado breve |
|---|---|---|
| Voltaje / tensión | voltage | Energía por unidad de carga entre dos terminales |
| Corriente | current | Carga neta por unidad de tiempo |
| Potencia absorbida | absorbed power | $p = v\,i$ con la corriente entrando por + |
| Polaridad | polarity | Signos + y − que fijan la referencia de $v$ |
| Caída de voltaje | voltage drop | Recorrer un elemento de + a − |
| Subida de voltaje | voltage rise | Recorrer un elemento de − a + |
| Nodo | node | Punto de conexión entre terminales |
| Nodo de referencia / tierra | reference node / ground | Nodo al que se asigna potencial cero |
| Voltaje de nodo / potencial | node voltage / electrical potential | Voltaje de un nodo respecto a la referencia |
| Lazo | loop | Camino cerrado a través de elementos |
| En serie | in series | Elementos con la misma corriente |
| En paralelo | in parallel | Elementos con el mismo voltaje |
| Ley de Ohm | Ohm's law | $v = R\,i$ |
| Corto circuito | short circuit | $R = 0$, $v = 0$ |
| Circuito abierto | open circuit | $R = \infty$, $i = 0$ |
| Fuente independiente | independent source | Valor fijo |
| Fuente dependiente / controlada | dependent / controlled source | Valor proporcional a otra variable |
| Capacitancia | capacitance | $C$, en farads |
| Inductancia | inductance | $L$, en henrios |
| Energía almacenada | stored energy | $\tfrac12 C v^2$ o $\tfrac12 L i^2$ |
| Corriente continua / alterna | DC / AC | Señales constantes / variables en el tiempo |
| Parte real / imaginaria | real / imaginary part | $a$ y $b$ de $a + jb$ |
| Módulo / ángulo | magnitude / angle | $r$ y $\theta$ de $r\angle\theta$ |
| Conjugado | complex conjugate | $z^{\ast} = a - jb$ |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta. Haz clic en el triángulo para ver la solución.

### Voltaje, corriente y potencia

**1.** Un elemento tiene $v = -6\,\text{V}$ con el terminal + a la izquierda. ¿Qué terminal está a mayor potencial?

<details>
<summary>Ver respuesta</summary>

El **derecho**. Como $v < 0$, el terminal + (izquierdo) está 6 V por debajo del terminal −.
</details>

**2.** La flecha de la corriente de un elemento apunta hacia la derecha y $i = -3\,\text{A}$. ¿Hacia dónde fluye realmente la carga neta?

<details>
<summary>Ver respuesta</summary>

Hacia la **izquierda**, a razón de 3 C/s.
</details>

**3.** Cada segundo cruzan un conductor 2 C de cargas positivas hacia la izquierda y 1 C de cargas negativas hacia la derecha. ¿Cuánto vale $i$ con la flecha hacia la derecha?

<details>
<summary>Ver respuesta</summary>

Las cargas positivas hacia la izquierda aportan $-2\,\text{A}$ y las negativas hacia la derecha aportan $-1\,\text{A}$: $\;i = -3\,\text{A}$. La carga neta fluye 3 C/s hacia la izquierda.
</details>

**4.** Los voltajes de nodo son $v_1 = 8\,\text{V}$ y $v_2 = 3\,\text{V}$. Un elemento tiene el + en el nodo 2 y el − en el nodo 1. ¿Cuánto vale su voltaje?

<details>
<summary>Ver respuesta</summary>

$v = v_2 - v_1 = 3 - 8 = -5\,\text{V}$.
</details>

**5.** Si se cambia el nodo de referencia, ¿cambian los voltajes de los elementos?

<details>
<summary>Ver respuesta</summary>

**No.** Todos los voltajes de nodo se desplazan en la misma cantidad, y los voltajes de los elementos son diferencias entre ellos.
</details>

**6.** Un elemento tiene una caída de 5 V en el sentido de su corriente. ¿Qué potencia absorbe si $i = 2\,\text{A}$? ¿Y si $i = -2\,\text{A}$?

<details>
<summary>Ver respuesta</summary>

Con $i = 2\,\text{A}$: $p = +10\,\text{W}$ (absorbe). Con $i = -2\,\text{A}$: $p = -10\,\text{W}$ (**entrega** 10 W).
</details>

### Leyes de Kirchhoff

**7.** A un nodo entran 3 A y 7 A, y por una rama sale una corriente de 4 A. ¿Cuánto sale por la otra rama?

<details>
<summary>Ver respuesta</summary>

KCL: $3 + 7 = 4 + i \Rightarrow i = 6\,\text{A}$.
</details>

**8.** Una fuente de 9 V alimenta en serie resistores de 1 Ω y 2 Ω. Calcula la corriente, el voltaje del resistor de 2 Ω y las potencias.

<details>
<summary>Ver respuesta</summary>

KVL: $9 = 1\cdot i + 2\cdot i \Rightarrow i = 3\,\text{A}$, $\;v_{2\Omega} = 6\,\text{V}$. Potencias: $9\,\text{W} + 18\,\text{W} - 27\,\text{W} = 0$ ✔.
</details>

**9.** Al plantear una KVL, ¿importa si el lazo se recorre en sentido horario o antihorario?

<details>
<summary>Ver respuesta</summary>

**No.** Al invertir el sentido, subidas y caídas intercambian sus papeles y se obtiene la misma ecuación reordenada.
</details>

### Elementos ideales

**10.** Un resistor de 100 Ω soporta una caída de 5 V. ¿Cuánto valen la corriente y la potencia?

<details>
<summary>Ver respuesta</summary>

$i = 5/100 = 50\,\text{mA}$ y $p = 5 \times 0{,}05 = 0{,}25\,\text{W}$.
</details>

**11.** ¿Por qué un resistor no puede entregar potencia, pero una fuente sí?

<details>
<summary>Ver respuesta</summary>

Porque con $R \ge 0$ se cumple $p = i^2 R \ge 0$: el resistor siempre absorbe. En una fuente la corriente puede salir por su terminal +, y entonces $p < 0$.
</details>

**12.** ¿Qué conexión no tiene solución: dos fuentes de 5 V y 8 V en paralelo, o dos fuentes de 5 V y 8 V en serie?

<details>
<summary>Ver respuesta</summary>

Las fuentes **en paralelo**: el mismo par de nodos tendría dos voltajes distintos (viola KVL). En serie simplemente se suman.
</details>

**13.** Una fuente dependiente vale $v_s = 10\,i_y$. ¿De qué tipo es y en qué unidad está la constante 10?

<details>
<summary>Ver respuesta</summary>

Es una fuente de **voltaje controlada por corriente**, y la constante está en **ohmios** (V/A).
</details>

**14.** El voltaje de un capacitor de 10 µF sube linealmente de 0 a 10 V en 5 ms. ¿Cuál es la corriente? ¿Cuánta energía almacena al final?

<details>
<summary>Ver respuesta</summary>

$i = 10\times10^{-6}\cdot\dfrac{10}{5\times10^{-3}} = 20\,\text{mA}$ y $w = \tfrac12(10\times10^{-6})(10^2) = 0{,}5\,\text{mJ}$.
</details>

**15.** Por un inductor de 5 mH circula una corriente constante de 3 A. ¿Cuánto vale su voltaje y su energía almacenada?

<details>
<summary>Ver respuesta</summary>

$v = L\,di/dt = 0$ (la corriente es constante: se comporta como un corto) y $w = \tfrac12(5\times10^{-3})(3^2) = 22{,}5\,\text{mJ}$.
</details>

### Números complejos

**16.** Expresa $z = -3 - j3$ en forma polar.

<details>
<summary>Ver respuesta</summary>

$|z| = \sqrt{18} = 3\sqrt2 \approx 4{,}24$. Está en el **3.er cuadrante**, así que $\theta = -135^\circ$ (o $225^\circ$), no $45^\circ$ como daría $\arctan(-3/-3)$.
</details>

**17.** Calcula $\left(2e^{j\pi/6}\right)\left(3e^{j\pi/3}\right)$ y $e^{j\pi} + 1$.

<details>
<summary>Ver respuesta</summary>

El producto es $6\,e^{j\pi/2} = j6$, y $e^{j\pi} + 1 = 0$.
</details>

**18.** Si $A = 3 + j4$, ¿cuánto valen $A\,A^{\ast}$ y $|1/A|$?

<details>
<summary>Ver respuesta</summary>

$A\,A^{\ast} = 3^2 + 4^2 = 25$ y $|1/A| = 1/|A| = 1/5 = 0{,}2$.
</details>

**19.** ¿Qué le pasa a un complejo cuando se multiplica por $j$?

<details>
<summary>Ver respuesta</summary>

**Rota $90^\circ$** en sentido antihorario sin cambiar su módulo. Por ejemplo, $j(3 + j) = -1 + j3$.
</details>

**20.** ¿Qué trayectoria describe $e^{j\omega t}$ al variar $t$? ¿Y $e^{(-\sigma + j\omega)t}$ con $\sigma > 0$?

<details>
<summary>Ver respuesta</summary>

El primero **gira** sobre el círculo unitario con velocidad angular $\omega$ y su parte real es $\cos\omega t$. El segundo describe una **espiral que se contrae** hacia el origen.
</details>

---

← [Anterior: Números complejos](C01-4-Numeros-complejos) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Capítulo 2 →](C02-Indice)
