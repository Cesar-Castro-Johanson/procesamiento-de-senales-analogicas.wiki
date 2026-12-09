# Cap. 7 · 1. La transformada de Fourier

← [Índice del Cap. 7](C07-Indice) | [Siguiente: Pares de transformadas →](C07-2-Pares-de-transformadas)

## De señales periódicas a señales aperiódicas

En el [Capítulo 6](C06-1-Senales-periodicas-y-series-de-Fourier), las señales periódicas se escribieron como sumas de armónicos en $n\omega_o$. Pero la mayoría de las señales reales **no son periódicas**: una palabra, un aplauso, un pulso de radar, el sonido de un golpe de bombo. ¿También se pueden escribir como sumas de cosinusoides? Sí, pero ahora con un **continuo** de frecuencias, no solo con frecuencias armónicas.

### La idea: hacer crecer el periodo

Toma un tren de pulsos de ancho 1 s y haz crecer su periodo $T$. Los coeficientes de Fourier, multiplicados por $T$, caen sobre una **misma curva**, y la separación entre líneas, $\omega_o = 2\pi/T$, se hace cada vez menor:

![De la serie a la transformada](Capitulo-07/images/fig01_de_serie_a_transformada.svg)

Cuando $T \to \infty$ queda **un solo pulso** (señal aperiódica), las líneas se juntan en una curva continua y la suma de la serie se convierte en una integral:

> **Transformada de Fourier**
>
> $$F(\omega) = \int_{-\infty}^{\infty} f(t)\,e^{-j\omega t}\,dt$$
>
> **Transformada inversa de Fourier**
>
> $$f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} F(\omega)\,e^{j\omega t}\,d\omega$$

Comparación con la serie de Fourier:

| | Serie de Fourier (Cap. 6) | Transformada de Fourier (Cap. 7) |
|---|---|---|
| Señal | periódica, periodo $T$ | aperiódica (por ejemplo, de duración finita) |
| Frecuencias | discretas, $n\omega_o$ | continuas, todas las $\omega$ |
| "Peso" de cada frecuencia | coeficiente $F_n$ | densidad $F(\omega)$ |
| Síntesis | $f = \sum_n F_n e^{jn\omega_o t}$ | $f = \frac{1}{2\pi}\int F(\omega)e^{j\omega t}d\omega$ |
| Análisis | $F_n = \frac1T\int_T f e^{-jn\omega_o t}dt$ | $F(\omega) = \int_{-\infty}^{\infty} f e^{-j\omega t}dt$ |

$F(\omega)$ es en general **complejo**. Se grafican su módulo $\lvert F(\omega)\rvert$ (espectro de amplitud) y su ángulo $\angle F(\omega)$ (espectro de fase), como con $H(\omega)$.

## Notación de pares

Se escribe $f(t) \leftrightarrow F(\omega)$ para decir que $f$ y $F$ forman un **par de transformadas**. El par es **único**: a cada $F(\omega)$ le corresponde una sola $f(t)$, y viceversa. Por eso se puede ir y volver entre el dominio del tiempo y el de la frecuencia sin perder información.

## ¿Cuándo existe?

- Es **suficiente** que $f(t)$ sea **absolutamente integrable**: $\int_{-\infty}^{\infty}\lvert f(t)\rvert\,dt < \infty$. Así $\lvert F(\omega)\rvert$ es finito.
- Para que la inversa converja a $f(t)$ basta que $f$ cumpla las demás condiciones de Dirichlet en cualquier intervalo finito. En los saltos, converge al **punto medio**.
- Todas las señales de laboratorio cumplen esto: tienen duración y amplitud finitas.
- No es una condición **necesaria**: algunas señales no absolutamente integrables (como $\mathrm{sinc}(t)$, el escalón o un coseno) también tienen transformada. El escalón y el coseno se tratan en el Capítulo 9.

## La razón de todo: sistemas LTI

Como $f(t)$ es una superposición de exponenciales $e^{j\omega t}$ y un sistema LTI responde a cada una con $H(\omega)e^{j\omega t}$:

> $$f(t) \leftrightarrow F(\omega) \quad\Longrightarrow\quad y(t) \leftrightarrow Y(\omega) = H(\omega)\,F(\omega)$$

```mermaid
flowchart LR
    A["f(t) ↔ F(ω)"] --> B["Sistema LTI<br/>H(ω)"] --> C["y(t) ↔ Y(ω) = H(ω)·F(ω)"]
```

Es la misma idea que $Y_n = H(n\omega_o)F_n$ del Capítulo 6, ahora con frecuencias continuas. Se estudia en la [página 5](C07-5-Respuesta-LTI-a-senales-de-energia).

## Funciones especiales

Estas funciones aparecen en casi todos los pares de transformadas:

| Función | Definición |
|---|---|
| Escalón unitario | $u(t) = 1$ si $t > 0$; $0$ si $t < 0$ |
| Signo | $\mathrm{sgn}(t) = 2u(t) - 1$ (vale $+1$ o $-1$) |
| Rectángulo unitario | $\mathrm{rect}(t) = 1$ si $\lvert t\rvert < \frac12$; $0$ si $\lvert t\rvert > \frac12$ |
| Sinc | $\mathrm{sinc}(t) = \dfrac{\sin t}{t}$, con $\mathrm{sinc}(0) = 1$; ceros en $t = k\pi$, $k \neq 0$ |
| Triángulo unitario | $\Delta(t) = 1 - 2\lvert t\rvert$ si $\lvert t\rvert \leq \frac12$; $0$ en otro caso |

![Funciones especiales](Capitulo-07/images/fig02_funciones_especiales.svg)

Para leer las versiones escaladas y desplazadas: $\mathrm{rect}\left(\frac{t - t_o}{\tau}\right)$ es un rectángulo de **ancho** $\tau$ **centrado** en $t_o$. Por ejemplo, $\mathrm{rect}\left(\frac{t - 1}{2}\right)$ vale 1 entre $t = 0$ y $t = 2$. Igual con $\Delta\left(\frac{t}{\tau}\right)$: un triángulo de base total $\tau$.

> ⚠️ **Dos definiciones de sinc.** Este libro usa $\mathrm{sinc}(x) = \frac{\sin x}{x}$. Otros libros, MATLAB y NumPy usan la sinc **normalizada**, $\frac{\sin(\pi x)}{\pi x}$. Al usar software, convierte: $\mathrm{sinc}_{\text{libro}}(x) = \mathrm{sinc}_{\text{NumPy}}(x/\pi)$.

---

← [Índice del Cap. 7](C07-Indice) | [Siguiente: Pares de transformadas →](C07-2-Pares-de-transformadas)
