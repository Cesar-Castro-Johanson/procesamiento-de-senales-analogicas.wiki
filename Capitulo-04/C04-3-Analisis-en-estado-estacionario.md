# Cap. 4 · 3. Análisis en estado estacionario sinusoidal

← [Anterior: Impedancia y método fasorial](C04-2-Impedancia-y-metodo-fasorial) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Potencia promedio y disponible →](C04-4-Potencia-promedio-y-disponible)

El término **estado estacionario sinusoidal** se refiere a la respuesta de estado estacionario de un sistema LTI disipativo a entradas cosinusoidales. En esta página se aplican las técnicas del [Capítulo 2](C02-Indice) a circuitos fasoriales: son las mismas, solo que con números complejos.

## Combinaciones de impedancias

$$Z_s = Z_1 + Z_2 \quad (\text{serie}), \qquad Z_p = \frac{Z_1 Z_2}{Z_1 + Z_2} \quad (\text{paralelo})$$

> **Ejemplo 1.** Con $Z_1 = 3\,\Omega$ y $Z_2 = j4\,\Omega$:
>
> - Serie: $Z_s = 3 + j4 = 5\angle 53{,}13^\circ\,\Omega$.
> - Paralelo: $Z_p = \dfrac{3 \cdot j4}{3 + j4} = \dfrac{j12\,(3 - j4)}{25} = \dfrac{48 + j36}{25} = 1{,}92 + j1{,}44\,\Omega$.
>
> Para dividir, se multiplicó numerador y denominador por el **conjugado** del denominador.

![Circuito RL en paralelo y su circuito fasorial](Capitulo-04/images/fig07_rl_paralelo.svg)

> **Ejemplo 2 (RL en paralelo).** Calcula la corriente $i(t)$ de la fuente $6\cos(3t)$ V.
>
> Con $\omega = 3$ rad/s, el inductor de 1 H vale $j3\,\Omega$. En paralelo con 3 Ω:
>
> $$Z_p = \frac{3 \cdot j3}{3 + j3} = \frac{j3}{1 + j} = \frac{j3(1 - j)}{2} = 1{,}5 + j1{,}5\,\Omega$$
>
> $$I = \frac{6}{1{,}5 + j1{,}5} = \frac{4}{1 + j} = 2 - j2 = 2{,}83\angle -45^\circ\ \text{A} \;\;\Rightarrow\;\; i(t) = 2{,}83\cos(3t - 45^\circ)\ \text{A}$$

## Divisores de voltaje y de corriente

![Divisores fasoriales](Capitulo-04/images/fig08_divisores_fasoriales.svg)

$$V_1 = V\,\frac{Z_1}{Z_1 + Z_2}, \qquad V_2 = V\,\frac{Z_2}{Z_1 + Z_2}$$

$$I_1 = I\,\frac{Z_2}{Z_1 + Z_2}, \qquad I_2 = I\,\frac{Z_1}{Z_1 + Z_2}$$

![Circuito RL en serie](Capitulo-04/images/fig09_rl_serie.svg)

> **Ejemplo 3 (divisor de voltaje).** Una fuente de 5 V (fasor) alimenta en serie un inductor de $j4\,\Omega$ y un resistor de 3 Ω.
>
> $$V_R = 5\cdot\frac{3}{3 + j4} = \frac{15}{5\angle 53{,}13^\circ} = 3\angle -53{,}13^\circ\ \text{V}, \qquad V_L = 5\cdot\frac{j4}{3 + j4} = 4\angle 36{,}87^\circ\ \text{V}$$
>
> ![Diagrama fasorial del divisor RL](Capitulo-04/images/fig10_diagrama_fasorial_rl.svg)
>
> **Las amplitudes suman 3 + 4 = 7 V, más que los 5 V de la fuente**, y aun así la KVL se cumple: $V_R + V_L = (1{,}8 - j2{,}4) + (3{,}2 + j2{,}4) = 5$ ✔. La KVL vale para los **fasores** (o para las señales en cada instante), no para las amplitudes.

