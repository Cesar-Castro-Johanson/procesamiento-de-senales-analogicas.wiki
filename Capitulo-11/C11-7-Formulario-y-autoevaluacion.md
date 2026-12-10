# Cap. 11 · 7. Formulario y autoevaluación

← [Anterior: Combinaciones de sistemas](C11-6-Combinaciones-de-sistemas) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Capítulo 12 →](C12-Indice)

## Formulario del Capítulo 11

### Definición, ROC y polos

| Concepto | Fórmula |
|---|---|
| Transformada de Laplace | $\hat F(s) = \int_{0^-}^{\infty}f(t)e^{-st}dt$, con $s = \sigma + j\omega$ |
| Función de transferencia | $e^{st} \rightarrow \hat H(s)e^{st}$; $\;\hat H(s) \leftrightarrow h(t)$ |
| Relación con Fourier | $H(\omega) = \hat H(j\omega)$ si la ROC incluye el eje $j\omega$ |
| ROC | semiplano a la derecha del polo más a la derecha |
| Estabilidad BIBO | todos los polos de $\hat H(s)$ en el LHP ($\sigma < 0$) |

### Pares básicos

| $f(t)$ | $\hat F(s)$ | $f(t)$ | $\hat F(s)$ |
|---|---|---|---|
| $\delta(t)$ | $1$ | $u(t)$ | $\frac1s$ |
| $e^{pt}u(t)$ | $\frac{1}{s - p}$ | $t^nu(t)$ | $\frac{n!}{s^{n+1}}$ |
| $t^ne^{pt}u(t)$ | $\frac{n!}{(s - p)^{n+1}}$ | $\delta'(t)$ | $s$ |
| $\cos(\omega_o t)u(t)$ | $\frac{s}{s^2 + \omega_o^2}$ | $\sin(\omega_o t)u(t)$ | $\frac{\omega_o}{s^2 + \omega_o^2}$ |
| $e^{-\alpha t}\cos(\omega_d t)u(t)$ | $\frac{s + \alpha}{(s + \alpha)^2 + \omega_d^2}$ | $e^{-\alpha t}\sin(\omega_d t)u(t)$ | $\frac{\omega_d}{(s + \alpha)^2 + \omega_d^2}$ |

### Propiedades clave

| Propiedad | Fórmula |
|---|---|
| Retardo ($f$ causal) | $f(t - t_o) \leftrightarrow \hat F(s)e^{-st_o}$ |
| Desplazamiento en $s$ | $f(t)e^{s_ot} \rightarrow \hat F(s - s_o)$ |
| Derivada | $f' \rightarrow s\hat F - f(0^-)$; $\;f'' \rightarrow s^2\hat F - sf(0^-) - f'(0^-)$ |
| Integral | $\int_{0^-}^{t}f\,d\tau \rightarrow \hat F(s)/s$ |
| Convolución (causales) | $h \ast f \leftrightarrow \hat H(s)\hat F(s)$ |
| Valor final | $f(\infty) = \lim_{s \to 0}s\hat F(s)$ (polos de $s\hat F$ en el LHP) |
| Valor inicial | $f(0^+) = \lim_{s \to \infty}s\hat F(s)$ |

### Fracciones parciales

| Caso | Regla |
|---|---|
| Polo simple | $K_i = (s - p_i)\hat F(s)\big\rvert_{s = p_i}$ (cover-up) |
| Polo repetido | cover-up para la potencia mayor; el resto evaluando en valores de $s$ |
| Polos complejos | coeficientes conjugados, o completar el cuadrado y usar los pares con $e^{-\alpha t}$ |
| Función impropia | dividir primero: la parte polinómica da $\delta(t)$, $\delta'(t)$… |

### Circuitos y respuesta general

| Concepto | Fórmula |
|---|---|
| Impedancias | $R$, $\;sL$, $\;\frac{1}{sC}$ |
| Inductor con $i(0^-)$ | $sL$ en serie con fuente de voltaje $Li(0^-)$ |
| Capacitor con $v(0^-)$ | $\frac{1}{sC}$ en paralelo con fuente de corriente $Cv(0^-)$ |
| EDO | $P(s)\hat Y = B(s)\hat F$ ↔ $y^{(n)} + a_1y^{(n-1)} + \cdots = b_0f^{(m)} + \cdots$ |
| Respuesta total | entrada cero (modos $t^ke^{p_it}$) + estado cero ($h \ast f$) |
| Asintóticamente estable | todos los polos característicos en el LHP |
| Marginalmente estable | polos simples en el eje $j\omega$ y ninguno en el RHP |

### Combinaciones

