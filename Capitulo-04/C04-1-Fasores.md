# Cap. 4 · 1. Fasores y cosinusoides

← [Índice del Cap. 4](C04-Indice) | [Siguiente: Impedancia y método fasorial →](C04-2-Impedancia-y-metodo-fasorial)

## El truco que motiva el capítulo

En el [Capítulo 3](C03-4-Circuitos-RC-y-RL) vimos que la respuesta en estado estacionario de un circuito a una entrada sinusoidal es otra sinusoide **de la misma frecuencia**. Para obtenerla había que resolver una ecuación diferencial y usar bastantes identidades trigonométricas. Este capítulo muestra un camino mucho más corto.

![Circuito RC en el tiempo y su circuito fasorial](Capitulo-04/images/fig01_intro_rc.svg)

En el circuito (b) tratamos el capacitor como si fuera un "resistor" de valor $-j4\,\Omega$ y la fuente como si fuera una fuente DC de 10 V. Con un simple divisor de voltaje:

$$V = 10 \cdot \frac{4}{4 - j4} = \frac{10}{1 - j} = 5 + j5 = 7{,}07\angle 45^\circ\ \text{V}$$

El módulo y el ángulo de ese número complejo son **exactamente** la amplitud y la fase de la respuesta:

$$v(t) = 7{,}07\cos(2t + 45^\circ)\ \text{V}$$

![Entrada y salida del circuito RC](Capitulo-04/images/fig02_intro_senales.svg)

La salida tiene la misma frecuencia que la entrada, pero está **atenuada** (menor amplitud) y **desfasada**. Este procedimiento se llama **método fasorial**: en esta página veremos qué es un fasor y en la [siguiente](C04-2-Impedancia-y-metodo-fasorial), por qué el capacitor se convierte en $-j4\,\Omega$.

> **Antes de seguir**, repasa los [números complejos del Capítulo 1](C01-4-Numeros-complejos). Usaremos todo el tiempo:
>
> $$e^{\pm j\phi} = \cos\phi \pm j\sin\phi, \qquad \mathrm{Re}\lbrace e^{j\phi}\rbrace = \cos\phi, \qquad \mathrm{Re}\lbrace C\rbrace = \frac{C + C^{\ast}}{2}$$

## Fasor de una señal cosenoidal

Sea $F = \lvert F\rvert e^{j\theta}$ un número complejo y $\omega$ una constante real. La señal

$$f(t) = \mathrm{Re}\lbrace F e^{j\omega t}\rbrace = \mathrm{Re}\lbrace \lvert F\rvert e^{j(\omega t + \theta)}\rbrace = \lvert F\rvert \cos(\omega t + \theta)$$

es un **coseno** con:

| Concepto | Símbolo | Significado |
|---|---|---|
| Amplitud | $\lvert F\rvert$ | Valor pico de la señal |
| Fase | $\omega t + \theta$ | Argumento del coseno |
| Desfase (corrimiento de fase) | $\theta = \angle F$ | Fase en $t = 0$ |
| Frecuencia angular | $\omega$ (rad/s) | Rapidez de oscilación; $\omega = 2\pi f$, con $f$ en Hz |
| Periodo | $T = 2\pi/\omega$ | Tiempo entre dos picos sucesivos |

El número complejo $F = \lvert F\rvert\angle\theta$ se llama **fasor** de $f(t)$. El fasor guarda la amplitud y el desfase; la frecuencia $\omega$ se sobreentiende.

> **Ejemplo 1 (de la señal al fasor).** $f(t) = 4\cos(3t + 30^\circ)$ tiene fasor $F = 4\angle 30^\circ = 4e^{j\pi/6}$, frecuencia $\omega = 3$ rad/s y periodo $T = 2\pi/3 \approx 2{,}09$ s.
>
> Del mismo modo, $g(t) = 2\cos(3t - 45^\circ)$ tiene fasor $G = 2\angle -45^\circ$.

![Señales en el tiempo y sus fasores](Capitulo-04/images/fig03_fasor_y_senal.svg)

El ángulo entre los fasores indica cuál señal va adelante: $F$ está $30^\circ - (-45^\circ) = 75^\circ$ por delante de $G$, así que $f(t)$ **adelanta** a $g(t)$ en 75° (alcanza sus picos antes). Equivalentemente, $g(t)$ **atrasa** a $f(t)$ en 75°.

### Señales seno

Como $\sin\phi = \cos(\phi - 90^\circ)$, el fasor de un **seno** se obtiene restando 90°, es decir, multiplicando por $-j$:

$$\lvert F\rvert\sin(\omega t + \phi) \quad \longleftrightarrow \quad \lvert F\rvert\angle(\phi - 90^\circ) = -j\,\lvert F\rvert\angle\phi$$

> **Ejemplo 2 (fasor de un seno).** $w(t) = 5\sin(10t + 45^\circ)$. El fasor de $5\cos(10t + 45^\circ)$ es $5\angle 45^\circ$, así que
>
> $$W = -j\,(5\angle 45^\circ) = (1\angle -90^\circ)(5\angle 45^\circ) = 5\angle -45^\circ$$

