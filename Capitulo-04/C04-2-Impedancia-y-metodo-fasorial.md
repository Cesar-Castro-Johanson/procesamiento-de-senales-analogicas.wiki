# Cap. 4 · 2. Impedancia y método fasorial

← [Anterior: Fasores](C04-1-Fasores) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Análisis en estado estacionario →](C04-3-Analisis-en-estado-estacionario)

## Relaciones V–I fasoriales

Aplicando el [principio de la derivada](C04-1-Fasores) a las relaciones $v$–$i$ de cada elemento (con $v$ la caída en el sentido de $i$):

| Elemento | En el tiempo | Con fasores |
|---|---|---|
| Resistor | $v = R\,i$ | $V = R\,I$ |
| Inductor | $v = L\,\dfrac{di}{dt}$ | $V = j\omega L\,I$ |
| Capacitor | $i = C\,\dfrac{dv}{dt}$ | $I = j\omega C\,V \;\Leftrightarrow\; V = \dfrac{1}{j\omega C}\,I$ |

![Relaciones de fase entre V e I en R, L y C](Capitulo-04/images/fig05_relaciones_vi.svg)

- **Resistor:** $V$ e $I$ están **en fase**.
- **Inductor:** $V$ **adelanta** a $I$ en 90° (multiplicar por $j$ rota +90°).
- **Capacitor:** $V$ **atrasa** a $I$ en 90° (dividir por $j$ rota −90°).

## Impedancia

Las tres relaciones tienen la misma forma que la ley de Ohm:

$$V = Z\,I$$

donde $Z$ es la **impedancia** del elemento:

$$Z_R = R, \qquad Z_L = j\omega L, \qquad Z_C = \frac{1}{j\omega C} = -\frac{j}{\omega C}$$

La impedancia se mide en **ohmios** (es un cociente voltaje/corriente), pero en general es **compleja**:

$$Z = R + jX$$

| Parte | Nombre | En R | En L | En C |
|---|---|---|---|---|
| $\mathrm{Re}\lbrace Z\rbrace = R$ | Resistencia | $R$ | 0 | 0 |
| $\mathrm{Im}\lbrace Z\rbrace = X$ | Reactancia | 0 | $\omega L$ | $-\dfrac{1}{\omega C}$ |

Inductores y capacitores son **puramente reactivos**. Además, su impedancia **depende de la frecuencia**:

- a frecuencias **bajas** ($\omega \to 0$), $Z_L \to 0$ (corto) y $\lvert Z_C\rvert \to \infty$ (abierto), como en DC;
- a frecuencias **altas** ($\omega \to \infty$), $\lvert Z_L\rvert \to \infty$ (abierto) y $Z_C \to 0$ (corto).

Esta dependencia de la frecuencia es la base de los **filtros**, como los de un ecualizador o el *crossover* de un parlante (Capítulo 5).

> **Admitancia.** También se usa $I = Y\,V$, con $Y = 1/Z$ (en siemens, S). Su parte real es la **conductancia** y su parte imaginaria la **susceptancia**.

> **Ejemplo 1 (impedancias).** A $\omega = 4$ rad/s: un capacitor de 1/8 F tiene $Z_C = \dfrac{1}{j4 \cdot 1/8} = \dfrac{1}{j0{,}5} = -j2\,\Omega$, y un inductor de 0,5 H tiene $Z_L = j4 \cdot 0{,}5 = j2\,\Omega$.
>
> El mismo capacitor a $\omega = 40$ rad/s tendría $-j0{,}2\,\Omega$: diez veces más frecuencia, diez veces menos reactancia.

## El método fasorial

Para calcular la respuesta en estado estacionario de un circuito LTI **disipativo** con fuentes cosinusoidales **de la misma frecuencia** $\omega$:

1. **Construye el circuito fasorial:** reemplaza cada inductor por $j\omega L$, cada capacitor por $1/(j\omega C)$ y cada señal (fuentes e incógnitas) por su fasor.
2. **Plantea KVL y KCL con fasores**, usando $V = ZI$ en cada elemento.
3. **Resuelve** las ecuaciones algebraicas para los fasores desconocidos.
4. **Vuelve al tiempo:** cada fasor $\lvert X\rvert\angle\theta$ corresponde a $\lvert X\rvert\cos(\omega t + \theta)$.

Como $V = ZI$ tiene la misma forma que $v = Ri$, el paso 2 produce ecuaciones **algebraicas** (no diferenciales), igual que en el análisis de circuitos resistivos. Por eso **todas las técnicas del [Capítulo 2](C02-Indice)** siguen valiendo con impedancias: serie y paralelo, divisores, transformación de fuentes, superposición, nodos, mallas, Thevenin y Norton.

![Circuito en el tiempo y su circuito fasorial](Capitulo-04/images/fig06_ejemplo_metodo_fasorial.svg)

> **Ejemplo 2 (método fasorial completo).** Una fuente de corriente $2\cos(4t)$ A alimenta en paralelo un capacitor de 1/8 F y una rama con un resistor de 2 Ω en serie con un inductor de 0,5 H. Calcula $v(t)$, $i_1(t)$ e $i_2(t)$.
>
> **Paso 1.** Con $\omega = 4$ rad/s: la fuente tiene fasor 2 A, el capacitor $-j2\,\Omega$ y la rama RL $2 + j2\,\Omega$ (figura b).
>
> **Paso 2.** Las dos ramas están en paralelo:
>
> $$Z_p = \frac{(-j2)(2 + j2)}{(-j2) + (2 + j2)} = \frac{4 - j4}{2} = 2 - j2\,\Omega$$
>
> **Paso 3.**
>
> $$V = 2 \cdot Z_p = 4 - j4 = 5{,}66\angle -45^\circ\ \text{V}$$
>
> $$I_1 = \frac{V}{-j2} = 2 + j2 = 2{,}83\angle 45^\circ\ \text{A}, \qquad I_2 = \frac{V}{2 + j2} = -j2 = 2\angle -90^\circ\ \text{A}$$
>
> Comprobación por KCL: $I_1 + I_2 = 2 + j2 - j2 = 2$ A ✔.
>
> **Paso 4.**
>
> $$v(t) = 5{,}66\cos(4t - 45^\circ)\ \text{V}, \quad i_1(t) = 2{,}83\cos(4t + 45^\circ)\ \text{A}, \quad i_2(t) = 2\cos(4t - 90^\circ)\ \text{A}$$
>
> Observa que $\lvert I_1\rvert + \lvert I_2\rvert = 4{,}83$ A es mayor que los 2 A de la fuente: las corrientes de las ramas están desfasadas y se cancelan en parte.

---

← [Anterior: Fasores](C04-1-Fasores) | [Índice del Cap. 4](C04-Indice) | [Siguiente: Análisis en estado estacionario →](C04-3-Analisis-en-estado-estacionario)
