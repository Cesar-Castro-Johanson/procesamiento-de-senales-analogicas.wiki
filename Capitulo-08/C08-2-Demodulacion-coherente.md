# Cap. 8 · 2. Demodulación coherente

← [Anterior: Modulación y mezcladores](C08-1-Modulacion-y-mezcladores) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Detección de envolvente →](C08-3-Deteccion-de-envolvente)

## El sistema completo

```mermaid
flowchart LR
    A["f(t)"] --> M1(("×"))
    C1["cos(ωc t)"] --> M1
    M1 --> H["Canal<br/>Hc(ω) = k·e^(−jω·to)"]
    H --> M2(("×"))
    C2["cos(ωc(t − to))"] --> M2
    M2 --> L["Pasabajos<br/>H_LPF(ω)"] --> Y["y(t)"]
```

- **Transmisor:** el mezclador de la izquierda produce $f(t)\cos(\omega_c t)$.
- **Canal de propagación ideal:** solo **retrasa** ($t_o$) y **atenúa** ($k$), así que $H_c(\omega) = ke^{-j\omega t_o}$ (el sistema sin distorsión del [Capítulo 7](C07-5-Respuesta-LTI-a-senales-de-energia)). La señal recibida es
  $$r(t) = k\,f(t - t_o)\cos\big(\omega_c(t - t_o)\big)$$
- **Receptor coherente:** otro mezclador, con una copia de la portadora **sincronizada** con la que llega, y luego un filtro pasabajos.

## Cálculo

Salida del mezclador del receptor, usando $\cos^2\theta = \frac12(1 + \cos 2\theta)$:

$$m(t) = r(t)\cos\big(\omega_c(t - t_o)\big) = \frac{k}{2}f(t - t_o) + \frac{k}{2}f(t - t_o)\cos\big(2\omega_c(t - t_o)\big)$$

Con las propiedades de suma, modulación y desplazamiento:

$$M(\omega) = \frac{k}{2}F(\omega)e^{-j\omega t_o} + \frac{k}{4}\Big[F(\omega - 2\omega_c) + F(\omega + 2\omega_c)\Big]e^{-j\omega t_o}$$

- El **primer término** es el audio retrasado, en banda base.
- El **segundo** es una copia alrededor de $\pm 2\omega_c$.

Un **pasabajos** que deje pasar la banda del audio y elimine lo que está en $\pm 2\omega_c$ da:

> $$Y(\omega) = \frac{k}{2}F(\omega)e^{-j\omega t_o} \qquad\Longrightarrow\qquad y(t) = \frac{k}{2}\,f(t - t_o)$$

![Espectros en la demodulación coherente](Capitulo-08/images/fig04_demodulacion_coherente.svg)

> **Ejemplo 1 (números).** Una emisora en 600 kHz transmite un tono $f(t) = 2\cos(2\pi\cdot 1000\,t)$. El receptor está a 60 km, así que $t_o = \frac{60\,000}{3\times 10^8} = 0{,}2$ ms, y el canal atenúa con $k = 10^{-3}$.
>
> $$y(t) = \frac{10^{-3}}{2}\cdot 2\cos\big(2\pi\cdot 1000\,(t - 0{,}0002)\big) = 10^{-3}\cos(2\pi\cdot 1000\,t - 72^\circ)$$
>
> El desfase del audio es $360^\circ \times 1000 \times 0{,}0002 = 72^\circ$: es solo un retardo de 0,2 ms, inaudible. Basta un pasabajos con corte en, por ejemplo, 20 kHz: deja pasar el audio (≤ 5 kHz) y elimina las componentes cerca de $2f_c = 1200$ kHz. Después, un amplificador de audio sube el nivel.

## La dificultad: sincronizar la portadora

El paso crítico es generar en el receptor $\cos(\omega_c(t - t_o))$, con la **frecuencia** y la **fase** exactas de la portadora que llega. Si se mezcla con $\cos(\omega_c(t - t_o) + \varphi)$, con un error de fase $\varphi$, se obtiene

$$m(t) = \frac{k}{2}f(t - t_o)\Big[\cos\varphi + \cos\big(2\omega_c(t - t_o) + \varphi\big)\Big] \quad\Longrightarrow\quad y(t) = \frac{k}{2}\cos\varphi\; f(t - t_o)$$

![Errores de fase y de frecuencia](Capitulo-08/images/fig05_errores_de_fase_y_frecuencia.svg)

- Con $\varphi = 60^\circ$ la salida cae a la **mitad**.
- Con $\varphi = 90^\circ$ la salida es **cero**.
- Con un error de **frecuencia** $\Delta\omega$, el error de fase crece con el tiempo ($\varphi = \Delta\omega\,t$): la salida queda multiplicada por $\cos(\Delta\omega\,t)$ y el audio "late", desvaneciéndose $2\Delta f$ veces por segundo.

> **Ejemplo 2 (¿cuánto hace falta para perder la señal?).** A 600 kHz, la longitud de onda es $\lambda = c/f_c = 500$ m. Si el receptor (por ejemplo, en un auto) se aleja $\lambda/4 = 125$ m, el retardo cambia en $\frac{125}{3\times 10^8} \approx 0{,}42$ µs y la fase de la portadora cambia en $\omega_c\Delta t_o = 90^\circ$. Con un oscilador local fijo, la salida coherente **desaparece**.

Por eso un receptor coherente debe **extraer** la portadora de la propia señal recibida, lo que lo hace más complejo y caro. *Coherente* significa que la fase del oscilador local sigue a la de la portadora que llega.

## La solución de la radio AM comercial

La tarea se simplifica si la señal recibida trae, además del audio, una **portadora de amplitud constante**:

$$r(t) = k\big(f(t - t_o) + \alpha\big)\cos\big(\omega_c(t - t_o)\big)$$

Esto se logra sumando un **offset** DC $\alpha > 0$ al audio antes de modular. Si $\alpha$ es suficientemente grande, $f(t) + \alpha > 0$ siempre, y un circuito muy simple, el **detector de envolvente**, recupera el audio **sin generar ninguna portadora** en el receptor. Es el tema de la [página siguiente](C08-3-Deteccion-de-envolvente).

---

← [Anterior: Modulación y mezcladores](C08-1-Modulacion-y-mezcladores) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Detección de envolvente →](C08-3-Deteccion-de-envolvente)
