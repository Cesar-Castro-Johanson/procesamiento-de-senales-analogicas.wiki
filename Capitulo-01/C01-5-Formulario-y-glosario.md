# Cap. 1 · 5. Formulario y glosario

← [Anterior: Números complejos](C01-4-Numeros-complejos) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Autoevaluación →](C01-6-Autoevaluacion)

## Formulario del capítulo

### Variables básicas

| Magnitud | Fórmula | Unidad |
|---|---|---|
| Voltaje | $v = \dfrac{dw}{dq}$ | V = J/C |
| Corriente | $i = \dfrac{dq}{dt}$ | A = C/s |
| Potencia absorbida | $p = v\,i = \dfrac{dw}{dt}$ | W = J/s |
| Voltaje de un elemento | $v = v_{(+)} - v_{(-)}$ | V |

### Leyes de Kirchhoff

| Ley | Enunciado |
|---|---|
| KVL | $\sum v_{\text{subida}} = \sum v_{\text{caída}}$ en cualquier lazo |
| KCL | $\sum i_{\text{entran}} = \sum i_{\text{salen}}$ en cualquier nodo |
| Balance de potencia | $\sum p_{\text{absorbidas}} = 0$ en todo el circuito |

### Elementos

| Elemento | Relación | Potencia / energía |
|---|---|---|
| Resistor | $v = R\,i$ | $p = i^2 R = v^2/R \ge 0$ |
| Corto | $v = 0$ | $p = 0$ |
| Abierto | $i = 0$ | $p = 0$ |
| Capacitor | $i = C\,\dfrac{dv}{dt}$ | $w = \tfrac12 C v^2$ |
| Inductor | $v = L\,\dfrac{di}{dt}$ | $w = \tfrac12 L i^2$ |
| Fuente de voltaje | $v = v_s$ | $p = \pm v_s\, i$ |
| Fuente de corriente | $i = i_s$ | $p = \pm v\, i_s$ |

En DC: capacitor = abierto, inductor = corto.

### Números complejos

| Concepto | Fórmula |
|---|---|
| Euler | $e^{j\theta} = \cos\theta + j\sin\theta$ |
| Módulo | $r = \sqrt{a^2 + b^2}$ |
| Ángulo | $\theta = \arctan(b/a)$ (ajustar al cuadrante) |
| Producto | $r_1 r_2\, e^{j(\theta_1 + \theta_2)}$ |
| Cociente | $\dfrac{r_1}{r_2}\, e^{j(\theta_1 - \theta_2)}$ |
| Conjugado | $z^* = a - jb$, $\;z\,z^* = r^2$ |
| Coseno | $\cos\theta = \dfrac{e^{j\theta} + e^{-j\theta}}{2}$ |

## Regla de signos en una frase

> Si la corriente **entra por el terminal +** del elemento, la potencia absorbida es $p = v\,i$; si entra por el **−**, es $p = -v\,i$.

## Glosario (español – inglés)

| Español | English | Significado breve |
|---|---|---|
| Voltaje / tensión | voltage | Energía por unidad de carga entre dos puntos |
| Corriente | current | Carga neta que pasa por unidad de tiempo |
| Potencia absorbida | absorbed power | $p = v\,i$ con la corriente entrando por + |
| Polaridad | polarity | Signos + y − que definen la referencia de $v$ |
| Caída de voltaje | voltage drop | Recorrer un elemento de + a − |
| Subida de voltaje | voltage rise | Recorrer un elemento de − a + |
| Nodo | node | Punto de conexión entre terminales de elementos |
| Nodo de referencia / tierra | reference node / ground | Nodo con potencial cero elegido arbitrariamente |
| Voltaje de nodo / potencial | node voltage / electrical potential | Voltaje de un nodo respecto a la referencia |
| Lazo | loop | Camino cerrado a través de elementos |
| En serie | in series | Elementos con la misma corriente |
| En paralelo | in parallel | Elementos con el mismo voltaje |
| Ley de Ohm | Ohm's law | $v = R\,i$ |
| Resistencia | resistance | $R$, en ohmios |
| Corto circuito | short circuit | $R = 0$ |
| Circuito abierto | open circuit | $R = \infty$ |
| Fuente independiente | independent source | Valor fijo, no depende del resto del circuito |
| Fuente dependiente / controlada | dependent / controlled source | Valor proporcional a otra variable del circuito |
| Capacitancia | capacitance | $C$, en farads |
| Inductancia | inductance | $L$, en henrios |
| Energía almacenada | stored energy | $\tfrac12 C v^2$ ó $\tfrac12 L i^2$ |
| Parte real / imaginaria | real / imaginary part | $a$ y $b$ de $a + jb$ |
| Módulo / ángulo | magnitude / angle | $r$ y $\theta$ de $r\angle\theta$ |
| Conjugado | complex conjugate | $z^* = a - jb$ |

---

← [Anterior: Números complejos](C01-4-Numeros-complejos) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Autoevaluación →](C01-6-Autoevaluacion)
