# Cap. 1 · 4. Números complejos

← [Anterior: Elementos ideales](C01-3-Elementos-ideales-de-circuito) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Formulario y autoevaluación →](C01-5-Formulario-y-autoevaluacion)

## ¿Para qué sirven en circuitos?

Los circuitos resistivos en DC (Capítulo 2) solo necesitan números reales. En cambio, la respuesta de circuitos con capacitores e inductores exige resolver **ecuaciones diferenciales**, y los números complejos las simplifican muchísimo:

- **Capítulo 3:** circuitos RC y RL de primer orden con entradas sinusoidales.
- **Capítulo 4 en adelante:** análisis de circuitos AC con aritmética compleja (fasores).
- **Más adelante:** series y transformadas de Fourier y transformada de Laplace.

Conviene dominar este tema **antes** de llegar a los Capítulos 3 y 4. El libro incluye un repaso completo en el Apéndice A.

> En electrónica la unidad imaginaria se escribe $j$ para no confundirla con la corriente $i$:
>
> $$j = \sqrt{-1}, \qquad j^2 = -1, \qquad \frac{1}{j} = -j$$

## Tres formas del mismo número

| Forma | Expresión | Más cómoda para |
|---|---|---|
| **Rectangular** | $z = a + jb$ | Sumar y restar |
| **Polar** | $z = r\angle\theta$ | Multiplicar y dividir (en papel) |
| **Exponencial** | $z = r\,e^{j\theta}$ | Multiplicar, dividir, derivar, integrar |

$a$ es la **parte real**, $b$ la **parte imaginaria**, $r = |z|$ el **módulo** y $\theta$ el **ángulo** (argumento).

![Forma rectangular y polar; cuidado con el cuadrante](Capitulo-01/images/fig24_rectangular_polar.svg)

### Conversiones

$$r = \sqrt{a^2 + b^2}, \qquad \theta = \arctan\frac{b}{a} \;\;(\text{corregido según el cuadrante})$$

$$a = r\cos\theta, \qquad b = r\sin\theta$$

> **Cuidado con el cuadrante.** La calculadora devuelve $\arctan(b/a)$ solo entre $-90^\circ$ y $90^\circ$. Si $a < 0$, el número está en el 2.º o 3.er cuadrante y hay que sumar o restar $180^\circ$. Dibuja siempre el número antes de dar el ángulo. Muchas calculadoras y lenguajes tienen la función `atan2(b, a)`, que ya resuelve esto.

> **Ejemplo 1 (conversiones).**
>
> - $A = 4 + j3$: $\;|A| = \sqrt{16 + 9} = 5$, $\;\theta = \arctan(3/4) = 36{,}87^\circ$ → $A = 5\angle 36{,}87^\circ = 5\,e^{j0{,}6435}$.
> - $B = -2 + j2$: $\;|B| = \sqrt{8} = 2\sqrt2 \approx 2{,}83$. Está en el 2.º cuadrante, así que $\theta = 180^\circ - 45^\circ = 135^\circ$ → $B = 2\sqrt2\,e^{j3\pi/4}$.
> - $10\angle 60^\circ = 10\cos 60^\circ + j\,10\sin 60^\circ = 5 + j8{,}66$.

## Operaciones

**Suma y resta:** en forma rectangular, parte real con parte real y parte imaginaria con parte imaginaria.

$$(a_1 + jb_1) \pm (a_2 + jb_2) = (a_1 \pm a_2) + j(b_1 \pm b_2)$$

**Multiplicación y división:** en forma exponencial o polar.

$$r_1 e^{j\theta_1} \cdot r_2 e^{j\theta_2} = r_1 r_2\, e^{j(\theta_1 + \theta_2)} \qquad\qquad \frac{r_1 e^{j\theta_1}}{r_2 e^{j\theta_2}} = \frac{r_1}{r_2}\, e^{j(\theta_1 - \theta_2)}$$

![Multiplicar es escalar y rotar](Capitulo-01/images/fig25_multiplicacion.svg)

Multiplicar por un complejo **escala** (por su módulo) y **rota** (por su ángulo). En particular, multiplicar por $j = 1\angle 90^\circ$ rota $90^\circ$ sin cambiar el tamaño: $j(3 + j) = -1 + j3$.

**Conjugado:** si $z = a + jb = r\,e^{j\theta}$, entonces $z^{\ast} = a - jb = r\,e^{-j\theta}$, y además

$$z\,z^{\ast} = a^2 + b^2 = |z|^2$$

El conjugado sirve para dividir en forma rectangular: se multiplican numerador y denominador por el conjugado del denominador, y el denominador queda real.

