# Cap. 3 · 6. Formulario y autoevaluación

← [Anterior: Sistemas de orden n](C03-5-Sistemas-de-orden-n) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Capítulo 4 →](C04-Indice)

## Formulario del Capítulo 3

### Amplificadores operacionales

| Concepto | Fórmula |
|---|---|
| Modelo lineal | $v_o = A(v_+ - v_-) - R_o i_o$ |
| Región lineal | $\lvert v_+ - v_-\rvert < v_b/A$; si no, $v_o = \pm v_b$ (saturación) |
| Op-amp ideal (en régimen lineal) | $v_+ \approx v_-$, $\;i_+ \approx 0$, $\;i_- \approx 0$ |
| Seguidor (buffer) | $v_o \approx v_s$ |
| No inversor | $v_o \approx \left(1 + \dfrac{R_1}{R_2}\right) v_s$ |
| Inversor | $v_o \approx -\dfrac{R_f}{R_s}\,v_s$ |
| Sumador | $v_o \approx -\left(\dfrac{R_f}{R_1}v_1 + \dfrac{R_f}{R_2}v_2\right)$ |
| Restador (resistores iguales) | $v_o \approx v_1 - v_2$ |

### Derivadores e integradores

| Circuito | Relación |
|---|---|
| Capacitor | $i = C\dfrac{dv}{dt}$, $\;v(t) = v(t_0) + \dfrac{1}{C}\int_{t_0}^{t} i\,d\tau$ |
| Inductor | $v = L\dfrac{di}{dt}$, $\;i(t) = i(t_0) + \dfrac{1}{L}\int_{t_0}^{t} v\,d\tau$ |
| Derivador con op-amp ($C$ a la entrada) | $v_o = -RC\,\dfrac{dv_s}{dt}$ |
| Integrador con op-amp ($C$ en la realimentación) | $v_o = v_o(t_0) - \dfrac{1}{RC}\int_{t_0}^{t} v_s\,d\tau$ |
| Continuidad | $v_C$ y $i_L$ no pueden saltar |

### Sistemas LTI

| Concepto | Definición |
|---|---|
| Respuesta total | entrada cero (depende del estado inicial) + estado cero (depende de la entrada) |
| Linealidad de estado cero | $K_1 f_1 + K_2 f_2 \rightarrow K_1 y_1 + K_2 y_2$ |
| Invariancia en el tiempo | $f(t - t_0) \rightarrow y(t - t_0)$ |

### Circuitos de primer orden

| Concepto | Fórmula |
|---|---|
| EDO del RC | $\dfrac{dv}{dt} + \dfrac{1}{RC}v = \dfrac{1}{RC}v_s$ |
| EDO del RL (fuente de corriente) | $\dfrac{di}{dt} + \dfrac{R}{L}i = \dfrac{R}{L}I_s$ |
| Respuesta a fuente constante | $y(t) = \left[y(0^-) - y(\infty)\right]e^{-t/\tau} + y(\infty)$ |
| Constante de tiempo | $\tau = R_T C$ (RC), $\;\tau = L/R_T$ (RL) |
| Caso general | $y(t) = \left[y(0) - y_p(0)\right]e^{-at} + y_p(t)$ |

### Orden n

| Concepto | Regla |
|---|---|
| Polinomio característico | $s^n + a_1 s^{n-1} + \cdots + a_n$ |
| Entrada cero | $\sum_k A_k e^{s_k t}$ con $s_k$ las raíces |
| Disipativo | todas las raíces con parte real negativa |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Amplificador operacional (op-amp) | operational amplifier |
| Entrada inversora / no inversora | inverting / noninverting input |
| Ganancia en lazo abierto | open-loop gain |
| Saturación | saturation |
| Polarización | biasing |
| Seguidor de voltaje, buffer | voltage follower, buffer |
| Realimentación negativa / positiva | negative / positive feedback |
| Sumador / restador | adder (summer) / differencing circuit |
| Derivador / integrador | differentiator / integrator |
| Escalón unitario | unit step |
| Estado inicial | initial state |
| Respuesta de entrada cero / de estado cero | zero-input / zero-state response |
| Invariante en el tiempo | time-invariant |
| Sistema LTI | linear time-invariant system |
| Ecuación diferencial ordinaria (EDO) | ordinary differential equation (ODE) |
| Solución particular / homogénea / general | particular / homogeneous / general solution |
| Constante de tiempo | time constant |
| Transitorio | transient |
| Estado estacionario | steady state |
| Polinomio característico | characteristic polynomial |
| Disipativo | dissipative |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Amplificadores operacionales