> **Ejemplo 3 (del fasor a la señal).** Una señal de frecuencia $\omega = 2$ rad/s tiene fasor $P = -j3$. ¿Cuál es $p(t)$?
>
> $P = -j3 = 3\angle -90^\circ$, así que $p(t) = 3\cos(2t - 90^\circ) = 3\sin(2t)$. Las dos formas son equivalentes.

Las señales que se pueden escribir como coseno o como seno se llaman **cosinusoides**.

## Principio de superposición

> **Superposición.** Si $f_1(t)$ y $f_2(t)$ son cosinusoides **de la misma frecuencia** con fasores $F_1$ y $F_2$, entonces $k_1 f_1(t) + k_2 f_2(t)$ es una cosinusoide con fasor
>
> $$k_1 F_1 + k_2 F_2$$

**¿Por qué?** Porque la parte real de una suma es la suma de las partes reales:

$$\mathrm{Re}\lbrace (k_1F_1 + k_2F_2)e^{j\omega t}\rbrace = k_1\,\mathrm{Re}\lbrace F_1e^{j\omega t}\rbrace + k_2\,\mathrm{Re}\lbrace F_2e^{j\omega t}\rbrace = k_1 f_1(t) + k_2 f_2(t)$$

> **Ojo:** solo vale con la **misma frecuencia**. Sumar fasores de señales con frecuencias distintas no tiene sentido (el Capítulo 5 explica qué hacer en ese caso).

Consecuencia directa: la **KVL y la KCL se pueden escribir con fasores**.

$$\sum V_{\text{caída}} = \sum V_{\text{subida}} \;\;(\text{en un lazo}), \qquad \sum I_{\text{entran}} = \sum I_{\text{salen}} \;\;(\text{en un nodo})$$

> **Ejemplo 4 (KCL con fasores).** A un nodo llegan $i_1(t) = 4\cos(5t)$ A e $i_2(t) = -3\sin(5t)$ A, y sale $i_3(t) = i_1 + i_2$. Calcula $i_3$.
>
> - $I_1 = 4$ A.
> - $-3\sin(5t) = 3\cos(5t + 90^\circ)$, así que $I_2 = 3\angle 90^\circ = j3$ A.
> - $I_3 = I_1 + I_2 = 4 + j3 = 5\angle 36{,}87^\circ$ A.
>
> $$i_3(t) = 5\cos(5t + 36{,}87^\circ)\ \text{A}$$
>
> ![Suma de cosinusoides y suma de fasores](Capitulo-04/images/fig04_suma_fasores.svg)
>
> La amplitud de la suma es 5 A, **no** 4 + 3 = 7 A: las señales no alcanzan sus picos al mismo tiempo.

> **Ejemplo 5 (KVL con fasores).** En un lazo, $v_3 = v_1 + v_2$ con $v_1 = 2\cos(4t)$ V y $v_2 = 2\sin(4t)$ V.
>
> $V_3 = 2 + (-j2) = 2 - j2 = 2\sqrt2\angle -45^\circ$, así que $v_3(t) = 2{,}83\cos(4t - 45^\circ)$ V.

## Principio de la derivada

> **Derivada.** Si $f(t)$ tiene fasor $F$, entonces $\dfrac{df}{dt}$ es una cosinusoide con fasor $j\omega F$, y $\dfrac{d^n f}{dt^n}$ tiene fasor $(j\omega)^n F$.

**¿Por qué?** $\dfrac{d}{dt}\mathrm{Re}\lbrace Fe^{j\omega t}\rbrace = \mathrm{Re}\lbrace F\,\dfrac{d}{dt}e^{j\omega t}\rbrace = \mathrm{Re}\lbrace j\omega F e^{j\omega t}\rbrace$.

Derivar equivale a **multiplicar por $j\omega$**: la amplitud se multiplica por $\omega$ y la fase avanza 90°.

### Resolver ecuaciones diferenciales sin trigonometría

Con estos dos principios, la solución particular (de estado estacionario) de una EDO lineal con entrada cosinusoidal se obtiene con álgebra compleja.

> **Ejemplo 6 (primer orden).** Solución de estado estacionario de $\;\dfrac{dy}{dt} + 3y = 6\cos(3t)$.
>
> Con $\omega = 3$, la derivada tiene fasor $j3Y$. Igualando los fasores de ambos lados:
>
> $$j3Y + 3Y = 6 \;\;\Rightarrow\;\; Y = \frac{6}{3 + j3} = 1 - j = \sqrt2\angle -45^\circ$$
>
> $$y(t) = \sqrt2\cos(3t - 45^\circ)$$

> **Ejemplo 7 (segundo orden).** Solución de estado estacionario de $\;\dfrac{d^2y}{dt^2} + 2\dfrac{dy}{dt} + 5y = 10\cos(t)$.
>
> Con $\omega = 1$: $\;(j1)^2 Y + 2(j1)Y + 5Y = 10$, es decir $(4 + j2)Y = 10$.
>
> $$Y = \frac{10}{4 + j2} = 2 - j = \sqrt5\angle -26{,}57^\circ \;\;\Rightarrow\;\; y(t) = 2{,}24\cos(t - 26{,}57^\circ)$$
>
> Puedes comprobarlo sustituyendo en la EDO.

---

← [Índice del Cap. 4](C04-Indice) | [Siguiente: Impedancia y método fasorial →](C04-2-Impedancia-y-metodo-fasorial)
