# Cap. 3 · 1. Amplificadores operacionales y aritmética de señales

← [Índice del Cap. 3](C03-Indice) | [Siguiente: Derivadores e integradores →](C03-2-Derivadores-e-integradores)

A partir de este capítulo los voltajes y corrientes de un circuito se ven como **señales analógicas**, y los circuitos como bloques que realizan **operaciones matemáticas** sobre ellas: sumar, restar, escalar (amplificar), derivar e integrar. El componente clave es el **amplificador operacional** (op-amp).

## El op-amp y su modelo

El op-amp es un dispositivo de varios terminales. Para analizarlo bastan tres: la **entrada no inversora** (+), la **entrada inversora** (−) y la **salida** ($o$). Además se "energiza" (se **polariza**) conectando dos terminales a voltajes DC $\pm v_b$, típicamente de unos pocos voltios a unos 15 V. En los diagramas esas conexiones no se dibujan.

![Símbolo del op-amp y su modelo lineal](Capitulo-03/images/fig01_opamp_modelo.svg)

El modelo lineal equivalente (b) dice que

$$v_o = A\,(v_+ - v_-) - R_o\, i_o$$

| Parámetro | Nombre | Valor típico |
|---|---|---|
| $A$ | Ganancia en lazo abierto | $\sim 10^6$ |
| $R_i$ | Resistencia de entrada | $\sim 10^6\,\Omega$ |
| $R_o$ | Resistencia de salida | $\sim 1$ – $10\,\Omega$ |

El modelo describe el comportamiento en los terminales, no la estructura interna del op-amp (que tiene decenas de transistores).

### Región lineal y saturación

La salida no puede superar los voltajes de polarización: $\lvert v_o\rvert \le v_b$. El modelo lineal solo vale mientras

$$\lvert v_+ - v_-\rvert < \frac{v_b}{A}$$

Fuera de ese rango el op-amp está **saturado** ($v_o = \pm v_b$) y se comporta de forma no lineal.

![Característica de transferencia del op-amp](Capitulo-03/images/fig02_saturacion.svg)

Con $A \sim 10^6$ y $v_b \approx 10\,\text{V}$, la región lineal exige $\lvert v_+ - v_-\rvert < 10\,\mu\text{V}$. Por la resistencia de entrada circulan entonces menos de $10\,\mu\text{V} / 10^6\,\Omega = 10\,\text{pA}$.

### Aproximaciones del op-amp ideal

Para un op-amp **en operación lineal**:

$$v_+ \approx v_-, \qquad i_+ \approx 0, \qquad i_- \approx 0$$

> **Memorízalas.** Estas tres condiciones simplifican enormemente el análisis: basta aplicar KCL y KVL usándolas. Si un circuito con op-amp "no sale", casi siempre es porque se olvidó una de ellas.
>
> Ojo: **ninguna** de ellas fija $v_o$. El valor de la salida lo determina el circuito externo.

## Seguidor de voltaje y amplificador no inversor

![Seguidor de voltaje y amplificador no inversor](Capitulo-03/images/fig03_seguidor_no_inversor.svg)

**Seguidor de voltaje (a).** Como $i_+ \approx 0$, no cae voltaje en $R_s$, así que $v_+ \approx v_s$. Además $v_- \approx v_+$ y la salida está unida a la entrada inversora ($v_o = v_-$). Por lo tanto:

$$v_o \approx v_s$$

**Amplificador no inversor (b).** Como $i_- \approx 0$, $R_1$ y $R_2$ forman un divisor de voltaje: $v_- \approx v_o\,\dfrac{R_2}{R_1 + R_2}$. Con $v_- \approx v_+ \approx v_s$:

$$v_o \approx \left(1 + \frac{R_1}{R_2}\right) v_s, \qquad G = \frac{v_o}{v_s} \approx 1 + \frac{R_1}{R_2}$$

La ganancia es **positiva** (conserva el signo de la señal) y **no depende de $R_s$**. El seguidor es el caso $R_1 = 0$, $R_2 = \infty$, es decir, $G = 1$.

> **Ejemplo 1 (no inversor).** Con $R_1 = 30\,\text{k}\Omega$, $R_2 = 10\,\text{k}\Omega$ y $v_b = 12\,\text{V}$:
>
> - Ganancia: $G = 1 + 30/10 = 4$.
> - Con $v_s = 0{,}5\,\text{V}$: $\;v_o \approx 4 \times 0{,}5 = 2\,\text{V}$.
> - La salida no puede pasar de 12 V, así que el circuito solo es lineal para $\lvert v_s\rvert < 12/4 = 3\,\text{V}$. Con $v_s = 4\,\text{V}$ la salida quedaría saturada en 12 V, no en 16 V.

### El buffer evita el efecto de carga

Conectar directamente una carga a una red cambia el voltaje de la red. El seguidor usado como **buffer** (ganancia unitaria) entrega a la carga el voltaje completo, porque la corriente de la carga la suministra el op-amp y no la red.

![Efecto de carga con y sin buffer](Capitulo-03/images/fig04_efecto_de_carga.svg)

