# Cap. 3 · 5. Sistemas LTI de orden n

← [Anterior: Circuitos RC y RL](C03-4-Circuitos-RC-y-RL) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Formulario y autoevaluación →](C03-6-Formulario-y-autoevaluacion)

## Más elementos almacenadores, mayor orden

Un circuito RC o RL tiene **un** elemento que almacena energía y se describe con una EDO de **primer** orden. En general, un circuito lineal con $n$ elementos almacenadores distintos (capacitores e inductores) se describe con una **EDO de orden $n$**:

$$\frac{d^n y}{dt^n} + a_1\frac{d^{n-1}y}{dt^{n-1}} + \cdots + a_n\,y(t) = b_0\frac{d^m f}{dt^m} + b_1\frac{d^{m-1}f}{dt^{m-1}} + \cdots + b_m\,f(t)$$

![Circuito RLC en serie](Capitulo-03/images/fig18_rlc_serie.svg)

> **Ejemplo 1 (EDO de un RLC en serie).** Obtén la EDO del voltaje del capacitor $v(t)$.
>
> La corriente del lazo es la del capacitor: $i = C\,\dfrac{dv}{dt} = \dfrac16\dfrac{dv}{dt}$. La **KVL** da
>
> $$v_s = R\,i + L\,\frac{di}{dt} + v = \frac56\frac{dv}{dt} + \frac16\frac{d^2v}{dt^2} + v$$
>
> Multiplicando por 6:
>
> $$\frac{d^2v}{dt^2} + 5\,\frac{dv}{dt} + 6\,v(t) = 6\,v_s(t)$$
>
> Es una EDO de **segundo orden**, porque hay dos elementos almacenadores ($L$ y $C$).

A medida que el orden crece, plantear y resolver estas ecuaciones se vuelve cada vez más trabajoso. Por eso en los próximos capítulos se desarrollan métodos que **evitan** resolver EDOs.

## Respuesta de entrada cero y polinomio característico

Con entrada cero, la EDO queda **homogénea**. Se buscan soluciones de la forma $y(t) = e^{st}$: al sustituirlas, cada derivada multiplica por $s$, y aparece el **polinomio característico**:

$$s^n + a_1 s^{n-1} + \cdots + a_n = 0$$

Si sus raíces $s_1, s_2, \ldots$ son distintas, la respuesta de entrada cero es una combinación

$$y(t) = A_1 e^{s_1 t} + A_2 e^{s_2 t} + \cdots$$

donde las constantes $A_k$ se obtienen de las condiciones iniciales ($y(0)$, $y'(0)$, …).

> **Ejemplo 2 (raíces reales negativas).** Respuesta de entrada cero del RLC anterior con $v(0) = 1\,\text{V}$ y $v'(0) = 0$.
>
> - Polinomio característico: $s^2 + 5s + 6 = (s + 2)(s + 3)$, con raíces $s = -2$ y $s = -3$.
> - Forma general: $v(t) = A e^{-2t} + B e^{-3t}$.
> - Condiciones iniciales: $A + B = 1$ y $-2A - 3B = 0$, de donde $A = 3$ y $B = -2$.
>
> $$v(t) = 3e^{-2t} - 2e^{-3t}\,\text{V}$$
>
> La respuesta tiende a cero: es **transitoria**.

> **Ejemplo 3 (una raíz positiva).** La EDO $\;y'' - y' - 6y = f(t)\;$ tiene polinomio característico $s^2 - s - 6 = (s - 3)(s + 2)$. Su respuesta de entrada cero es $A e^{3t} + B e^{-2t}$, y el término $e^{3t}$ **crece sin límite**.

![Respuestas de entrada cero según las raíces](Capitulo-03/images/fig19_respuesta_entrada_cero.svg)

## Sistemas disipativos

| Tipo | Respuesta de entrada cero | Raíces del polinomio característico |
|---|---|---|
| **Disipativo** | Transitoria (tiende a cero) | Todas con **parte real negativa** |
| **No disipativo** | No transitoria (persiste o crece) | Alguna con parte real cero o positiva |

Las raíces pueden ser **complejas**. Por ejemplo, $s^2 + 2s + 5$ tiene raíces $-1 \pm j2$, y su respuesta es del tipo $e^{-t}\cos(2t + \phi)$: **oscila y decae**. Como la parte real es negativa, el sistema es disipativo.

> **Regla práctica.** Un circuito con al menos un resistor que conduce corriente y **sin fuentes dependientes** es siempre disipativo. Sin fuentes independientes, no tiene de dónde sacar energía nueva, así que el resistor termina convirtiendo en calor toda la energía almacenada en capacitores e inductores.

## Hacia dónde va el curso

La idea central para lo que sigue:

> En un sistema LTI **disipativo**, la respuesta en estado estacionario a una entrada sinusoidal es otra **sinusoide de la misma frecuencia**, y no depende del estado inicial.

Como el sistema es lineal, la respuesta a una **suma** de sinusoides es la suma de las respuestas a cada una. Y casi cualquier señal práctica se puede escribir como una suma de senos y cosenos. De ahí el plan:

```mermaid
flowchart LR
    A["Cap. 4<br/>respuesta a sinusoides<br/>(fasores)"] --> B["Caps. 5–7<br/>método de Fourier<br/>sistemas disipativos"]
    B --> C["Cap. 11<br/>método de Laplace<br/>sistemas no disipativos"]
```

---

← [Anterior: Circuitos RC y RL](C03-4-Circuitos-RC-y-RL) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Formulario y autoevaluación →](C03-6-Formulario-y-autoevaluacion)
