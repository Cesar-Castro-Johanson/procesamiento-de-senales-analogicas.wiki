# Cap. 1 · 4. Números complejos

← [Anterior: Elementos ideales](C01-3-Elementos-ideales-de-circuito) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Formulario y glosario →](C01-5-Formulario-y-glosario)

El análisis de circuitos resistivos en DC usa solo números reales. En cambio, calcular la respuesta de circuitos con capacitores e inductores a señales variables en el tiempo (AC) exige resolver ecuaciones diferenciales, y los **números complejos** las simplifican enormemente. Los usaremos desde el Capítulo 3, y son la base de Fourier y Laplace más adelante. Conviene dominarlos **antes** de seguir.

> En electrónica la unidad imaginaria se escribe $j$ (para no confundirla con la corriente $i$):
>
> $$j = \sqrt{-1}, \qquad j^2 = -1, \qquad \frac{1}{j} = -j$$

## Tres formas de escribir un número complejo

| Forma | Expresión | Útil para |
|---|---|---|
| **Rectangular** | $z = a + jb$ | Sumar y restar |
| **Polar** | $z = r\angle\theta$ | Multiplicar y dividir |
| **Exponencial** | $z = r\,e^{j\theta}$ | Multiplicar, dividir, derivar e integrar |

Aquí $a$ es la **parte real**, $b$ la **parte imaginaria**, $r$ el **módulo** (magnitud) y $\theta$ el **ángulo** (argumento).

![Forma rectangular y polar de un número complejo](Capitulo-01/images/fig16_forma_rectangular_polar.svg)

### Conversiones

$$r = \sqrt{a^2 + b^2}, \qquad \theta = \arctan\frac{b}{a} \;\;(\text{ajustado al cuadrante})$$

$$a = r\cos\theta, \qquad b = r\sin\theta$$

> **Cuidado con el cuadrante.** La calculadora devuelve $\arctan(b/a)$ solo entre $-90^\circ$ y $90^\circ$. Dibuja siempre el número en el plano complejo: si $a < 0$, hay que sumar o restar $180^\circ$ al resultado (en la figura, $B = -2 + j2$ tiene $\theta = 135^\circ$, no $-45^\circ$).

> **Ejemplo 1.** Convierte a forma polar y exponencial: $A = 4 + j3$ y $B = -2 + j2$. Convierte también $10\angle 60^\circ$ a forma rectangular.
>
> - $|A| = \sqrt{16 + 9} = 5$, $\theta_A = \arctan(3/4) = 36{,}87^\circ$ → $A = 5\angle 36{,}87^\circ = 5\,e^{j\,0{,}6435}$
> - $|B| = \sqrt{4 + 4} = 2\sqrt2 \approx 2{,}83$, $\theta_B = 135^\circ$ → $B = 2\sqrt2\,e^{j\,3\pi/4}$
> - $10\angle 60^\circ = 10\cos 60^\circ + j\,10\sin 60^\circ = 5 + j\,8{,}66$

## Operaciones

**Suma y resta** (forma rectangular, se opera parte real con parte real y parte imaginaria con parte imaginaria):

$$(a_1 + jb_1) \pm (a_2 + jb_2) = (a_1 \pm a_2) + j(b_1 \pm b_2)$$

**Multiplicación y división** (forma exponencial o polar):

$$r_1 e^{j\theta_1}\cdot r_2 e^{j\theta_2} = r_1 r_2\, e^{j(\theta_1+\theta_2)}, \qquad \frac{r_1 e^{j\theta_1}}{r_2 e^{j\theta_2}} = \frac{r_1}{r_2}\, e^{j(\theta_1-\theta_2)}$$

**Conjugado:** si $z = a + jb$, entonces $z^* = a - jb$, y se cumple $z\,z^* = a^2 + b^2 = |z|^2$.