> **Ejemplo 2 (efecto de carga).** Una fuente de 2 V con resistencia interna de 1 kΩ alimenta una carga de 1 kΩ.
>
> - **Conexión directa:** por divisor de voltaje, $v_L = 2 \cdot \dfrac{1}{1 + 1} = 1\,\text{V}$. La mitad del voltaje se pierde en la resistencia interna.
> - **Con buffer:** $v_L \approx 2\,\text{V}$, porque por $R_s$ no circula corriente ($i_+ \approx 0$).
>
> Esto vale mientras la carga no sea demasiado pequeña: se necesita $R_L \gg R_o/A$, una condición que casi siempre se cumple.

### Realimentación negativa

En todos estos circuitos la salida se conecta (directamente o a través de resistores) a la **entrada inversora**. Esa **realimentación negativa** es lo que mantiene al op-amp en la región lineal: si $v_o$ intentara crecer demasiado, $v_-$ crecería con él y reduciría $v_+ - v_-$, frenando la salida.

Si por error la salida se conecta a la entrada **no inversora** (realimentación **positiva**), el circuito deja de comportarse como seguidor y puede quedar saturado en $\pm v_b$ aunque la entrada sea cero.

## Amplificador inversor

![Amplificador inversor](Capitulo-03/images/fig05_inversor.svg)

La entrada no inversora está a tierra, así que $v_+ = 0$ y por lo tanto $v_- \approx 0$ (la entrada inversora es una **tierra virtual**). La corriente que llega por $R_s$ es $v_s/R_s$, y como $i_- \approx 0$, toda ella sigue por $R_f$:

$$\frac{v_s}{R_s} = \frac{0 - v_o}{R_f} \;\;\Rightarrow\;\; v_o \approx -\frac{R_f}{R_s}\,v_s, \qquad G \approx -\frac{R_f}{R_s}$$

La ganancia es **negativa**: el amplificador **invierte** el signo de la señal.

### ¿Cuándo vale la aproximación ideal?

Reemplazando el op-amp por su modelo lineal y resolviendo con KCL se obtiene

$$v_o\left(\frac{1}{AR_s} + \frac{1}{AR_i} + \frac{1}{AR_f} + \frac{1}{R_f}\right) \approx -\frac{v_s}{R_s}$$

Los tres primeros términos son despreciables si $A \gg 1$ y $R_o \ll R_f \ll AR_s,\, AR_i$. Con resistores en el rango de los kΩ esto se cumple sin problema; con resistores de pocos ohmios, no. Además, la resistencia de Thevenin vista desde la salida es del orden de $R_o/A$, prácticamente cero: la ganancia **no cambia** al conectar una carga razonable.

> **Ejemplo 3 (inversor).** Con $R_f = 50\,\text{k}\Omega$ y $R_s = 10\,\text{k}\Omega$:
>
> - Ganancia ideal: $G = -50/10 = -5$. Con $v_s = 0{,}4\,\text{V}$: $\;v_o \approx -2\,\text{V}$.
> - Con un op-amp real de $A = 10^5$ y $R_i = 1\,\text{M}\Omega$, la fórmula completa da $G \approx -4{,}9997$: un error de apenas 0,006 %.

## Sumador y restador

![Amplificador sumador](Capitulo-03/images/fig06_sumador.svg)

**Sumador.** Es un inversor con varias entradas. Como $v_- \approx 0$, las corrientes de entrada $v_1/R_1$ y $v_2/R_2$ se suman y pasan por $R_f$:

$$v_o \approx -\left(\frac{R_f}{R_1}\,v_1 + \frac{R_f}{R_2}\,v_2\right)$$

Se pueden agregar más entradas de la misma manera, y cada una lleva su propio peso.

![Amplificador restador](Capitulo-03/images/fig07_restador.svg)

**Restador (diferencia).** Con los cuatro resistores iguales, el divisor de la entrada no inversora da $v_+ = v_1/2$, y entonces $v_- \approx v_1/2$. Aplicando KCL en la entrada inversora:

$$\frac{v_2 - \tfrac12 v_1}{R} = \frac{\tfrac12 v_1 - v_o}{R} \;\;\Rightarrow\;\; v_o \approx v_1 - v_2$$

> **Ejemplo 4 (sumador y restador).**
>
> - **Sumador** con $R_f = 10\,\text{k}\Omega$, $R_1 = 10\,\text{k}\Omega$ y $R_2 = 5\,\text{k}\Omega$: $\;v_o \approx -(v_1 + 2v_2)$. Con $v_1 = 1\,\text{V}$ y $v_2 = 0{,}5\,\text{V}$: $\;v_o \approx -2\,\text{V}$.
> - **Restador** con $v_1 = 3\,\text{V}$ y $v_2 = 1\,\text{V}$: $\;v_o \approx 2\,\text{V}$.

> **Ejemplo 5 (linealidad y saturación).** Un circuito lineal con op-amps da $v_o = 2\,\text{V}$ con ciertas fuentes. Si **todas** las fuentes se duplican, $v_o$ pasa a 4 V, siempre que ningún op-amp del circuito llegue a saturarse. Si alguna salida interna tuviera que superar $v_b$, el circuito deja de ser lineal y la duplicación ya no se cumple.

---

← [Índice del Cap. 3](C03-Indice) | [Siguiente: Derivadores e integradores →](C03-2-Derivadores-e-integradores)
