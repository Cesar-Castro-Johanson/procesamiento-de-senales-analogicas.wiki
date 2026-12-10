# Cap. 11 · 2. Propiedades de la transformada de Laplace

← [Anterior: La transformada de Laplace](C11-1-Transformada-de-Laplace) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Transformada inversa y fracciones parciales →](C11-3-Transformada-inversa-y-fracciones-parciales)

## Señales no causales: → y ↔

La integral de Laplace empieza en $0^-$, así que **ignora** la parte de $f(t)$ con $t < 0$. Una señal no causal tiene la misma transformada que su versión causal $f(t)u(t)$. Por ejemplo, $e^{t}u(t + 2)$ y $e^{t}u(t)$ tienen ambas la transformada $\frac{1}{s - 1}$.

Por eso el libro usa dos flechas:

- $f(t) \leftrightarrow \hat F(s)$ (doble): par **único**, solo para señales causales.
- $f(t) \rightarrow \hat F(s)$ (simple): "se transforma en", válido también para señales no causales.

## Tabla de propiedades

| # | Propiedad | Condición | Resultado |
|---|---|---|---|
| 1 | Escalamiento | constante $K$ | $Kf(t) \rightarrow K\hat F(s)$ |
| 2 | Suma | | $f(t) + g(t) \rightarrow \hat F(s) + \hat G(s)$ |
| 3 | Escalamiento en el tiempo | $a > 0$ | $f(at) \rightarrow \frac1a\hat F\left(\frac{s}{a}\right)$ |
| 4\* | Retardo | $f$ causal, $t_o \geq 0$ | $f(t - t_o) \leftrightarrow \hat F(s)e^{-st_o}$ |
| 5 | Desplazamiento en frecuencia | | $f(t)e^{s_o t} \rightarrow \hat F(s - s_o)$ |
| 6 | Derivada en el tiempo | $f$ derivable | $f' \rightarrow s\hat F(s) - f(0^-)$; $\;f'' \rightarrow s^2\hat F(s) - sf(0^-) - f'(0^-)$ |
| 7 | Integral en el tiempo | | $\int_{0^-}^{t}f(\tau)d\tau \rightarrow \frac{1}{s}\hat F(s)$ |
| 8 | Derivada en frecuencia | | $-t\,f(t) \rightarrow \frac{d}{ds}\hat F(s)$ |
| 9\* | Convolución en el tiempo | $h$ y $f$ causales | $h \ast f \leftrightarrow \hat H(s)\hat F(s)$ |
| 10 | Convolución en frecuencia | | $f(t)g(t) \rightarrow \frac{1}{2\pi j}\hat F(s) \ast \hat G(s)$ |
| 11 | Polos | | valores de $s$ con $\lvert\hat F(s)\rvert = \infty$ |
| 12 | ROC | | semiplano a la derecha del polo más a la derecha |
| 13\* | Relación con Fourier | $f$ causal | $F(\omega) = \hat F(j\omega)$ si y solo si la ROC incluye el eje $j\omega$ |
| 14 | Valor final | polos de $s\hat F(s)$ en el LHP | $f(\infty) = \lim_{s \to 0}s\hat F(s)$ |
| 15 | Valor inicial | si existe el límite | $f(0^+) = \lim_{s \to \infty}s\hat F(s)$ |

Las propiedades marcadas con \* valen **solo para señales causales**.

**Las dos más importantes para circuitos:**

- **Derivada (6):** derivar en el tiempo equivale a multiplicar por $s$, más términos con las **condiciones iniciales**. Para una señal causal, $f^{(n)}(t) \leftrightarrow s^n\hat F(s)$. Se demuestra integrando por partes:
  $$\int_{0^-}^{\infty}f'(t)e^{-st}dt = \left.f(t)e^{-st}\right\rvert_{0^-}^{\infty} + s\int_{0^-}^{\infty}f(t)e^{-st}dt = -f(0^-) + s\hat F(s)$$
