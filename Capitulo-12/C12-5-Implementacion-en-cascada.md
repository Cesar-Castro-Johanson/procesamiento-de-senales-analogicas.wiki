# Cap. 12 · 5. Implementación en cascada y en paralelo

← [Anterior: Filtros Butterworth](C12-4-Filtros-Butterworth) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Otros filtros y transformaciones →](C12-6-Otros-filtros-y-transformaciones)

---

## 5.1 Forma en cascada del Butterworth

Cada par de polos conjugados $\Omega\angle\pm\theta_m$, con $\theta_m = 90^\circ(1+m/n)$, aporta un factor de 2º orden:

$$\frac{\Omega^2}{(s-\Omega\angle\theta_m)(s-\Omega\angle{-\theta_m})} = \frac{\Omega^2}{s^2 + 2\Omega\sin\left(\frac{\pi m}{2n}\right)s + \Omega^2}.$$

Por lo tanto, con ganancia de continua unitaria:

$$n\ \text{par:}\quad \hat H(s) = \prod_{m=1,\ \text{impar}}^{n-1}\frac{\Omega^2}{s^2 + 2\Omega\sin\left(\frac{\pi m}{2n}\right)s + \Omega^2},$$

$$n\ \text{impar:}\quad \hat H(s) = \frac{\Omega}{s+\Omega}\prod_{m=1,\ \text{impar}}^{n-2}\frac{\Omega^2}{s^2 + 2\Omega\sin\left(\frac{\pi m}{2n}\right)s + \Omega^2}.$$

Todas las secciones de 2º orden son **subamortiguadas** y tienen los mismos parámetros de forma:

$$\omega_o = \Omega,\qquad \alpha = \Omega\sin\left(\frac{\pi m}{2n}\right) < \omega_o,\qquad Q = \frac{1}{2\sin\left(\frac{\pi m}{2n}\right)} > \frac12.$$

![Cascada y paralelo](Capitulo-12/images/fig15_cascada_paralelo.svg)

*Figura 1. (a) Cascada: las funciones de transferencia se multiplican. (b) Paralelo: se suman.*

## 5.2 Por qué funciona la cascada

![Cascada de quinto orden](Capitulo-12/images/fig16_cascada_quinto_orden.svg)

*Figura 2. Butterworth de 5º orden normalizado ($\Omega = 1$). (a) Amplitud de cada sección. (b) Amplitud del producto. (c) Fase del producto.*

Ninguna sección se parece al ideal por separado.

- La de $Q = 1{,}618$ tiene un **pico** de ≈ 1,70 (+4,6 dB) cerca de $\omega = 0{,}9$.
- La de $Q = 0{,}618$ y la de 1er orden **caen** demasiado pronto.

En el producto, el pico de una compensa la caída de las otras. El resultado es una banda de paso **plana hasta casi $\Omega$** y una caída rápida después. La fase (Figura 2c) es razonablemente lineal hasta el corte; los saltos de $2\pi$ son solo el "envolvimiento" del ángulo.

El par de polos más cercano al eje $j\omega$ produce el pico de la sección de $Q$ más alto. El par más alejado produce la sección de $Q$ más bajo, que es la de respuesta más angosta.

> **Consejo práctico.** En la cascada, conviene poner primero las secciones de $Q$ bajo y al final la de $Q$ alto. Así la señal no se amplifica en el pico (≈ +4,6 dB en este caso) antes de ser atenuada, y se reduce el riesgo de saturar un op-amp intermedio.

## 5.3 Linealidad de fase: el retardo de grupo

![Retardo de grupo de filtros Butterworth](Capitulo-12/images/fig17_retardo_grupo.svg)

*Figura 3. Retardo de grupo $\tau_g = -d\angle H/d\omega$ de Butterworth de orden 2, 4 y 8, normalizado por $1/\Omega$.*

Si la fase fuera perfectamente lineal, $\tau_g$ sería constante. En la Figura 3 se ve lo siguiente.

- En baja frecuencia, $\tau_g \approx 1{,}41/\Omega$, $2{,}61/\Omega$ y $5{,}13/\Omega$ para $n = 2, 4, 8$. **Más orden implica más retardo.**
- Cerca del corte, $\tau_g$ tiene un **pico**: ≈ $1{,}71/\Omega$, $3{,}91/\Omega$ y $9{,}30/\Omega$, respectivamente. Las componentes cercanas al corte llegan más tarde.
- Al subir el orden mejora la amplitud, pero la fase se vuelve **menos** uniforme cerca del corte. Es el compromiso entre los criterios 2 y 3 de la [Página 1](C12-1-Filtros-ideales).

