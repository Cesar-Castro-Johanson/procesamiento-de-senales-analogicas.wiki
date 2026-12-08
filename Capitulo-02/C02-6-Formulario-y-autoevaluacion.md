# Cap. 2 · 6. Formulario y autoevaluación

← [Anterior: Máxima transferencia de potencia](C02-5-Maxima-transferencia-de-potencia) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Capítulo 3 →](C03-Indice)

## Formulario del Capítulo 2

| Tema | Fórmula |
|---|---|
| Serie | $R_s = R_1 + R_2 + \cdots + R_N$ |
| Paralelo | $R_p = \left(\frac{1}{R_1} + \cdots + \frac{1}{R_N}\right)^{-1}$; dos resistores: $\dfrac{R_1R_2}{R_1+R_2}$ |
| Divisor de voltaje | $v_1 = v_s\dfrac{R_1}{R_1+R_2}$ |
| Divisor de corriente | $i_1 = i_s\dfrac{R_2}{R_1+R_2}$ |
| Transformación de fuentes | $v_s = R_s\, i_s$ (mismo $R_s$, en serie ↔ en paralelo) |
| Corriente de rama (nodos) | $i_{n\to m} = \dfrac{v_n - v_m}{R}$ |
| Resistor compartido (mallas) | caída $= R\,(i_1 - i_2)$ en el sentido de $i_1$ |
| Superposición | $y = K_1 f_1 + K_2 f_2 + \cdots$ |
| Relación de terminales | $v = v_T - R_T\, i$ |
| Thevenin ↔ Norton | $i_N = v_T / R_T$ |
| Máxima potencia | $R_L = R_T$, $\;p_a = \dfrac{v_T^2}{4R_T} = \dfrac{i_N^2 R_T}{4}$ |

## Cómo suprimir fuentes

| Fuente | Se reemplaza por |
|---|---|
| Voltaje independiente | Corto circuito |
| Corriente independiente | Circuito abierto |
| Dependiente (cualquiera) | **No se suprime** |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Equivalente serie / paralelo | series / parallel equivalent |
| Divisor de voltaje / corriente | voltage / current division |
| Transformación de fuentes | source transformation |
| Método de nodos | node-voltage method |
| Supernodo | super-node |
| Método de mallas / corrientes de lazo | loop-current (mesh) method |
| Supermalla | super loop |
| Superposición | superposition |
| Supresión de fuentes | source suppression |
| Voltaje de circuito abierto | open-circuit voltage |
| Corriente de corto circuito | short-circuit current |
| Señal de prueba | test signal |
| Potencia disponible | available power |
| Carga adaptada | matched load |

## Autoevaluación

**1.** ¿Cuánto vale la resistencia equivalente de 4 Ω, 4 Ω y 2 Ω, todos en paralelo?

<details>
<summary>Ver respuesta</summary>

$4 \parallel 4 = 2\,\Omega$, y $2 \parallel 2 = 1\,\Omega$.
</details>

**2.** Se aplican 9 V a dos resistores en serie de 1 kΩ y 2 kΩ. ¿Cuánto voltaje cae en el de 2 kΩ?

<details>
<summary>Ver respuesta</summary>

$9 \cdot \dfrac{2}{1+2} = 6\,\text{V}$.
</details>

**3.** Una corriente de 3 A se reparte entre 2 Ω y 4 Ω en paralelo. ¿Por cuál pasa más corriente y cuánto?

<details>
<summary>Ver respuesta</summary>

Por el de **2 Ω**: $3 \cdot \dfrac{4}{2+4} = 2\,\text{A}$ (y 1 A por el de 4 Ω).
</details>

**4.** Transforma una fuente de 10 V en serie con 5 Ω en su equivalente de corriente.

<details>
<summary>Ver respuesta</summary>

Fuente de $10/5 = 2\,\text{A}$ en paralelo con 5 Ω, con la flecha hacia el lado donde estaba el +.
</details>

**5.** En el método de nodos, ¿qué haces si una fuente de voltaje une dos nodos que no son la referencia?

<details>
<summary>Ver respuesta</summary>

Relacionas los dos voltajes de nodo con el valor de la fuente y escribes **una sola KCL para el supernodo** que encierra a la fuente y a sus dos nodos.
</details>

**6.** Un resistor de 5 Ω es compartido por las mallas 1 y 2, con $i_1 = 3\,\text{A}$ e $i_2 = 1\,\text{A}$ (ambas en sentido horario). ¿Qué corriente lo atraviesa?

<details>
<summary>Ver respuesta</summary>

$i_1 - i_2 = 2\,\text{A}$ en el sentido de $i_1$, con una caída de $5 \times 2 = 10\,\text{V}$.
</details>

**7.** En un circuito lineal, al duplicar todas las fuentes independientes, ¿qué pasa con las respuestas? ¿Y con la potencia?

<details>
<summary>Ver respuesta</summary>

Todos los voltajes y corrientes se **duplican**. La potencia, que es $v\,i$, **se cuadruplica**: la potencia no es lineal y no se puede calcular por superposición.
</details>

**8.** Al aplicar superposición, ¿qué se hace con una fuente dependiente?

<details>
<summary>Ver respuesta</summary>

Se deja **activa** en todos los pasos; solo se suprimen las fuentes independientes.
</details>

**9.** Una red tiene $v_T = 6\,\text{V}$ y $i_N = 2\,\text{A}$. ¿Cuál es su $R_T$ y su potencia disponible?

<details>
<summary>Ver respuesta</summary>

$R_T = 6/2 = 3\,\Omega$ y $p_a = \dfrac{6^2}{4 \times 3} = 3\,\text{W}$, que se entregan a una carga de 3 Ω.
</details>

**10.** ¿Por qué en el Ejemplo 4 de Thevenin se usa una fuente de prueba en lugar de combinar resistores?

<details>
<summary>Ver respuesta</summary>

Porque la red tiene una **fuente dependiente**: su efecto no se puede representar con combinaciones serie-paralelo. Se excita la red con una fuente de prueba y se calcula $R_T = v/i$.
</details>

---

← [Anterior: Máxima transferencia de potencia](C02-5-Maxima-transferencia-de-potencia) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Capítulo 3 →](C03-Indice)
