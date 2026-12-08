# Cap. 1 · 3. Elementos ideales de circuito

← [Anterior: Leyes de Kirchhoff](C01-2-Leyes-de-Kirchhoff) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Números complejos →](C01-4-Numeros-complejos)

Los sistemas y dispositivos eléctricos se modelan con unos pocos **elementos ideales de dos terminales**. Cada uno cumple una función energética y tiene su propia relación $v$–$i$. En todas las relaciones, $v$ es la **caída** de voltaje en el sentido de $i$.

| Elemento | Función | Relación $v$–$i$ |
|---|---|---|
| Resistor | **Disipa** energía | $v = R\,i$ |
| Fuente de voltaje independiente | **Inyecta** energía | $v = v_s$, para cualquier $i$ |
| Fuente de corriente independiente | **Inyecta** energía | $i = i_s$, para cualquier $v$ |
| Fuentes dependientes | **Inyectan** energía controlada | $v_s$ o $i_s$ dependen de otra variable del circuito |
| Capacitor | **Almacena** energía | $i = C\,\dfrac{dv}{dt}$ |
| Inductor | **Almacena** energía | $v = L\,\dfrac{di}{dt}$ |

## Resistor ideal

![Resistor, corto circuito y circuito abierto](Capitulo-01/images/fig15_resistor_corto_abierto.svg)

**Ley de Ohm:**

$$v = R\,i, \qquad R \ge 0 \quad (\text{ohmio: } 1\,\Omega = 1\,\text{V/A})$$

Su potencia absorbida nunca es negativa:

$$p = v\,i = i^2 R = \frac{v^2}{R} \ge 0$$

Por eso un resistor **solo disipa** energía y la convierte en calor; nunca la inyecta al circuito. Su símbolo en zigzag recuerda la "fricción" que sufren las cargas al atravesarlo.

> **Ejemplo 1 (atención al sentido de la flecha).** Un resistor tiene una caída de 10 V de izquierda a derecha. Su flecha de corriente apunta de derecha a izquierda e indica $i = -2\,\text{A}$. Calcula $R$ y la potencia.
>
> ![Resistor con la flecha de corriente opuesta a la caída](Capitulo-01/images/fig16_resistor_signo.svg)
>
> La ley de Ohm exige la corriente **en el sentido de la caída**, es decir, de izquierda a derecha. Al invertir la flecha se invierte el signo, así que esa corriente vale $+2\,\text{A}$.
>
> $$R = \frac{10\,\text{V}}{2\,\text{A}} = 5\,\Omega, \qquad p = 10 \times 2 = 20\,\text{W}$$
>
> Usar $-2\,\text{A}$ daría $R = -5\,\Omega$, lo cual es imposible para un resistor.

### Corto circuito y circuito abierto

| Caso | Resistencia | Qué impone | Qué queda libre |
|---|---|---|---|
| **Corto** | $R = 0$ | $v = 0$ | La corriente (la fija el resto del circuito) |
| **Abierto** | $R = \infty$ | $i = 0$ | El voltaje (lo fija el resto del circuito) |

En ambos casos la potencia absorbida es cero: en un corto no hay fricción y en un abierto no hay transporte de carga. Los dos extremos de un corto son, en la práctica, **el mismo nodo**.

## Fuentes independientes

![Símbolos de fuentes ideales](Capitulo-01/images/fig17_fuentes.svg)

- **Fuente de voltaje independiente:** mantiene un voltaje $v_s$ entre sus terminales **cualquiera que sea su corriente**. Esa corriente depende del resto del circuito.
- **Fuente de corriente independiente:** mantiene una corriente $i_s$ **cualquiera que sea su voltaje**. Ese voltaje depende del resto del circuito.

Los signos + / − y la flecha solo fijan las referencias: $v_s$ e $i_s$ pueden ser positivos o negativos.

### Circuitos mal especificados

Algunas conexiones de elementos ideales contradicen KVL o KCL y **no tienen solución**:

![Conexiones imposibles de elementos ideales](Capitulo-01/images/fig18_mal_especificados.svg)