## 5.4 Diseño completo con Sallen-Key

Para diseñar una sección Sallen-Key elegimos **ganancia unitaria** ($R_1 = 0$, $R_2 = \infty$) y **resistencias iguales** $R_3 = R_4 = R$. Las fórmulas de la [Página 2](C12-2-Filtros-de-primer-y-segundo-orden) se simplifican a

$$\alpha = \frac{1}{RC_1}, \qquad \omega_o = \frac{1}{R\sqrt{C_1C_2}}.$$

Despejando:

$$C_1 = \frac{2Q}{R\,\omega_o}, \qquad C_2 = \frac{1}{2Q\,R\,\omega_o}, \qquad \frac{C_1}{C_2} = 4Q^2.$$

La relación $C_1/C_2 = 4Q^2$ crece rápido con $Q$. Por ejemplo, $Q = 2{,}563$ da $C_1/C_2 \approx 26$. Para $Q$ muy altos se prefieren otras topologías o ganancia $K>1$.

> **Ejemplo 1 (pasabajos de 3er orden a 2 kHz).** Diseñemos un Butterworth de orden 3 con $f_c = 2$ kHz, ganancia de continua 1 y $R = 10$ kΩ en todas las etapas.
>
> - $\Omega = 2\pi\cdot 2000 \approx 12\,566$ rad/s. Según la tabla de la página anterior, el 3er orden tiene una sección de 1er orden y una de 2º orden con $Q = 1$:
>
> $$\hat H(s) = \frac{\Omega}{s+\Omega}\cdot\frac{\Omega^2}{s^2+\Omega s+\Omega^2}.$$
>
> - **Etapa de 1er orden** (Figura 2 de la Página 2, con seguidor): $C = \dfrac{1}{R\Omega} = \dfrac{1}{10^4\cdot 12\,566} \approx 7{,}96$ nF.
> - **Etapa Sallen-Key** con $Q = 1$:
>
> $$C_1 = \frac{2}{10^4\cdot 12\,566} \approx 15{,}9\ \text{nF},\qquad C_2 = \frac{1}{2\cdot 10^4\cdot 12\,566}\approx 3{,}98\ \text{nF}.$$
>
> - **Con valores comerciales** de la serie E12 (15 nF, 3,9 nF y 8,2 nF):
>     - Sallen-Key: $\omega_o = 1/(10^4\sqrt{15\cdot 3{,}9}\times10^{-9}) \approx 13\,074$ rad/s, es decir, $f_o \approx 2081$ Hz, y $Q = \omega_o R C_1/2 \approx 0{,}981$.
>     - 1er orden: $f_c \approx 1941$ Hz.
>     - El corte de 3 dB del conjunto queda en **≈ 2003 Hz**, a 0,15 % del objetivo (Figura 4).

![Diseño de tercer orden con valores exactos y comerciales](Capitulo-12/images/fig18_diseno_tercer_orden.svg)

*Figura 4. Respuesta del Ejemplo 1 con capacitores exactos y con valores comerciales. Las curvas prácticamente se superponen.*

## 5.5 Forma en paralelo

En lugar de multiplicar, podemos **expandir en fracciones parciales** ([Cap. 11](C11-3-Transformada-inversa-y-fracciones-parciales)) y sumar las salidas de secciones conectadas en paralelo. Para el Butterworth de 3er orden con cualquier $\Omega$:

$$\frac{\Omega}{s+\Omega}\cdot\frac{\Omega^2}{s^2+\Omega s+\Omega^2} = \frac{\Omega}{s+\Omega} \;+\; \frac{-\Omega s}{s^2+\Omega s+\Omega^2}.$$

Se verifica sumando: $\Omega(s^2+\Omega s+\Omega^2) - \Omega s(s+\Omega) = \Omega^3$.

El filtro resulta de sumar un **pasabajos** de 1er orden y un **pasabanda** de 2º orden con ganancia negativa. Es igual de válido, pero en la práctica se usa menos que la cascada. La cascada permite ajustar cada sección por separado y es menos sensible a las tolerancias.

> **Conexión con acústica/audio.** Con el Ejemplo 1 se arma un filtro antialiasing sencillo o el pasabajos de un subwoofer. En ese caso conviene elegir $C$ de film (poliéster o polipropileno) y no cerámicos X7R, porque estos últimos cambian su capacidad con la tensión y generan distorsión audible. Para mover el corte basta escalar los capacitores: dividirlos todos por 2 duplica $f_c$ sin cambiar los $Q$.

---

← [Anterior: Filtros Butterworth](C12-4-Filtros-Butterworth) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Otros filtros y transformaciones →](C12-6-Otros-filtros-y-transformaciones)
