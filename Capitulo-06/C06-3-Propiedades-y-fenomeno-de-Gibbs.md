# Cap. 6 · 3. Propiedades de la serie de Fourier y fenómeno de Gibbs

← [Anterior: Coeficientes de Fourier](C06-2-Coeficientes-de-Fourier) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Respuesta de sistemas LTI a entradas periódicas →](C06-4-Respuesta-LTI-a-entradas-periodicas)

## Tabla de propiedades

La notación $f(t) \leftrightarrow F_n$ significa "$F_n$ son los coeficientes exponenciales de $f(t)$". Todas las señales tienen el mismo periodo $T$ y la misma $\omega_o = 2\pi/T$.

| # | Propiedad | Condición | Resultado |
|---|---|---|---|
| 1 | Escalamiento | constante $K$ | $K f(t) \leftrightarrow K F_n$ |
| 2 | Suma | $f \leftrightarrow F_n$, $g \leftrightarrow G_n$ | $f(t) + g(t) \leftrightarrow F_n + G_n$ |
| 3 | Desplazamiento en el tiempo | retardo $t_o$ | $f(t - t_o) \leftrightarrow F_n e^{-jn\omega_o t_o}$ |
| 4 | Derivada | $f$ continua | $\dfrac{df}{dt} \leftrightarrow jn\omega_o F_n$ |
| 5 | Hermítica | $f$ real | $F_{-n} = F_n^{\ast}$ |
| 6 | Función par | $f(-t) = f(t)$ | solo cosenos: $f = \frac{a_0}{2} + \sum a_n\cos(n\omega_o t)$ |
| 7 | Función impar | $f(-t) = -f(t)$ | solo senos: $f = \sum b_n\sin(n\omega_o t)$ |
| 8 | Potencia promedio (Parseval) | — | $P = \frac1T\int_T \lvert f\rvert^2dt = \sum_n \lvert F_n\rvert^2$ |

Las propiedades 3 y 4 se demuestran reemplazando $t$ por $t - t_o$, o derivando término a término, en $f(t) = \sum F_n e^{jn\omega_o t}$. La propiedad 8 se estudia en la [página 5](C06-5-Potencia-Parseval-y-distorsion).

Las propiedades permiten **reutilizar** series ya calculadas en lugar de integrar otra vez.

## Desplazamiento en el tiempo: cambia la fase, no la amplitud

Retrasar la señal multiplica cada coeficiente por $e^{-jn\omega_o t_o}$, que tiene módulo 1. Por lo tanto, $\lvert F_n\rvert$ (las amplitudes) **no cambia**, y solo cambia la fase: $\angle F_n - n\omega_o t_o$.

> **Ejemplo 1 (cuadrada par).** Usa la serie de la onda cuadrada $s(t)$ de la [página 2](C06-2-Coeficientes-de-Fourier) ($\pm 2$, $T = 2\pi$, $F_n = -j\frac{4}{\pi n}$ para $n$ impar) para obtener la serie de $g(t) = s(t + \pi/2)$, que vale $+2$ entre $-\pi/2$ y $\pi/2$ (es par).
>
> Aquí $t_o = -\pi/2$ y $\omega_o = 1$, así que $G_n = F_n e^{jn\pi/2}$:
>
> - $n = 1$: $G_1 = -j\frac{4}{\pi}\cdot j = \frac{4}{\pi}$, es decir, $c_1 = \frac{8}{\pi}$ con $\theta_1 = 0$.
> - $n = 3$: $G_3 = -j\frac{4}{3\pi}\cdot(-j) = -\frac{4}{3\pi}$, es decir, $c_3 = \frac{8}{3\pi}$ con $\theta_3 = 180^\circ$.
> - El patrón se repite con signos alternados:
>
> $$g(t) = \frac{8}{\pi}\left[\cos t - \frac13\cos(3t) + \frac15\cos(5t) - \cdots\right]$$
>
> Como $g$ es par, solo hay cosenos y los $G_n$ son reales ✔.

## Fase y forma de onda

Dos señales con las **mismas amplitudes** $c_n$ pero **distintas fases** $\theta_n$ pueden verse muy diferentes:

![Mismas amplitudes, distintas fases](Capitulo-06/images/fig07_fase_y_forma.svg)