- **(a)** Dos fuentes de voltaje distintas en **paralelo**: KVL exigiría que el mismo par de nodos tenga 5 V y 8 V a la vez.
- **(b)** Dos fuentes de corriente distintas en **serie**: KCL exigiría que la misma rama lleve 2 A y 3 A a la vez.
- **(c)** Una fuente de corriente en serie con un **abierto**: la fuente exige 2 A y el abierto exige 0 A.

Por la misma razón, una fuente de voltaje ideal no puede conectarse directamente en corto.

## Fuentes dependientes (controladas)

Se dibujan con un **rombo**. Se comportan como las fuentes independientes, pero su valor es **proporcional a un voltaje $v_x$ o a una corriente $i_y$** de otra parte del circuito. Modelan, por ejemplo, transistores y amplificadores.

| Tipo | Relación | Constante | Unidad de la constante |
|---|---|---|---|
| Voltaje controlado por voltaje | $v_s = A\,v_x$ | $A$ | sin unidad |
| Voltaje controlado por corriente | $v_s = B\,i_y$ | $B$ | Ω |
| Corriente controlada por voltaje | $i_s = C\,v_x$ | $C$ | S (siemens = Ω⁻¹) |
| Corriente controlada por corriente | $i_s = D\,i_y$ | $D$ | sin unidad |

![Circuito con una fuente de corriente controlada por voltaje](Capitulo-01/images/fig19_vccs.svg)

> **Ejemplo 2 (fuente de corriente controlada por voltaje).** La fuente dependiente extrae del nodo superior una corriente $0{,}25\,v_x$, donde $v_x$ es el voltaje del resistor de 4 Ω. Calcula $v_x$, la corriente $i$ y las potencias.
>
> **KCL en el nodo superior.** Entra por el resistor de 2 Ω $\;i = (12 - v_x)/2$. Salen $v_x/4$ por el resistor de 4 Ω y $0{,}25\,v_x$ por la fuente dependiente:
>
> $$\frac{12 - v_x}{2} = \frac{v_x}{4} + 0{,}25\,v_x \;\;\Rightarrow\;\; 6 - \frac{v_x}{2} = \frac{v_x}{2} \;\;\Rightarrow\;\; v_x = 6\,\text{V}$$
>
> Entonces $i = (12 - 6)/2 = 3\,\text{A}$ y la fuente dependiente lleva $0{,}25 \times 6 = 1{,}5\,\text{A}$ hacia abajo.
>
> | Elemento | Potencia absorbida |
> |---|---|
> | Fuente de 12 V | $-12 \times 3 = -36\,\text{W}$ |
> | Resistor de 2 Ω | $2 \times 3^2 = +18\,\text{W}$ |
> | Resistor de 4 Ω | $6^2/4 = +9\,\text{W}$ |
> | Fuente dependiente | $6 \times 1{,}5 = +9\,\text{W}$ |
> | **Suma** | $\mathbf{0}$ ✔ |
>
> En este circuito la fuente dependiente **absorbe** potencia: una fuente no siempre entrega energía.

![Circuito con una fuente de voltaje controlada por corriente](Capitulo-01/images/fig20_ccvs.svg)

> **Ejemplo 3 (fuente de voltaje controlada por corriente).** Una fuente de 12 V alimenta un resistor de 2 Ω, por el que circula $i_x$, en serie con una fuente dependiente $v_s = 3\,i_x$ (+ arriba).
>
> **KVL en sentido horario:** $\;12 = 2\,i_x + 3\,i_x \Rightarrow i_x = 2{,}4\,\text{A}$ y $v_s = 7{,}2\,\text{V}$.
>
> Potencias: fuente de 12 V, $-28{,}8\,\text{W}$; resistor, $+11{,}52\,\text{W}$; fuente dependiente, $+17{,}28\,\text{W}$. Suma $= 0$ ✔.

## Capacitor e inductor

![Símbolos del capacitor y del inductor](Capitulo-01/images/fig21_capacitor_inductor.svg)