**1.** ¿Cuáles son las tres aproximaciones del op-amp ideal y cuándo son válidas?

<details>
<summary>Ver respuesta</summary>

$v_+ \approx v_-$, $\;i_+ \approx 0$ e $i_- \approx 0$. Son válidas solo si el op-amp opera en la **región lineal**, lo que en la práctica exige realimentación negativa y que la salida no llegue a $\pm v_b$.
</details>

**2.** Diseña un amplificador no inversor con ganancia 6 usando $R_2 = 2\,\text{k}\Omega$.

<details>
<summary>Ver respuesta</summary>

$1 + R_1/R_2 = 6 \Rightarrow R_1 = 5R_2 = 10\,\text{k}\Omega$.
</details>

**3.** Un inversor tiene $R_s = 4\,\text{k}\Omega$ y $R_f = 12\,\text{k}\Omega$, con $v_b = 15\,\text{V}$. ¿Cuánto vale $v_o$ con $v_s = 2\,\text{V}$? ¿Y con $v_s = 6\,\text{V}$?

<details>
<summary>Ver respuesta</summary>

$G = -3$. Con 2 V: $v_o = -6\,\text{V}$. Con 6 V debería dar $-18\,\text{V}$, pero no puede bajar de $-15\,\text{V}$: el op-amp **se satura** en −15 V.
</details>

**4.** Un sumador tiene $R_f = 20\,\text{k}\Omega$, $R_1 = 10\,\text{k}\Omega$ y $R_2 = 20\,\text{k}\Omega$. ¿Cuánto vale $v_o$ si $v_1 = 1\,\text{V}$ y $v_2 = -3\,\text{V}$?

<details>
<summary>Ver respuesta</summary>

$v_o = -(2v_1 + 1\cdot v_2) = -(2 - 3) = 1\,\text{V}$.
</details>

**5.** ¿Para qué sirve un seguidor de voltaje si su ganancia es 1?

<details>
<summary>Ver respuesta</summary>

Para **aislar** (como *buffer*) una fuente de su carga: la carga recibe el voltaje completo de la fuente porque la corriente la entrega el op-amp, y así no se produce el efecto de carga.
</details>

### Derivadores e integradores

**6.** A un capacitor de 10 µF se le impone $v(t) = 5\sin(200t)\,\text{V}$. ¿Cuál es su corriente?

<details>
<summary>Ver respuesta</summary>

$i = C\,dv/dt = 10\times10^{-6}\cdot 5 \cdot 200\cos(200t) = 10\cos(200t)\,\text{mA}$.
</details>

**7.** Un capacitor de 2 F, descargado, recibe 4 A durante 3 s y luego cero. ¿Cuál es su voltaje final?

<details>
<summary>Ver respuesta</summary>

$v = \frac{1}{2}\cdot 4 \cdot 3 = 6\,\text{V}$, y se mantiene en 6 V cuando la corriente se anula.
</details>

**8.** ¿Por qué el voltaje de un capacitor no puede cambiar instantáneamente?

<details>
<summary>Ver respuesta</summary>

Porque un salto de voltaje implicaría un salto de carga ($q = Cv$) y de energía ($\tfrac12 Cv^2$), lo que requeriría corriente infinita.
</details>

**9.** Un integrador con op-amp tiene $RC = 0{,}5\,\text{s}$, $v_o(0) = 0$ y entrada constante de 2 V. ¿Cuánto vale $v_o(t)$? ¿Cuándo se satura si $v_b = 10\,\text{V}$?

<details>
<summary>Ver respuesta</summary>

$v_o(t) = -\frac{1}{0{,}5}\cdot 2\,t = -4t\,\text{V}$. Llega a −10 V en $t = 2{,}5\,\text{s}$.
</details>