La de la izquierda es la cuadrada; la de la derecha usa los mismos $c_n$ con todas las fases en cero y tiene picos agudos. La forma de onda depende **tanto** de las amplitudes **como** de las fases.

> **Conexión con acústica.** El oído es poco sensible a las fases de los armónicos de un sonido estacionario: las dos señales de la figura sonarían muy parecido aunque se vean distintas. En cambio, para un osciloscopio, un sistema de medición o el valor de pico (y por tanto la saturación de un amplificador), la fase sí importa.

## Escalamiento en el tiempo

Comprimir o estirar una señal periódica cambia su periodo y su $\omega_o$, pero **no** sus coeficientes.

> **Ejemplo 2.** Una onda cuadrada de $\pm 2$ V a **1 kHz** ($T = 1$ ms, $\omega_o = 2000\pi$ rad/s) tiene los mismos coeficientes que $s(t)$:
>
> $$\frac{8}{\pi}\left[\sin(2000\pi t) + \frac13\sin(6000\pi t) + \frac15\sin(10\,000\pi t) + \cdots\right]$$
>
> Sus armónicos están en 1, 3, 5, 7… kHz.

## Derivada: un salto en la suavidad

> **Ejemplo 3 (triangular y su derivada).** La onda triangular par de pico 1 y periodo $2\pi$ tiene la serie
>
> $$f(t) = \frac{8}{\pi^2}\left[\cos t + \frac19\cos(3t) + \frac{1}{25}\cos(5t) + \cdots\right], \qquad c_n = \frac{8}{\pi^2 n^2}\ (n \text{ impar})$$
>
> Como $f$ es continua, por la propiedad 4 se deriva término a término:
>
> $$\frac{df}{dt} = -\frac{8}{\pi^2}\left[\sin t + \frac13\sin(3t) + \frac15\sin(5t) + \cdots\right]$$
>
> que es una **onda cuadrada** de amplitud $\frac{2}{\pi}$ (la pendiente de la triangular, que baja de 1 a −1 en $\pi$ segundos), con el signo cambiado.
>
> ![Triangular, su derivada y el decaimiento de los coeficientes](Capitulo-06/images/fig08_triangular_y_derivada.svg)

Regla práctica sobre la **rapidez de decaimiento** de los coeficientes:

| La señal… | Los $c_n$ decaen como | Ejemplo |
|---|---|---|
| tiene saltos (discontinua) | $1/n$ | cuadrada, diente de sierra, pulsos |
| es continua, pero con "esquinas" | $1/n^2$ | triangular, seno rectificado |
| es más suave | más rápido | — |

Cuanto más abrupta la señal, **más contenido en frecuencias altas** necesita.

## Fenómeno de Gibbs

Si una señal tiene saltos, la serie truncada (hasta el armónico $N$) **oscila** cerca de cada discontinuidad. Al aumentar $N$:

- las oscilaciones se vuelven más **angostas** y se concentran junto al salto;
- pero su **altura no disminuye**: el primer sobrepico se queda en aproximadamente el **9 % del salto**;
- en el punto del salto, la serie converge al **promedio** de los dos lados (aquí, 0).

![Fenómeno de Gibbs](Capitulo-06/images/fig06_gibbs.svg)

Para la cuadrada de $\pm 2$ (salto de 4), el pico de la serie truncada es $\approx 2 + 0{,}09\cdot 4 \approx 2{,}36$, con $N = 9$, $49$ o $199$. Esto se llama **fenómeno de Gibbs**, por el físico Josiah Willard Gibbs. Aparece en todas las señales discontinuas (coeficientes $\propto 1/n$) y no aparece en las continuas (coeficientes $\propto 1/n^2$ o más rápido).

> **Conexión con audio.** Cuando un filtro pasabajos muy abrupto recorta los armónicos altos de una señal con saltos, aparecen oscilaciones parecidas (*ringing*) junto a los flancos.

---

← [Anterior: Coeficientes de Fourier](C06-2-Coeficientes-de-Fourier) | [Índice del Cap. 6](C06-Indice) | [Siguiente: Respuesta de sistemas LTI a entradas periódicas →](C06-4-Respuesta-LTI-a-entradas-periodicas)