- **Convolución (9):** la respuesta de estado cero $y = h \ast f$ se convierte en un **producto**, $\hat Y(s) = \hat H(s)\hat F(s)$, igual que con Fourier, pero válido también para sistemas inestables.

## Ejemplos

> **Ejemplo 1 (retardo).** Con $t\,u(t) \leftrightarrow \frac{1}{s^2}$, la rampa retrasada $(t - 2)u(t - 2)$ (que empieza en $t = 2$) da
>
> $$(t - 2)u(t - 2) \leftrightarrow \frac{e^{-2s}}{s^2}$$

> **Ejemplo 2 (adelanto: no se puede usar la propiedad 4).** $q(t) = (t + 2)u(t + 2)$ empieza en $t = -2$: es un **adelanto**, no un retardo. Se transforma su parte causal:
>
> $$q(t)u(t) = (t + 2)u(t) = t\,u(t) + 2u(t) \quad\Longrightarrow\quad q(t) \rightarrow \frac{1}{s^2} + \frac{2}{s}$$

> **Ejemplo 3 (desplazamiento en frecuencia).** Con $\sin(2t)u(t) \leftrightarrow \frac{2}{s^2 + 4}$, multiplicar por $e^{-3t}$ reemplaza $s$ por $s + 3$:
>
> $$e^{-3t}\sin(2t)u(t) \leftrightarrow \frac{2}{(s + 3)^2 + 4}$$
>
> Es el par 12 de la tabla con $\alpha = 3$ y $\omega_d = 2$. Los polos se mueven de $\pm j2$ a $-3 \pm j2$: el seno sostenido se vuelve amortiguado.

> **Ejemplo 4 (derivada con condición inicial).** La señal no causal $f(t) = e^{-3t}$ (para todo $t$) se transforma en $\frac{1}{s + 3}$, y $f(0^-) = 1$. Entonces
>
> $$f'(t) = -3e^{-3t} \rightarrow s\cdot\frac{1}{s + 3} - 1 = \frac{s - (s + 3)}{s + 3} = \frac{-3}{s + 3}$$
>
> Coincide con transformar directamente $-3e^{-3t}$ ✔. Sin el término $-f(0^-)$ el resultado sería incorrecto.

> **Ejemplo 5 (convolución).** $e^{-2t}u(t) \ast e^{-2t}u(t) \leftrightarrow \frac{1}{(s + 2)^2}$, así que el resultado es $t\,e^{-2t}u(t)$ (par 3), como en el [Capítulo 9](C09-6-Formulario-y-autoevaluacion). Para señales no causales esto **no** funciona: $e^{-2t} \ast e^{-2t}$ (para todo $t$) ni siquiera converge.

> **Ejemplo 6 (valores final e inicial).** $\hat F(s) = \dfrac{5}{s(s + 2)}$. Los polos de $s\hat F(s) = \frac{5}{s + 2}$ están en el LHP, así que se puede usar el teorema del valor final:
>
> $$f(\infty) = \lim_{s \to 0}\frac{5}{s + 2} = 2{,}5 \qquad f(0^+) = \lim_{s \to \infty}\frac{5}{s + 2} = 0$$
>
> Comprobación: $f(t) = 2{,}5(1 - e^{-2t})u(t)$ empieza en 0 y tiende a 2,5 ✔.
>
> ⚠️ Con $\hat F(s) = \frac{1}{s - 1}$, el límite daría $f(\infty) = 0$, pero $e^{t}$ crece sin límite: el teorema no se puede aplicar porque $s\hat F(s)$ tiene un polo en el RHP.

---

← [Anterior: La transformada de Laplace](C11-1-Transformada-de-Laplace) | [Índice del Cap. 11](C11-Indice) | [Siguiente: Transformada inversa y fracciones parciales →](C11-3-Transformada-inversa-y-fracciones-parciales)