> **Ejemplo 4 (divisor de corriente).** Una fuente de 4 A (fasor) alimenta en paralelo un resistor de 2 Ω y un capacitor de $-j2\,\Omega$.
>
> $$I_R = 4\cdot\frac{-j2}{2 - j2} = 2 - j2\ \text{A}, \qquad I_C = 4\cdot\frac{2}{2 - j2} = 2 + j2\ \text{A}$$
>
> Las dos corrientes tienen amplitud 2,83 A, y suman exactamente 4 A ✔.

## Transformación de fuentes y superposición

**Transformación de fuentes:** una fuente $V_s$ en serie con $Z_s$ equivale a una fuente $I_s$ en paralelo con $Z_s$ si

$$V_s = Z_s\,I_s$$

**Superposición:** cualquier fasor del circuito es una combinación lineal de los fasores de las fuentes independientes, con **coeficientes complejos**. Para calcular cada contribución se suprimen las demás fuentes (voltaje → corto, corriente → abierto).

## Equivalentes de Thevenin y Norton

Toda red lineal en estado estacionario sinusoidal se comporta en sus terminales como

$$V = V_T - Z_T\,I$$

y se puede reemplazar por su equivalente de Thevenin ($V_T$ en serie con $Z_T$) o de Norton ($I_N$ en paralelo con $Z_T$), con $Z_T = V_T / I_N$.

![Red con dos fuentes y su equivalente de Thevenin](Capitulo-04/images/fig11_thevenin_superposicion.svg)

> **Ejemplo 5 (Thevenin por superposición).** Calcula el equivalente de Thevenin entre $a$ y $b$.
>
> - **Solo $V_s$** ($I_s$ abierta): divisor de voltaje sobre el capacitor:
>
>   $$V_s\,\frac{-j2}{2 - j2} = (0{,}5 - j0{,}5)\,V_s$$
>
> - **Solo $I_s$** ($V_s$ en corto): la corriente $I_s$ ve $2 \parallel (-j2)$:
>
>   $$I_s\,\frac{2(-j2)}{2 - j2} = (1 - j)\,I_s$$
>
> - **Sumando:** $\;V_T = (0{,}5 - j0{,}5)\,V_s + (1 - j)\,I_s$.
> - **$Z_T$** (fuentes suprimidas): $\;Z_T = 2 \parallel (-j2) = 1 - j\,\Omega$.
>
> Con $V_s = 4$ V e $I_s = 1$ A: $\;V_T = 3 - j3 = 4{,}24\angle -45^\circ$ V e $\;I_N = \dfrac{V_T}{Z_T} = \dfrac{3 - j3}{1 - j} = 3$ A.
>
> **Comprobación con el corto:** al unir $a$ y $b$, el capacitor queda en corto; por el resistor llegan $4/2 = 2$ A y la fuente aporta 1 A, así que $I_N = 3$ A ✔.

## Método de nodos con fasores

![Circuito fasorial para el método de nodos](Capitulo-04/images/fig12_nodos_fasorial.svg)

> **Ejemplo 6 (nodos).** Calcula $V_1$ y $V_2$.
>
> **KCL en el nodo 1** (corrientes que salen):
>
> $$\frac{V_1 - 10}{5} + \frac{V_1}{j5} + \frac{V_1 - V_2}{-j5} = 0$$
>
> **KCL en el nodo 2:**
>
> $$\frac{V_2 - V_1}{-j5} + \frac{V_2}{5} = 0$$
>
> Con $\frac{1}{j5} = -j0{,}2$ y $\frac{1}{-j5} = j0{,}2$, y multiplicando por 5, las ecuaciones quedan:
>
> $$V_1 - jV_2 = 10, \qquad (1 + j)\,V_2 = jV_1$$
>
> De la segunda, $V_2 = \dfrac{1 + j}{2}\,V_1$. Sustituyendo en la primera: $\;\dfrac{3 - j}{2}\,V_1 = 10$.
>
> $$V_1 = \frac{20}{3 - j} = 6 + j2 = 6{,}32\angle 18{,}43^\circ\ \text{V}, \qquad V_2 = 2 + j4 = 4{,}47\angle 63{,}43^\circ\ \text{V}$$

El método de mallas se aplica igual: KVL en cada malla con las impedancias, incluyendo supermallas cuando una fuente de corriente es compartida.

---

← [Anterior: Impedancia y método fasorial](C04-2-Impedancia-y-metodo-fasorial) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Potencia promedio y disponible →](C04-4-Potencia-promedio-y-disponible)
