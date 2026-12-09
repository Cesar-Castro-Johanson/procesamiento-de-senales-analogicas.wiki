# Cap. 9 · 2. Convolución gráfica

← [Anterior: Convolución](C09-1-Convolucion) | [Índice del Cap. 9](C09-Indice) | [Siguiente: El impulso δ(t) →](C09-3-El-impulso)

## Procedimiento

Para evaluar $y(t) = \int h(\tau)f(t - \tau)\,d\tau$, conviene **dibujar antes de integrar**:

1. Dibuja $h(\tau)$ y $f(\tau)$ en función de $\tau$ (la variable de integración).
2. **Refleja** $f$: dibuja $f(-\tau)$, el espejo respecto del eje vertical.
3. **Desplaza**: $f(t - \tau)$ es $f(-\tau)$ corrida $t$ unidades a la derecha.
4. **Multiplica** $h(\tau)f(t - \tau)$ e **integra**: el área bajo el producto es $y(t)$.
5. Repite para cada **intervalo** de $t$ en que cambie la forma del solapamiento.

```mermaid
flowchart LR
    A["1. h(τ) y f(τ)"] --> B["2. Reflejar<br/>f(−τ)"] --> C["3. Desplazar<br/>f(t − τ)"] --> D["4. Multiplicar<br/>e integrar"] --> E["5. Repetir por<br/>intervalos de t"]
```

**Tip:** usa primero las propiedades de inicio, fin y ancho de la [página 1](C09-1-Convolucion) para saber dónde la salida es cero.

## Ejemplo 1: dos exponenciales

> Calcula $y(t) = h(t) \ast f(t)$ con $h(t) = e^{-2t}u(t)$ y $f(t) = e^{-3t}u(t)$.
>
> ![Convolución gráfica paso a paso](Capitulo-09/images/fig03_convolucion_grafica.svg)
>
> - $h(\tau)$ es distinta de cero para $\tau > 0$, y $f(t - \tau)$ lo es para $\tau < t$. Para $t < 0$ no se solapan, así que $y = 0$.
> - Para $t > 0$, el producto es distinto de cero en $0 < \tau < t$:
>
> $$y(t) = \int_0^t e^{-2\tau}e^{-3(t - \tau)}d\tau = e^{-3t}\int_0^t e^{\tau}d\tau = e^{-3t}(e^t - 1) = e^{-2t} - e^{-3t}$$
>
> $$y(t) = \left(e^{-2t} - e^{-3t}\right)u(t)$$
>
> - En $t = 0{,}5$: $y = e^{-1} - e^{-1{,}5} = 0{,}368 - 0{,}223 = 0{,}145$ (el área sombreada en el paso 5).
> - **Comprobación en frecuencia:** $\frac{1}{(2 + j\omega)(3 + j\omega)} = \frac{1}{2 + j\omega} - \frac{1}{3 + j\omega}$ ✔.

## Ejemplo 2: pulso a través de un sistema RC

> $h(t) = e^{-t}u(t)$ (un pasabajos con $RC = 1$ s) y $f(t) = 2$ para $0 < t < 3$ (un pulso de 2 V y 3 s).
>
> ![Pulso por exponencial: el área en tres instantes](Capitulo-09/images/fig04_pulso_por_exponencial.svg)
>
> $f(t - \tau)$ vale 2 para $t - 3 < \tau < t$. Hay tres intervalos:
>
> | Intervalo | Solapamiento | $y(t)$ |
> |---|---|---|
> | $t < 0$ | ninguno | $0$ |
> | $0 < t < 3$ | $0 < \tau < t$ | $\int_0^t 2e^{-\tau}d\tau = 2\left(1 - e^{-t}\right)$ |
> | $t > 3$ | $t - 3 < \tau < t$ | $\int_{t-3}^{t}2e^{-\tau}d\tau = 2\left(1 - e^{-3}\right)e^{-(t - 3)}$ |
>
> Valores: $y(1) = 1{,}264$, $y(2{,}5) = 1{,}836$, $y(3) = 1{,}900$ y $y(4{,}5) = 0{,}424$.
>
> El capacitor se carga mientras dura el pulso y se descarga después. Con propiedades se llega a lo mismo: $f = 2u(t) - 2u(t - 3)$ y $h \ast u = (1 - e^{-t})u(t)$, así que $y = 2(1 - e^{-t})u(t) - 2(1 - e^{-(t-3)})u(t - 3)$.

## Ejemplo 3: rectángulos de distinto ancho

> $h(t) = \mathrm{rect}(t)$ (ancho 1) y $f(t) = \mathrm{rect}(t/3)$ (ancho 3, de $-1{,}5$ a $1{,}5$).
>
> - **Inicio:** $-0{,}5 - 1{,}5 = -2$. **Fin:** $0{,}5 + 1{,}5 = 2$. **Ancho:** $1 + 3 = 4$.
> - Para $-2 < t < -1$, el solapamiento crece: $y = t + 2$.
> - Para $-1 < t < 1$, el rectángulo angosto queda **completamente** dentro del ancho: $y = 1$.
> - Para $1 < t < 2$: $y = 2 - t$.
>
> ![Trapecio](Capitulo-09/images/fig05_trapecio.svg)
>
> El resultado es un **trapecio**. Si los dos rectángulos tuvieran el mismo ancho, la parte plana desaparecería y quedaría el triángulo de la tabla.

## Ejemplo 4: un sistema de promedio móvil

> Un sistema con $h(t) = \frac{1}{T_a}\mathrm{rect}\left(\frac{t - T_a/2}{T_a}\right)$ (altura $1/T_a$ entre 0 y $T_a$) da
>
> $$y(t) = \frac{1}{T_a}\int_{t - T_a}^{t}f(\lambda)\,d\lambda$$
>
> el **promedio** de la entrada en los últimos $T_a$ segundos. Así funciona, por ejemplo, un medidor de nivel de sonido con constante de tiempo: promedia $f^2$ en una ventana para estimar la potencia (o, con una exponencial, en la ponderación *Fast* o *Slow*).

---

← [Anterior: Convolución](C09-1-Convolucion) | [Índice del Cap. 9](C09-Indice) | [Siguiente: El impulso δ(t) →](C09-3-El-impulso)