| Conexión | Función de transferencia |
|---|---|
| Cascada | $\hat H = \hat H_1\hat H_2\cdots\hat H_k$ |
| Paralelo | $\hat H = \hat H_1 + \hat H_2 + \cdots + \hat H_k$ |
| Realimentación | $\hat H = \frac{\hat H_1}{1 - \hat H_1\hat H_2}$ |

## Glosario (español – inglés)

| Español | English |
|---|---|
| Transformada de Laplace | Laplace transform |
| Función de transferencia | transfer function |
| Plano s | s-plane |
| Región de convergencia | region of convergence (ROC) |
| Polo / cero | pole / zero |
| Semiplano izquierdo / derecho | left / right half-plane (LHP / RHP) |
| Función racional propia | proper rational function |
| Fracciones parciales | partial fraction expansion (PFE) |
| Método de tapar | cover-up method |
| Multiplicidad | multiplicity |
| Impedancia en el dominio s | s-domain impedance |
| Polinomio característico | characteristic polynomial |
| Modo característico | characteristic mode |
| Respuesta de entrada cero | zero-input response |
| Estabilidad asintótica | asymptotic stability |
| Estabilidad marginal | marginal stability |
| Fuente de valor inicial | initial-value source |
| Cascada / paralelo | cascade / parallel |
| Realimentación | feedback |
| Teorema del valor final | final value theorem |

## Autoevaluación

Intenta resolver cada pregunta **antes** de abrir la respuesta.

### Transformada, ROC y polos

**1.** Calcula la transformada de $e^{-4t}u(t)$ y su ROC.

<details>
<summary>Ver respuesta</summary>

$\frac{1}{s + 4}$, con ROC $\sigma > -4$ y un polo en $s = -4$.
</details>

**2.** ¿Cuál es la transformada de $(3 + 2e^{-t})u(t)$? ¿Dónde están sus polos?

<details>
<summary>Ver respuesta</summary>

$\frac{3}{s} + \frac{2}{s + 1}$. Polos en $0$ y $-1$; ROC $\sigma > 0$.
</details>

**3.** ¿Es BIBO estable el sistema con $\hat H(s) = \dfrac{s + 1}{(s + 2)(s - 3)}$?

<details>
<summary>Ver respuesta</summary>

No: tiene un polo en $s = 3$, en el semiplano derecho.
</details>

**4.** $\hat H(s) = \dfrac{4}{s^2 + 2s + 10}$. ¿Dónde están sus polos y qué modo producen?

<details>
<summary>Ver respuesta</summary>

$s^2 + 2s + 10 = (s + 1)^2 + 9$, así que los polos están en $-1 \pm j3$ (LHP, estable). El modo es una oscilación amortiguada, $e^{-t}\sin(3t)$.
</details>

### Propiedades

**5.** Calcula la transformada de $(t - 3)u(t - 3)$.

<details>
<summary>Ver respuesta</summary>

Retardo de la rampa $t\,u(t) \leftrightarrow \frac{1}{s^2}$: $\;\frac{e^{-3s}}{s^2}$.
</details>

**6.** Calcula la transformada de $e^{-2t}\cos(4t)u(t)$.

<details>
<summary>Ver respuesta</summary>

$\frac{s + 2}{(s + 2)^2 + 16}$ (desplazamiento en frecuencia de $\frac{s}{s^2 + 16}$).
</details>

**7.** $\hat F(s) = \dfrac{10}{s(s + 5)}$. ¿Cuánto valen $f(0^+)$ y $f(\infty)$?

<details>
<summary>Ver respuesta</summary>

$f(0^+) = \lim_{s \to \infty}\frac{10}{s + 5} = 0$ y $f(\infty) = \lim_{s \to 0}\frac{10}{s + 5} = 2$. En efecto, $f = 2(1 - e^{-5t})u(t)$.
</details>

**8.** $f(t) = 2e^{-5t}$ (para todo $t$). Usa la propiedad de la derivada para transformar $f'(t)$.

<details>
<summary>Ver respuesta</summary>

$f(0^-) = 2$, así que $f' \rightarrow s\cdot\frac{2}{s + 5} - 2 = \frac{-10}{s + 5}$, que coincide con transformar $-10e^{-5t}$ ✔.
</details>

### Transformada inversa

**9.** Encuentra la inversa de $\dfrac{6}{(s + 1)(s + 4)}$.

<details>
<summary>Ver respuesta</summary>

Cover-up: $\frac{6}{3} = 2$ en $s = -1$ y $\frac{6}{-3} = -2$ en $s = -4$. Entonces $f = 2(e^{-t} - e^{-4t})u(t)$.
</details>