> **Ejemplo 2 (operaciones con $A = 4 + j3$ y $B = -2 + j2$).**
>
> - $A + B = 2 + j5$, $\;|A + B| = \sqrt{29} \approx 5{,}39$.
> - $A - B = 6 + j1$, $\;|A - B| = \sqrt{37} \approx 6{,}08$.
> - **Producto en forma exponencial:** módulo $5 \times 2\sqrt2 \approx 14{,}14$, ángulo $36{,}87^\circ + 135^\circ = 171{,}87^\circ$.
>   **En forma rectangular:** $(4 + j3)(-2 + j2) = -8 + j8 - j6 + j^2 6 = -14 + j2$ ✔.
> - **Cociente en forma exponencial:** módulo $5/(2\sqrt2) \approx 1{,}77$, ángulo $36{,}87^\circ - 135^\circ = -98{,}13^\circ$.
>   **Con el conjugado:** $\dfrac{(4 + j3)(-2 - j2)}{(-2 + j2)(-2 - j2)} = \dfrac{-2 - j14}{8} = -0{,}25 - j1{,}75$ ✔.

## Fórmula de Euler

$$e^{j\theta} = \cos\theta + j\sin\theta$$

![Fórmula de Euler en el círculo unitario](Capitulo-01/images/fig26_euler.svg)

$e^{j\theta}$ es un complejo de **módulo 1** sobre el círculo unitario, a un ángulo $\theta$ del eje real. Por eso $r\,e^{j\theta}$ es lo mismo que $r\angle\theta$.

| $\theta$ | $0$ | $\pi/2$ | $\pi$ | $-\pi/2$ | $2\pi$ |
|---|---|---|---|---|---|
| $e^{j\theta}$ | $1$ | $j$ | $-1$ | $-j$ | $1$ |

De la fórmula de Euler se obtienen el coseno y el seno como combinaciones de exponenciales:

$$\cos\theta = \frac{e^{j\theta} + e^{-j\theta}}{2}, \qquad \sin\theta = \frac{e^{j\theta} - e^{-j\theta}}{2j}$$

### La conexión con las señales sinusoidales

Si el ángulo crece con el tiempo, $\theta = \omega t$, el número $e^{j\omega t}$ **gira** sobre el círculo unitario con velocidad angular $\omega$ (en rad/s). Su proyección sobre el eje real es un coseno:

$$\cos(\omega t) = \mathrm{Re}\lbrace e^{j\omega t}\rbrace$$

![El fasor giratorio y su parte real](Capitulo-01/images/fig27_fasor_coseno.svg)

Esta es la idea central del análisis de circuitos AC: trabajar con el complejo giratorio, que es fácil de derivar y multiplicar, y al final tomar su parte real.

### Funciones complejas de variable real

![Rotación pura y espiral amortiguada](Capitulo-01/images/fig28_rotacion_espiral.svg)

- $f(t) = e^{j\pi t/3}$ avanza $60^\circ$ por segundo y su módulo es siempre 1: da una vuelta completa cada 6 s.
- $g(t) = e^{(-0{,}1 + j\pi/3)t} = e^{-0{,}1t}\,e^{j\pi t/3}$ gira igual, pero su módulo decrece como $e^{-0{,}1t}$, así que describe una **espiral hacia el origen**.

La **parte real** del exponente controla el tamaño (negativa → decae) y la **parte imaginaria** controla la rotación.

> **Ejemplo 3.**
>
> - $e^{j\pi} + 1 = -1 + 1 = 0$
> - $\left(2e^{j\pi/6}\right)\left(3e^{j\pi/3}\right) = 6\,e^{j\pi/2} = j6$
> - $1 - j1 = \sqrt2\,e^{-j\pi/4}$ (4.º cuadrante: $\theta = -45^\circ$)
> - $e^{j\pi/2 \cdot m} = j^m$: vale $1, j, -1, -j, 1, \ldots$ para $m = 0, 1, 2, 3, 4, \ldots$

## Propiedades útiles

Para complejos $C$, $C_1$ y $C_2$:

| Propiedad | Fórmula |
|---|---|
| Módulo al cuadrado | $C\,C^{\ast} = \lvert C\rvert^2$ |
| Conjugado de un producto | $(C_1 C_2)^{\ast} = C_1^{\ast}\,C_2^{\ast}$ |
| Módulo de un producto | $\lvert C_1 C_2\rvert = \lvert C_1\rvert\,\lvert C_2\rvert$ |
| Módulo de un cociente | $\left\lvert \dfrac{C_1}{C_2}\right\rvert = \dfrac{\lvert C_1\rvert}{\lvert C_2\rvert}$, en particular $\left\lvert\dfrac{1}{C}\right\rvert = \dfrac{1}{\lvert C\rvert}$ |
| Desigualdad triangular | $\lvert C_1 + C_2\rvert \le \lvert C_1\rvert + \lvert C_2\rvert$ |

![Desigualdad triangular en el plano complejo](Capitulo-01/images/fig29_desigualdad_triangular.svg)

Al sumar vectores colocándolos uno a continuación del otro, la suma es un lado del triángulo y no puede ser más larga que los otros dos lados juntos. La igualdad solo se da cuando $C_1$ y $C_2$ apuntan en la misma dirección.

---

← [Anterior: Elementos ideales](C01-3-Elementos-ideales-de-circuito) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Formulario y autoevaluación →](C01-5-Formulario-y-autoevaluacion)
