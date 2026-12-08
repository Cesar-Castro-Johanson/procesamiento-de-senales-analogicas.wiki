# Cap. 6 · 5. Potencia, teorema de Parseval y distorsión armónica

← [Anterior: Respuesta de sistemas LTI a entradas periódicas](C06-4-Respuesta-LTI-a-entradas-periodicas) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Formulario y autoevaluación →](C06-6-Formulario-y-autoevaluacion)

## Potencia promedio de una señal

Si $f(t)$ es un voltaje (o una corriente) aplicado a un resistor de 1 Ω, la potencia instantánea es $\lvert f(t)\rvert^2$ y la **potencia promedio** es

$$P = \frac{1}{T}\int_T \lvert f(t)\rvert^2\,dt$$

Aunque $f(t)$ no sea un voltaje, se sigue llamando **potencia de la señal**: en la práctica, el costo de generar o transmitir $f(t)$ es proporcional a $P$. (Su raíz cuadrada, $\sqrt P$, es el **valor rms** de la señal.)

## Teorema de Parseval

La misma potencia se puede calcular **con los coeficientes de Fourier**:

> $$P = \frac{1}{T}\int_T \lvert f(t)\rvert^2\,dt = \sum_{n=-\infty}^{\infty}\lvert F_n\rvert^2$$
>
> Para $f(t)$ real, en forma compacta:
>
> $$P = \frac{c_0^2}{4} + \sum_{n=1}^{\infty}\frac{c_n^2}{2}$$

Interpretación: la potencia total es la potencia DC, $(c_0/2)^2$, **más** la potencia de cada armónico, $c_n^2/2$ (la potencia de una cosinusoide de amplitud $c_n$ en 1 Ω, como en el [Capítulo 4](C04-4-Potencia-promedio-y-disponible)). Como los armónicos son ortogonales, **sus potencias se suman** sin términos cruzados.

El gráfico de $\lvert F_n\rvert^2$ frente a $n\omega_o$ es el **espectro de potencia**: muestra cómo se reparte la potencia entre las frecuencias, igual que un arcoíris muestra los colores que componen la luz del sol.

> **Ejemplo 1 (comprobar Parseval con el diente de sierra).** $f(t) = t$ en $0 < t < 1$, $T = 1$, con $c_0 = 1$ y $c_n = \frac{1}{\pi n}$ ([página 2](C06-2-Coeficientes-de-Fourier)).
>
> - **En el tiempo:** $P = \int_0^1 t^2\,dt = \dfrac13$.
> - **Con Parseval:** $P = \dfrac{1}{4} + \sum_{n=1}^{\infty}\dfrac{1}{2\pi^2 n^2} = \dfrac14 + \dfrac{1}{2\pi^2}\cdot\dfrac{\pi^2}{6} = \dfrac14 + \dfrac{1}{12} = \dfrac13$ ✔ (usando $\sum 1/n^2 = \pi^2/6$).
>
> Un cuarto de la potencia está en DC y el resto (1/12) en los armónicos.

> **Ejemplo 2 (¿cuánta potencia llevan los primeros armónicos?).** Para la cuadrada de $\pm 2$: $P = \frac{1}{2\pi}\int_0^{2\pi} 4\,dt = 4$, porque $\lvert s(t)\rvert^2 = 4$ siempre.
>
> | Armónicos incluidos | Potencia | % del total |
> |---|---|---|
> | 1 | $\frac12\left(\frac{8}{\pi}\right)^2 = 3{,}242$ | 81,1 % |
> | 1, 3 | 3,603 | 90,1 % |
> | 1, 3, 5 | 3,732 | 93,3 % |
> | todos | 4 | 100 % |
>
> ![Espectro de potencia y potencia acumulada de la onda cuadrada](Capitulo-06/images/fig13_espectro_de_potencia.svg)
>
> Si esta onda pasa por un **pasabajos ideal** que deja pasar solo $\lvert\omega\rvert < 6$ rad/s (los armónicos 1, 3 y 5), la salida conserva $P_y = 3{,}732$, el 93,3 % de la potencia, aunque ya no tenga saltos.

> **Ejemplo 3 (potencia a la salida del RC).** En el Ejemplo 1 de la [página 4](C06-4-Respuesta-LTI-a-entradas-periodicas), cada armónico de salida tiene potencia $\frac12 c_n^2\lvert H(n)\rvert^2$:
>
> $$P_y = \sum_{n\ \text{impar}}\frac{32}{\pi^2}\cdot\frac{1}{n^2(1 + n^2)} \approx 1{,}621 + 0{,}036 + 0{,}005 + \cdots \approx 1{,}66$$
>
> El pasabajos RC entrega solo el 41,6 % de la potencia de entrada: atenúa incluso la fundamental ($\lvert H(1)\rvert^2 = 1/2$).

## Distorsión armónica