**10.** Encuentra la inversa de $\dfrac{s + 1}{(s + 3)^2}$.

<details>
<summary>Ver respuesta</summary>

$\frac{(s + 3) - 2}{(s + 3)^2} = \frac{1}{s + 3} - \frac{2}{(s + 3)^2}$, así que $f = (1 - 2t)e^{-3t}u(t)$.
</details>

**11.** Encuentra la inversa de $\dfrac{5}{s^2 + 4s + 29}$.

<details>
<summary>Ver respuesta</summary>

$s^2 + 4s + 29 = (s + 2)^2 + 25$, así que $\frac{5}{(s + 2)^2 + 5^2} \leftrightarrow e^{-2t}\sin(5t)u(t)$.
</details>

**12.** Encuentra la inversa de $\dfrac{s + 2}{s + 1}$.

<details>
<summary>Ver respuesta</summary>

Es impropia: $\frac{s + 2}{s + 1} = 1 + \frac{1}{s + 1}$, así que $f = \delta(t) + e^{-t}u(t)$.
</details>

### Circuitos en el dominio s

**13.** ¿Cuáles son las impedancias en $s$ de un inductor de 0,5 H y de un capacitor de 0,1 F?

<details>
<summary>Ver respuesta</summary>

$0{,}5s$ Ω y $\frac{1}{0{,}1s} = \frac{10}{s}$ Ω.
</details>

**14.** Una fuente $f(t)$ alimenta un inductor de 2 H en serie con un resistor de 4 Ω; la salida es el voltaje del resistor. Encuentra $\hat H(s)$ y la respuesta al escalón.

<details>
<summary>Ver respuesta</summary>

$\hat H = \frac{4}{4 + 2s} = \frac{2}{s + 2}$. Con $\hat F = 1/s$: $\frac{2}{s(s + 2)} = \frac1s - \frac{1}{s + 2}$, así que $y = (1 - e^{-2t})u(t)$.
</details>

**15.** Un capacitor de 1 F con $v(0^-) = 5$ V se descarga a través de 1 Ω. Encuentra $v(t)$ con el equivalente en $s$.

<details>
<summary>Ver respuesta</summary>

Fuente de corriente $Cv(0^-) = 5$ A en paralelo con $\frac1s$ y con 1 Ω: $\hat V = \frac{5}{s + 1}$, así que $v(t) = 5e^{-t}$ V.
</details>

### Respuesta general y estabilidad

**16.** Resuelve $y'' + 3y' + 2y = 0$ con $y(0) = 0$ y $y'(0) = 1$.

<details>
<summary>Ver respuesta</summary>

Modos $e^{-t}$ y $e^{-2t}$. Con $A + B = 0$ y $-A - 2B = 1$: $A = 1$, $B = -1$. Entonces $y = e^{-t} - e^{-2t}$.
</details>

**17.** Clasifica según su estabilidad $\frac{1}{s^2 + 9}$ y $\frac{1}{(s^2 + 9)^2}$.

<details>
<summary>Ver respuesta</summary>

El primero tiene polos simples en $\pm j3$: es marginalmente estable (un oscilador, $\cos 3t$). El segundo tiene polos dobles en $\pm j3$, con modos como $t\cos(3t)$, que crecen: es inestable.
</details>

**18.** ¿Puede un sistema ser BIBO estable pero no asintóticamente estable?

<details>
<summary>Ver respuesta</summary>

Sí, si un polo característico en el RHP se cancela con un cero de $B(s)$. Desaparece de $\hat H(s)$, pero una condición inicial puede excitar ese modo creciente.
</details>

### Combinaciones de sistemas

**19.** Se conectan en cascada $\frac{1}{s + 1}$ y $\frac{3}{s + 3}$ (sin efecto de carga). ¿Cuál es $h(t)$?

<details>
<summary>Ver respuesta</summary>

$\hat H = \frac{3}{(s + 1)(s + 3)} = \frac{1{,}5}{s + 1} - \frac{1{,}5}{s + 3}$, así que $h = 1{,}5(e^{-t} - e^{-3t})u(t)$.
</details>

**20.** Con $\hat H_1 = \frac{3}{s + 2}$ y realimentación $\hat H_2 = A$, ¿para qué valores de $A$ es estable el sistema?

<details>
<summary>Ver respuesta</summary>

$\hat H = \frac{3}{s + 2 - 3A}$, con polo en $3A - 2$. Es estable si $A < \frac23$.
</details>

---

← [Anterior: Combinaciones de sistemas](C11-6-Combinaciones-de-sistemas) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Capítulo 12 →](C12-Indice)
