# Cap. 1 · 5. Formulario y glosario

← [Anterior: Números complejos](C01-4-Numeros-complejos) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Autoevaluación →](C01-6-Autoevaluacion)

## Variables básicas

| Magnitud | Fórmula | Unidad |
|---|---|---|
| Voltaje | $v = \dfrac{dw}{dq}$ | V = J/C |
| Corriente | $i = \dfrac{dq}{dt}$ | A = C/s |
| Potencia absorbida | $p = v\,i = \dfrac{dw}{dt}$ | W = J/s |
| Voltaje de un elemento a partir de los nodos | $v = v_{(+)} - v_{(-)}$ | V |

**Regla de signos:** si la corriente **entra por el +** del elemento, $p = v\,i$; si entra por el **−**, $p = -v\,i$. Con $p > 0$ el elemento absorbe y con $p < 0$ entrega.

## Leyes y balance

| Ley | Enunciado |
|---|---|
| KVL | $\sum v_{\text{subida}} = \sum v_{\text{caída}}$ en cualquier lazo |
| KCL | $\sum i_{\text{entran}} = \sum i_{\text{salen}}$ en cualquier nodo |
| Balance de potencia | $\sum p_{\text{absorbidas}} = 0$ sumando **todos** los elementos |
| Serie | misma corriente |
| Paralelo | mismo voltaje |

## Elementos ideales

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

## Números complejos

| Concepto | Fórmula |
|---|---|
| Unidad imaginaria | $j^2 = -1$, $\;1/j = -j$ |
| Módulo y ángulo | $r = \sqrt{a^2 + b^2}$, $\;\theta = \arctan(b/a)$ ajustado al cuadrante |
| De polar a rectangular | $a = r\cos\theta$, $\;b = r\sin\theta$ |
| Euler | $e^{j\theta} = \cos\theta + j\sin\theta$ |
| Producto | $r_1 r_2\,e^{j(\theta_1 + \theta_2)}$ |
| Cociente | $\dfrac{r_1}{r_2}\,e^{j(\theta_1 - \theta_2)}$ |
| Conjugado | $z^* = a - jb = r\,e^{-j\theta}$, $\;z\,z^* = r^2$ |
| Coseno y seno | $\cos\theta = \dfrac{e^{j\theta} + e^{-j\theta}}{2}$, $\;\sin\theta = \dfrac{e^{j\theta} - e^{-j\theta}}{2j}$ |
| Señal sinusoidal | $\cos\omega t = \operatorname{Re}\{e^{j\omega t}\}$ |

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
| Conjugado | complex conjugate | $z^* = a - jb$ |

---

← [Anterior: Números complejos](C01-4-Numeros-complejos) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Autoevaluación →](C01-6-Autoevaluacion)