### Sistemas LTI

**10.** ¿Es lineal el sistema $y(t) = 5\,f(t - 1)$? ¿Es invariante en el tiempo?

<details>
<summary>Ver respuesta</summary>

**Sí a ambas.** Duplicar la entrada duplica la salida, y retrasar la entrada en $t_0$ retrasa la salida en $t_0$.
</details>

**11.** ¿Es lineal el sistema $y(t) = f(t) + 1$?

<details>
<summary>Ver respuesta</summary>

**No**: con entrada y estado inicial cero la salida vale 1, y un sistema lineal daría 0. Además, duplicar la entrada no duplica la salida.
</details>

**12.** ¿Es invariante en el tiempo el sistema $y(t) = \cos(t)\,f(t)$?

<details>
<summary>Ver respuesta</summary>

**No**: retrasando la entrada se obtiene $\cos(t)\,f(t - t_0)$, mientras que la salida retrasada sería $\cos(t - t_0)\,f(t - t_0)$. (Sí es lineal.)
</details>

### Circuitos RC y RL

**13.** Un capacitor de 100 µF se carga a través de 10 kΩ. ¿Cuál es la constante de tiempo y cuánto tarda, en la práctica, en cargarse?

<details>
<summary>Ver respuesta</summary>

$\tau = RC = 1\,\text{s}$. En unos $5\tau = 5\,\text{s}$ alcanza el 99,3 % de su valor final.
</details>

**14.** Un capacitor está a 10 V en $t = 0^-$. Se conecta a una red cuyo equivalente de Thevenin es 4 V y 2 Ω, con $C = 0{,}5\,\text{F}$. Escribe $v(t)$.

<details>
<summary>Ver respuesta</summary>

$\tau = 2 \times 0{,}5 = 1\,\text{s}$, $\;v(\infty) = 4\,\text{V}$: $\;v(t) = (10 - 4)e^{-t} + 4 = 4 + 6e^{-t}\,\text{V}$.
</details>

**15.** En la pregunta anterior, separa la respuesta en entrada cero y estado cero.

<details>
<summary>Ver respuesta</summary>

Entrada cero: $10\,e^{-t}$. Estado cero: $4(1 - e^{-t})$. Su suma es $4 + 6e^{-t}$ ✔.
</details>

**16.** Un inductor de 4 H con $i(0^-) = 0$ se conecta en paralelo con un resistor de 2 Ω y una fuente de 5 A. Escribe $i(t)$.

<details>
<summary>Ver respuesta</summary>

$\tau = L/R = 2\,\text{s}$ e $i(\infty) = 5\,\text{A}$: $\;i(t) = 5\left(1 - e^{-t/2}\right)\,\text{A}$.
</details>

**17.** Un circuito RC recibe una entrada sinusoidal. ¿Qué forma tiene su respuesta en estado estacionario?

<details>
<summary>Ver respuesta</summary>

Una **sinusoide de la misma frecuencia** que la entrada, con otra amplitud y otra fase. El término exponencial de la solución homogénea es transitorio y desaparece.
</details>

### Sistemas de orden n

**18.** ¿Cuál es el orden de la EDO de un circuito con dos capacitores y un inductor (todos independientes)?

<details>
<summary>Ver respuesta</summary>

**Tercer orden**: hay tres elementos almacenadores de energía.
</details>

**19.** Una EDO tiene polinomio característico $s^2 + 4s + 3$. ¿Es disipativo el sistema?

<details>
<summary>Ver respuesta</summary>

$s^2 + 4s + 3 = (s + 1)(s + 3)$: las raíces $-1$ y $-3$ son negativas, así que la respuesta de entrada cero $Ae^{-t} + Be^{-3t}$ es transitoria y el sistema **es disipativo**.
</details>

**20.** ¿Y si el polinomio es $s^2 - 4$?

<details>
<summary>Ver respuesta</summary>

Raíces $\pm 2$: el término $e^{2t}$ crece sin límite, así que el sistema **no es disipativo**.
</details>

---

← [Anterior: Sistemas de orden n](C03-5-Sistemas-de-orden-n) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Capítulo 4 →](C04-Indice)