> **Ejemplo 2.** Con $A = 4 + j3$ y $B = -2 + j2$ calcula $|A+B|$, $|A-B|$, $AB$ y $A/B$.
>
> - $A + B = 2 + j5$ → $|A+B| = \sqrt{4+25} = \sqrt{29} \approx 5{,}39$
> - $A - B = 6 + j1$ → $|A-B| = \sqrt{36+1} = \sqrt{37} \approx 6{,}08$
> - **Producto** en forma exponencial: módulo $5 \times 2\sqrt2 = 14{,}14$, ángulo $36{,}87^\circ + 135^\circ = 171{,}87^\circ$. En forma rectangular: $AB = -14 + j2$.
>   Comprobación directa: $(4+j3)(-2+j2) = -8 + j8 - j6 + j^2 6 = -14 + j2$ ✔
> - **Cociente**: módulo $5 / 2\sqrt2 = 1{,}768$, ángulo $36{,}87^\circ - 135^\circ = -98{,}13^\circ$. En forma rectangular: $A/B = -0{,}25 - j1{,}75$.
>   Comprobación (multiplicando arriba y abajo por el conjugado de $B$): $\dfrac{(4+j3)(-2-j2)}{(-2+j2)(-2-j2)} = \dfrac{-2 - j14}{8} = -0{,}25 - j1{,}75$ ✔

## Fórmula de Euler

$$e^{j\theta} = \cos\theta + j\sin\theta$$

![Fórmula de Euler en el círculo unitario](Capitulo-01/images/fig17_euler.svg)

$e^{j\theta}$ es un número complejo de **módulo 1** que se ubica sobre el círculo unitario a un ángulo $\theta$ del eje real. Valores que conviene recordar:

| $\theta$ | $e^{j\theta}$ | Valor |
|---|---|---|
| $0$ | $e^{j0}$ | $1$ |
| $\pi/2$ | $e^{j\pi/2}$ | $j$ |
| $\pi$ | $e^{j\pi}$ | $-1$ |
| $-\pi/2$ | $e^{-j\pi/2}$ | $-j$ |
| $2\pi$ | $e^{j2\pi}$ | $1$ |

De la fórmula de Euler se obtienen las expresiones del seno y del coseno con exponenciales:

$$\cos\theta = \frac{e^{j\theta} + e^{-j\theta}}{2}, \qquad \sin\theta = \frac{e^{j\theta} - e^{-j\theta}}{2j}$$

### Relación con las señales sinusoidales

$$\cos(\omega t) = \operatorname{Re}\{e^{j\omega t}\}$$

El número $e^{j\omega t}$ **gira** en el plano complejo con velocidad angular $\omega$ (rad/s) mientras $t$ aumenta; su parte real es precisamente el coseno. Esta es la idea que usaremos para resolver circuitos AC.

![Rotación de e^{j pi t/3} y espiral amortiguada](Capitulo-01/images/fig18_rotacion_espiral.svg)

- Izquierda: $f(t) = e^{j\pi t/3}$ avanza $60^\circ$ cada segundo y completa una vuelta en $t = 6$ s. Su módulo es siempre 1.
- Derecha: $g(t) = e^{(-0{,}1 + j\pi/3)t}$ también gira $60^\circ$ por segundo, pero su módulo decrece como $e^{-0{,}1t}$, por lo que describe una **espiral hacia el origen**. Una parte real negativa en el exponente significa **decaimiento**.

> **Ejemplo 3.**
>
> - $e^{j\pi} + 1 = -1 + 1 = 0$
> - $\left(2e^{j\pi/6}\right)\left(3e^{j\pi/3}\right) = 6\,e^{j\pi/2} = 6j$
> - Expresa $1 - j1$ en forma exponencial: $|z| = \sqrt2$, $\theta = -\pi/4$ → $z = \sqrt2\,e^{-j\pi/4}$

## Propiedades útiles

Para números complejos $C$, $C_1$ y $C_2$:

- $C\,C^* = |C|^2$
- $(C_1 C_2)^* = C_1^*\,C_2^*$
- $|C_1 C_2| = |C_1|\,|C_2|$
- $\left|\dfrac{1}{C}\right| = \dfrac{1}{|C|}$ y $\left|\dfrac{C_1}{C_2}\right| = \dfrac{|C_1|}{|C_2|}$
- **Desigualdad triangular:** $|C_1 + C_2| \le |C_1| + |C_2|$

![Desigualdad triangular en el plano complejo](Capitulo-01/images/fig19_desigualdad_triangular.svg)

*Al sumar vectores punta con cola, el vector suma es un lado del triángulo y no puede ser más largo que la suma de los otros dos.*

> Para repasar con más detalle, el libro incluye el Apéndice A (números complejos, funciones y variables complejas). Lo ideal es resolver los ejercicios de números complejos del final del capítulo antes de pasar a los Capítulos 3 y 4.

---

← [Anterior: Elementos ideales](C01-3-Elementos-ideales-de-circuito) | [Índice del Cap. 1](C01-Indice) | [Siguiente: Formulario y glosario →](C01-5-Formulario-y-glosario)
