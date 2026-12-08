# Cap. 3 · 3. Linealidad, invariancia en el tiempo y sistemas LTI

← [Anterior: Derivadores e integradores](C03-2-Derivadores-e-integradores) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Circuitos RC y RL →](C03-4-Circuitos-RC-y-RL)

## Sistemas analógicos

Un **sistema analógico** transforma una señal de **entrada** $f(t)$ en una señal de **salida** $y(t)$ según una regla. Esa regla puede ser una fórmula explícita (como en el integrador) o una ecuación diferencial que relaciona $y$ con $f$.

```mermaid
flowchart LR
    F["entrada f(t)"] --> S["Sistema"] --> Y["salida y(t)"]
```

Por ejemplo, un capacitor de 1 F alimentado con una corriente $f(t) = i(t)$, cuya salida es su voltaje $y(t) = v(t)$, es el **sistema integrador**:

$$y(t) = y(t_0) + \int_{t_0}^{t} f(\tau)\,d\tau$$

Este libro se ocupa principalmente de sistemas **lineales e invariantes en el tiempo** (**LTI**): derivadores, integradores y los circuitos RC y RL de la [siguiente página](C03-4-Circuitos-RC-y-RL).

## Respuesta de entrada cero y de estado cero

La salida del integrador tiene dos contribuciones que **se suman**:

$$y(t) = y(t_0) + \int_{t_0}^{t} f(\tau)\,d\tau$$

El primer término es la **respuesta de entrada cero** y el segundo, la **respuesta de estado cero**.

| Componente | Qué es | Depende de |
|---|---|---|
| **Respuesta de entrada cero** | La salida cuando la entrada es cero ($f = 0$) | Solo del **estado inicial** $y(t_0)$ |
| **Respuesta de estado cero** | La salida cuando el estado inicial es cero ($y(t_0) = 0$) | Solo de la **entrada** $f$ |

El **estado inicial** resume toda la historia previa del sistema. En el integrador de capacitor es el voltaje inicial, que es proporcional a la carga almacenada.

## Linealidad

> **Un sistema es lineal** si su salida es la suma de una respuesta de entrada cero y una respuesta de estado cero, y cada una varía **linealmente**: la primera con el estado inicial y la segunda con la entrada.

**Linealidad de estado cero.** Con estado inicial cero, si

$$f_1(t) \rightarrow y_1(t) \quad \text{y} \quad f_2(t) \rightarrow y_2(t),$$

entonces, para cualquier par de constantes $K_1$ y $K_2$,

$$K_1 f_1(t) + K_2 f_2(t) \rightarrow K_1 y_1(t) + K_2 y_2(t)$$

Es el **principio de superposición** del [Capítulo 2](C02-4-Superposicion-Thevenin-y-Norton), ahora para señales.

**Linealidad de entrada cero.** Lo mismo, pero con combinaciones de **estados iniciales** y entrada cero.

> **Prueba rápida.** En un sistema lineal, **duplicar** la entrada (o el estado inicial) **duplica** la respuesta correspondiente. Si no se duplica, el sistema no es lineal.

> **Ejemplo 1 (un sistema lineal).** ¿Es lineal $\;y(t) = y(t_0) + 3\int_{t_0}^{t} f(\tau)\,d\tau$?
>
> - **Entrada cero:** $y(t_0)$, que es lineal en el estado inicial.
> - **Estado cero:** con la entrada $K_1 f_1 + K_2 f_2$, la salida es $3\int (K_1 f_1 + K_2 f_2)\,d\tau = K_1\left(3\int f_1\right) + K_2\left(3\int f_2\right) = K_1 y_1 + K_2 y_2$ ✔.
>
> **Sí es lineal.** Del mismo modo se comprueba que el derivador $y = -RC\,df/dt$ es lineal, porque la derivada de una suma es la suma de las derivadas. Además el derivador no tiene estado inicial: su respuesta de entrada cero es siempre cero.

> **Ejemplo 2 (sistemas no lineales).**
>
> - $y(t) = y(t_0)^2 + f(t)$: la parte de estado cero es lineal, pero la de **entrada cero no**: si el estado inicial se duplica, $y(t_0)^2$ se cuadruplica.
> - $y(t) = y(t_0) + f(t)^2$: la de entrada cero es lineal, pero la de **estado cero no**: si la entrada se duplica, $f^2$ se cuadruplica.
> - $y(t) = y(t_0) + f(t) + 2$: con estado inicial cero y **entrada cero**, la salida es 2 y no 0. Un sistema lineal siempre da salida cero si la entrada y el estado inicial son cero.

## Invariancia en el tiempo

> **Un sistema es invariante en el tiempo** si una entrada **retrasada** produce una salida **igualmente retrasada** (con estado inicial cero):
>
> $$f(t) \rightarrow y(t) \quad \Longrightarrow \quad f(t - t_0) \rightarrow y(t - t_0)$$

Todo circuito con componentes de valor **constante** es invariante en el tiempo: el instante $t = 0$ se elige arbitrariamente y nada en el circuito cambia con el reloj. Un circuito con un resistor cuyo valor varía con el tiempo, por ejemplo, **no** lo sería.

![Invariancia en el tiempo del integrador](Capitulo-03/images/fig11_invariancia_tiempo.svg)

> **Ejemplo 3 (integrador).** Al integrador $\;y(t) = \int_{t_0}^{t} f(\tau)\,d\tau$ (estado inicial cero) le aplicamos dos entradas:
>
> - $f_1 = 1$ desde $t = 0$: $\;y_1(t) = \int_0^t 1\,d\tau = t$, para $t > 0$.
> - $f_2 = 1$ desde $t = 2\,\text{s}$ (la misma entrada retrasada 2 s): $\;y_2(t) = \int_2^t 1\,d\tau = t - 2$, para $t > 2$.
>
> Como $y_2(t) = y_1(t - 2)$, la salida se retrasó lo mismo que la entrada ✔.

> **Ejemplo 4 (un sistema variante en el tiempo).** El sistema $y(t) = t\,f(t)$ multiplica la entrada por el reloj. Si retrasamos la entrada, la salida es $t\,f(t - t_0)$. Pero la salida original retrasada sería $(t - t_0)\,f(t - t_0)$. Como no coinciden, el sistema **no** es invariante en el tiempo, aunque **sí** es lineal.

Los sistemas que son a la vez lineales e invariantes en el tiempo se llaman **LTI** (*Linear Time-Invariant*). Esta terminología se usará durante todo el resto del curso.

---

← [Anterior: Derivadores e integradores](C03-2-Derivadores-e-integradores) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Circuitos RC y RL →](C03-4-Circuitos-RC-y-RL)