Un sistema **lineal** responde a $\cos(\omega_o t)$ solo con $\cos(\omega_o t + \phi)$. Un sistema real (un amplificador, un altavoz, un transformador) suele tener una pequeña **no linealidad** que agrega armónicos que no estaban en la entrada.

> **Ejemplo 4 (no linealidad cuadrática).** Un amplificador responde $y = f + 0{,}2f^2$. Con $f(t) = \cos(\omega_o t)$, usando $\cos^2\theta = \frac12(1 + \cos 2\theta)$:
>
> $$y(t) = 0{,}1 + \cos(\omega_o t) + 0{,}1\cos(2\omega_o t)$$
>
> Aparecen un término DC (0,1) y un **segundo armónico**. La **distorsión de segundo armónico** es la razón entre la potencia del 2.º armónico y la de la fundamental:
>
> $$\frac{0{,}1^2/2}{1^2/2} = 0{,}01 = 1\ \%$$
>
> En general, para $y = Af + Bf^2$ vale $\dfrac{B^2}{4A^2}$. (La componente DC preocupa menos: se elimina con un capacitor de acople o un pasaaltos.)

Si la salida tiene muchos armónicos, $y(t) = \frac{c_0}{2} + \sum c_n\cos(n\omega_o t + \theta_n)$, se usa la **distorsión armónica total (THD)**: potencia de todos los armónicos desde el 2.º, dividida por la potencia de la fundamental. Por Parseval:

> $$\mathrm{THD} = \frac{\sum_{n=2}^{\infty} c_n^2/2}{c_1^2/2} = \frac{\sum_{n=2}^{\infty} c_n^2}{c_1^2} = \frac{P_y - \frac{c_0^2}{4} - \frac{c_1^2}{2}}{\frac{c_1^2}{2}}$$

La última forma es útil cuando $P_y$ es fácil de calcular en el tiempo.

> **Ejemplo 5 (THD a partir de los armónicos).** Un generador debería entregar $\cos(\omega_o t)$, pero entrega $y(t) = \cos(\omega_o t) + 0{,}2\cos(3\omega_o t) + 0{,}05\cos(5\omega_o t)$.
>
> $$\mathrm{THD} = \frac{0{,}2^2 + 0{,}05^2}{1^2} = 0{,}04 + 0{,}0025 = 4{,}25\ \%$$

> **Ejemplo 6 (THD de formas de onda conocidas).** Si se quiere una cosinusoide y se obtiene otra forma de onda de la misma frecuencia:
>
> | Forma de onda | $c_n$ | THD | Cálculo |
> |---|---|---|---|
> | Triangular | $\propto 1/n^2$, impares | 1,47 % | $\sum_{n=3,5,\ldots} 1/n^4 = \frac{\pi^4}{96} - 1$ |
> | Cuadrada | $\propto 1/n$, impares | 23,4 % | $\frac{P - c_1^2/2}{c_1^2/2} = \frac{4 - 32/\pi^2}{32/\pi^2} = \frac{\pi^2}{8} - 1$ |
> | Diente de sierra (media cero) | $\propto 1/n$, todos | 64,5 % | $\sum_{n\geq 2} 1/n^2 = \frac{\pi^2}{6} - 1$ |
>
> La triangular "se parece" mucho más a una cosinusoide que la cuadrada, y eso se refleja en su THD.

> **Ejemplo 7 (recorte o *clipping*).** Un amplificador cuya salida no puede superar ±1 V recibe una señal que debería dar $1{,}5\cos t$. La salida queda recortada:
>
> ![Recorte y su espectro](Capitulo-06/images/fig14_recorte_y_distorsion.svg)
>
> Calculando sus coeficientes (numéricamente): $c_1 = 1{,}171$, $c_3 = 0{,}176$, $c_5 = 0{,}020$, $c_7 = 0{,}029$, … y $\mathrm{THD} \approx 2{,}4\ \%$. El recorte simétrico genera solo **armónicos impares**.

> ⚠️ **THD en las hojas de datos de audio.** El libro define la THD como razón de **potencias**. En las especificaciones de equipos de audio se suele dar como razón de **amplitudes rms**, que es la **raíz cuadrada** de la definición del libro:
>
> $$\mathrm{THD}_{\text{amplitud}} = \frac{\sqrt{c_2^2 + c_3^2 + \cdots}}{c_1} = \sqrt{\mathrm{THD}_{\text{potencia}}}$$
>
> Por ejemplo, el 1 % del Ejemplo 4 equivale a 10 % en amplitud, y el 2,4 % del recorte a ≈ 15 %. Antes de comparar cifras, verifica qué definición se usa.

---

← [Anterior: Respuesta de sistemas LTI a entradas periódicas](C06-4-Respuesta-LTI-a-entradas-periodicas) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Formulario y autoevaluación →](C06-6-Formulario-y-autoevaluacion)
