# Cap. 6 · 1. Señales periódicas y series de Fourier

← [Índice del Cap. 6](C06-Indice) | [Siguiente: Coeficientes de Fourier →](C06-2-Coeficientes-de-Fourier)

## ¿Por qué este capítulo?

En el [Capítulo 5](C05-4-Entradas-multifrecuencia) vimos que, si la entrada de un sistema LTI es una **suma de cosinusoides**, basta evaluar $H(\omega)$ en cada frecuencia y sumar. Este capítulo da el paso que faltaba: **toda señal periódica** de las que se generan en un laboratorio (cuadrada, triangular, diente de sierra, pulsos, la forma de onda de un instrumento musical…) se puede escribir como una suma de cosinusoides. Esa suma es la **serie de Fourier**.

```mermaid
flowchart LR
    A["Señal periódica f(t)"] --> B["Serie de Fourier<br/>suma de armónicos"]
    B --> C["Cada armónico pasa<br/>por H(nωo)"]
    C --> D["Salida periódica y(t)"]
```

## Señales periódicas

Una señal $f(t)$ es **periódica** si existe un retardo $t_o$ tal que

$$f(t - t_o) = f(t)\quad\text{para todo } t$$

El menor valor positivo de $t_o$ que cumple esto es el **periodo** $T$. La gráfica de una señal periódica es la repetición infinita de un mismo patrón de duración $T$.

- **Frecuencia fundamental:** $\omega_o = \dfrac{2\pi}{T}$ (rad/s), o bien $f_o = 1/T$ (Hz).
- **Armónicos:** las frecuencias $n\omega_o$, con $n = 1, 2, 3, \ldots$ El término con $n = 1$ es la **fundamental** y el de frecuencia $n\omega_o$ es el **n-ésimo armónico**.
- $e^{jn\omega_o t}$ tiene periodo $\dfrac{2\pi}{n\omega_o} = \dfrac{T}{n}$: cabe exactamente $n$ veces en un periodo $T$.

> **Conexión con acústica.** Una nota musical sostenida es (casi) periódica: su fundamental fija la **altura** (por ejemplo, La4 = 440 Hz) y la proporción entre armónicos determina el **timbre**. Un violín y una flauta tocando la misma nota tienen la misma $f_o$ pero distintos coeficientes de Fourier.

## Las tres formas de la serie de Fourier

Una señal $f(t)$ de periodo $T = 2\pi/\omega_o$ se puede escribir de tres maneras equivalentes:

| Forma | Serie | Coeficientes |
|---|---|---|
| Exponencial | $f(t) = \sum_{n=-\infty}^{\infty} F_n e^{jn\omega_o t}$ | $F_n = \dfrac{1}{T}\int_T f(t)e^{-jn\omega_o t}\,dt$ |
| Trigonométrica | $f(t) = \dfrac{a_0}{2} + \sum_{n=1}^{\infty}\big(a_n\cos(n\omega_o t) + b_n\sin(n\omega_o t)\big)$ | $a_n = F_n + F_{-n}$, $\;b_n = j(F_n - F_{-n})$ |
| Compacta ($f$ real) | $f(t) = \dfrac{c_0}{2} + \sum_{n=1}^{\infty} c_n\cos(n\omega_o t + \theta_n)$ | $c_n = 2\lvert F_n\rvert$, $\;\theta_n = \angle F_n$ |

Ideas clave:

- El término constante es la **componente DC** (el valor medio): $F_0 = \dfrac{a_0}{2} = \dfrac{c_0}{2}$. Si es cero, la señal tiene **media cero**.
- Si $f(t)$ es **real**, sus coeficientes tienen **simetría conjugada**: $F_{-n} = F_n^{\ast}$. Por eso $\lvert F_{-n}\rvert = \lvert F_n\rvert$ y $\angle F_{-n} = -\angle F_n$ (lo mismo que $H(\omega)$ en el [Capítulo 5](C05-2-Propiedades-de-H)).
- La forma compacta sale de juntar cada par $F_n e^{jn\omega_o t} + F_{-n}e^{-jn\omega_o t} = 2\lvert F_n\rvert\cos(n\omega_o t + \angle F_n)$. Es la más intuitiva: una amplitud y una fase por armónico.
- La forma exponencial necesita **un solo** conjunto de coeficientes y es la más cómoda para calcular respuestas de sistemas LTI.

## ¿Cuándo una suma de cosinusoides es periódica?

Una suma $\sum_k c_k\cos(\omega_k t + \theta_k)$ es periódica **solo si** todas sus frecuencias son múltiplos enteros de una misma $\omega_o$, es decir, si todas las razones $\omega_k/\omega_m$ son **números racionales**. En ese caso, $\omega_o$ es el **mayor** número cuyos múltiplos enteros coinciden con todas las $\omega_k$ (el "máximo común divisor" de las frecuencias).

![Suma periódica y suma no periódica](Capitulo-06/images/fig01_periodica_vs_no.svg)

> **Ejemplo 1 (periodo de una suma).** $f(t) = 3 + 2\cos(6t) - \sin(9t)$.
>
> Las frecuencias 6 y 9 rad/s son múltiplos de 3 rad/s (6 = 2·3 y 9 = 3·3), y 3 es el mayor número que lo cumple. Entonces $\omega_o = 3$ rad/s y $T = 2\pi/3 \approx 2{,}09$ s. Ojo: la frecuencia fundamental **no tiene por qué estar presente** en la señal; aquí solo aparecen el 2.º y el 3.er armónico.

> **Ejemplo 2 (suma no periódica).** $g(t) = \cos(2t) + \cos(2\sqrt2\,t)$ no es periódica: la razón $\dfrac{2\sqrt2}{2} = \sqrt2$ es irracional, así que el patrón nunca se repite exactamente (figura de arriba).

> **Ejemplo 3 (frecuencias con π).** $h(t) = \cos(6\pi t) + 5\sin(15\pi t)$.
>
> $6\pi = 2\cdot 3\pi$ y $15\pi = 5\cdot 3\pi$, así que $\omega_o = 3\pi$ rad/s y $T = \dfrac{2\pi}{3\pi} = \dfrac23$ s.

> **Ejemplo 4 (leer los coeficientes sin integrar).** Encuentra las tres formas de la serie de $f(t) = 2 + 4\cos(3t) + 6\sin(6t)$.
>
> Aquí $\omega_o = 3$ rad/s. Usando las fórmulas de Euler:
>
> $$f(t) = 2 + 2e^{j3t} + 2e^{-j3t} + \frac{6}{2j}\big(e^{j6t} - e^{-j6t}\big)$$
>
> - **Exponencial:** $F_0 = 2$, $F_{\pm1} = 2$, $F_2 = -j3$, $F_{-2} = j3$; los demás son cero. Se cumple $F_{-n} = F_n^{\ast}$ ✔.
> - **Trigonométrica:** $a_0 = 4$, $a_1 = 4$, $b_2 = j(F_2 - F_{-2}) = j(-j6) = 6$.
> - **Compacta:** $c_0 = 4$, $c_1 = 4$ con $\theta_1 = 0$, $c_2 = 2\lvert -j3\rvert = 6$ con $\theta_2 = -90^\circ$, es decir, $f(t) = 2 + 4\cos(3t) + 6\cos(6t - 90^\circ)$.
>
> Cuando la señal ya es una suma finita de senos y cosenos, **no hace falta integrar**: basta reescribirla.

---

← [Índice del Cap. 6](C06-Indice) | [Siguiente: Coeficientes de Fourier →](C06-2-Coeficientes-de-Fourier)