$$i = C\,\frac{dv}{dt} \quad (\text{capacitor}) \qquad\qquad v = L\,\frac{di}{dt} \quad (\text{inductor})$$

| | Capacitor | Inductor |
|---|---|---|
| Parámetro | Capacitancia $C \ge 0$ | Inductancia $L \ge 0$ |
| Unidad | farad: $1\,\text{F} = 1\,\text{A·s/V}$ | henrio: $1\,\text{H} = 1\,\text{V·s/A}$ |
| Energía almacenada | $w = \tfrac12 C v^2$ | $w = \tfrac12 L i^2$ |
| Dónde se almacena | Campo eléctrico, por la separación de cargas entre sus placas ($q = Cv$) | Campo magnético creado por su corriente (enlace de flujo $\lambda = Li$) |
| En DC se comporta como | **Abierto** ($i = 0$) | **Corto** ($v = 0$) |

### Almacenan energía, no la disipan

Para el capacitor:

$$p = v\,i = v\,C\frac{dv}{dt} = \frac{d}{dt}\left(\tfrac12 C v^2\right)$$

Cuando $p > 0$ la energía almacenada $w$ **aumenta** (el capacitor toma energía del circuito). Cuando $p < 0$, $w$ **disminuye** (el capacitor devuelve esa energía). El inductor se comporta igual con $w = \tfrac12 L i^2$.

![Voltaje, corriente, potencia y energía de un capacitor](Capitulo-01/images/fig22_capacitor_graficas.svg)

> **Ejemplo 4 (leer las gráficas).** El voltaje de un capacitor de 2 µF sube de 0 a 5 V en 1 ms, se mantiene 1 ms y baja a 0 en 1 ms.
>
> - **Subida:** $i = C\,\dfrac{\Delta v}{\Delta t} = 2\times10^{-6}\cdot\dfrac{5}{10^{-3}} = 10\,\text{mA}$. La potencia es positiva y la energía crece hasta $\tfrac12 (2\times10^{-6})(5^2) = 25\,\mu\text{J}$.
> - **Voltaje constante:** $dv/dt = 0$, así que $i = 0$, $p = 0$ y la energía se **conserva**.
> - **Bajada:** $i = -10\,\text{mA}$ y $p < 0$: el capacitor **devuelve** los 25 µJ al circuito.
>
> Un resistor, en cambio, nunca podría devolver energía.

> **Ejemplo 5 (inductor).** La corriente de un inductor de 10 mH crece linealmente de 0 a 2 A en 4 ms.
>
> $$v = L\,\frac{\Delta i}{\Delta t} = 10\times10^{-3}\cdot\frac{2}{4\times10^{-3}} = 5\,\text{V}, \qquad w = \tfrac12 (10\times10^{-3})(2^2) = 20\,\text{mJ}$$

### DC y AC

- **DC** (corriente continua): voltajes y corrientes constantes. Las derivadas son cero, así que el capacitor equivale a un **abierto** y el inductor a un **corto**.
- **AC** (corriente alterna): señales que varían en el tiempo. Aquí capacitores e inductores almacenan y devuelven energía y su comportamiento ya no es trivial. Su análisis empieza en el Capítulo 3.

![Circuito con L y C y su equivalente en DC](Capitulo-01/images/fig23_dc_equivalente.svg)

> **Ejemplo 6 (equivalente en DC).** La fuente es de 12 V constante. Calcula la corriente de la fuente y el voltaje del capacitor.
>
> Reemplazamos el inductor por un **corto** y el capacitor por un **abierto** (figura b). Queda un lazo con 4 Ω y 2 Ω en serie:
>
> $$i = \frac{12}{4 + 2} = 2\,\text{A}$$
>
> El capacitor está en paralelo con el resistor de 2 Ω, así que $v_C = 2 \times 2 = 4\,\text{V}$. El inductor lleva 2 A con voltaje cero.

---

← [Anterior: Leyes de Kirchhoff](C01-2-Leyes-de-Kirchhoff) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Números complejos →](C01-4-Numeros-complejos)
