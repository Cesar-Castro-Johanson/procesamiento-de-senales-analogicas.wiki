# Cap. 11 · 1. La transformada de Laplace

← [Índice del Cap. 11](C11-Indice) | [Siguiente: Propiedades →](C11-2-Propiedades-de-Laplace)

## Motivación: generalizar H(ω)

En el [Capítulo 10](C10-2-Estabilidad-BIBO) vimos que muchos sistemas importantes (integradores, resonadores sin pérdidas, sistemas inestables) **no tienen** respuesta en frecuencia $H(\omega)$. La transformada de Laplace resuelve el problema.

Si a un sistema LTIC se le aplica $f(t) = e^{st}$, con $s$ un número complejo cualquiera:

$$y(t) = h(t) \ast e^{st} = \int h(\tau)e^{s(t - \tau)}d\tau = e^{st}\int_{0^-}^{\infty}h(\tau)e^{-s\tau}d\tau$$

> $$e^{st} \;\longrightarrow\; \text{LTIC} \;\longrightarrow\; \hat H(s)\,e^{st}, \qquad \hat H(s) = \int_{0^-}^{\infty}h(t)\,e^{-st}\,dt$$

$\hat H(s)$ es la **transformada de Laplace** de $h(t)$ y la **función de transferencia** del sistema. El límite inferior es $0^-$ (justo antes de $t = 0$), para incluir un posible impulso en $t = 0$.

- Con $s = j\omega$: $\hat H(j\omega) = H(\omega)$. **La respuesta en frecuencia es la función de transferencia evaluada en el eje $j\omega$**, cuando ambas existen.
- Con $s = \sigma + j\omega$, la integral contiene el factor $e^{-\sigma t}$, que "amortigua" a $h(t)$. Por eso $\hat H(s)$ existe para muchos sistemas inestables. Por ejemplo, $h = e^{t}u(t)$ no tiene $H(\omega)$, pero $\hat H(s)$ existe para $\sigma > 1$.

> **Notación.** Como el libro, usamos el "sombrero" $\hat H(s)$ para distinguir la transformada de Laplace de la de Fourier, $H(\omega)$.

## El plano s

La variable $s = \sigma + j\omega$ vive en el **plano $s$**: el eje horizontal es la parte real $\sigma$ y el vertical la parte imaginaria $\omega$.

- **Región de convergencia (ROC):** el conjunto de valores de $s$ donde la integral converge.
- **Polos:** los valores de $s$ donde $\lvert\hat H(s)\rvert \to \infty$. Se marcan con $\times$.
- **Ceros:** los valores de $s$ donde $\hat H(s) = 0$. Se marcan con $\circ$.

> **Regla de la ROC.** Para las señales causales de este curso, la ROC es todo el semiplano **a la derecha del polo más a la derecha** (sin contar un posible polo en el infinito).

> **Ejemplo 1.** Calcula la transformada de $h(t) = e^{2t}u(t)$.
>
> $$\hat H(s) = \int_0^{\infty}e^{2t}e^{-st}dt = \left.\frac{e^{(2 - s)t}}{2 - s}\right\rvert_0^{\infty} = \frac{0 - 1}{2 - s} = \frac{1}{s - 2}$$
>
> El término $e^{(2 - s)t} = e^{(2 - \sigma)t}e^{-j\omega t}$ tiende a cero solo si $\sigma > 2$. La ROC es $\sigma > 2$ y hay un polo en $s = 2$.

> **Ejemplo 2.** $f(t) = e^{-3t}u(t) - e^{-t}u(t)$:
>
> $$\hat F(s) = \frac{1}{s + 3} - \frac{1}{s + 1} = \frac{-2}{(s + 1)(s + 3)}$$
>
> El primer término exige $\sigma > -3$ y el segundo $\sigma > -1$. La ROC es la **intersección**, $\sigma > -1$: a la derecha del polo más a la derecha.

![Plano s, polos y regiones de convergencia](Capitulo-11/images/fig01_plano_s_y_roc.svg)

> **Ejemplo 3 (impulso y derivador).** $\delta(t) \leftrightarrow 1$ (por cribado), con ROC = todo el plano y sin polos. $\delta'(t) \leftrightarrow s$, con un polo "en el infinito" ($\lvert s\rvert \to \infty$).

> **Ejemplo 4 (pulso).** $q(t) = u(t) - u(t - 2)$, un pulso de 0 a 2 s:
>
> $$\hat Q(s) = \int_0^2 e^{-st}dt = \frac{1 - e^{-2s}}{s}$$
>
> Aunque aparece $s$ en el denominador, **$s = 0$ no es un polo**: por L'Hôpital, $\hat Q(s) \to 2$ (el área del pulso) cuando $s \to 0$. Las señales de duración finita no tienen polos finitos.

## Tabla de pares (señales causales)

| # | $h(t)$ | $\hat H(s)$ | # | $h(t)$ | $\hat H(s)$ |
|---|---|---|---|---|---|
| 1 | $\delta(t)$ | $1$ | 7 | $\delta'(t)$ | $s$ |
| 2 | $e^{pt}u(t)$ | $\frac{1}{s - p}$ | 8 | $u(t)$ | $\frac{1}{s}$ |
| 3 | $t\,e^{pt}u(t)$ | $\frac{1}{(s - p)^2}$ | 9 | $t\,u(t)$ | $\frac{1}{s^2}$ |
| 4 | $t^n e^{pt}u(t)$ | $\frac{n!}{(s - p)^{n+1}}$ | 10 | $t^n u(t)$ | $\frac{n!}{s^{n+1}}$ |
| 5 | $\cos(\omega_o t)u(t)$ | $\frac{s}{s^2 + \omega_o^2}$ | 11 | $\sin(\omega_o t)u(t)$ | $\frac{\omega_o}{s^2 + \omega_o^2}$ |
| 6 | $e^{-\alpha t}\cos(\omega_d t)u(t)$ | $\frac{s + \alpha}{(s + \alpha)^2 + \omega_d^2}$ | 12 | $e^{-\alpha t}\sin(\omega_d t)u(t)$ | $\frac{\omega_d}{(s + \alpha)^2 + \omega_d^2}$ |

$p$ puede ser complejo; $n$ es un entero no negativo. En cada caso, la ROC es el semiplano a la derecha de los polos.

## Estabilidad BIBO a partir de los polos

Una señal causal y absolutamente integrable solo puede tener polos en el **semiplano izquierdo** (LHP, $\sigma < 0$), porque su $H(\omega) = \hat H(j\omega)$ debe existir y ser acotada. Por eso el criterio del Capítulo 10 se puede reformular así:

> Un sistema LTIC con función de transferencia racional (simplificada) es **BIBO estable si y solo si todos sus polos están en el semiplano izquierdo** ($\sigma < 0$).

Cada polo produce un **modo** en $h(t)$, y su posición dice cómo se comporta:

![Posición de los polos y forma de la respuesta](Capitulo-11/images/fig03_polos_y_modos.svg)

| Ubicación del polo | Modo en $h(t)$ | ¿Estable? |
|---|---|---|
| Real negativo, $p = -a$ | $e^{-at}$: decae | sí |
| Par complejo en el LHP, $-\alpha \pm j\omega_d$ | $e^{-\alpha t}\cos(\omega_d t + \theta)$: oscilación amortiguada | sí |
| En el eje $j\omega$ (incluido $s = 0$) | constante u oscilación sostenida | no |
| En el RHP ($\sigma > 0$) | crece exponencialmente | no |

> **Ejemplo 5 (clasificar sistemas).**
>
> | $h(t)$ | $\hat H(s)$ | Polos | ¿Estable? |
> |---|---|---|---|
> | $3u(t)$ | $\frac{3}{s}$ | $0$ | no (eje $j\omega$) |
> | $e^{-2t}u(t) + e^{t}u(t)$ | $\frac{2s + 1}{(s + 2)(s - 1)}$ | $-2$, $1$ | no ($s = 1$ en el RHP) |
> | $e^{-2t}\cos(3t)u(t)$ | $\frac{s + 2}{(s + 2)^2 + 9}$ | $-2 \pm j3$ | sí |
> | $\cos(4t)u(t)$ | $\frac{s}{s^2 + 16}$ | $\pm j4$ | no (eje $j\omega$) |
> | $t\,e^{-t}u(t)$ | $\frac{1}{(s + 1)^2}$ | $-1$ (doble) | sí |
> | $\delta'(t)$ | $s$ | $\infty$ | no |

Para el tercer sistema, la figura muestra $\lvert\hat H(s)\rvert$ como una "carpa" sostenida por dos postes (los polos) y "clavada" al piso en el cero. El corte de esa superficie sobre el eje $j\omega$ es $\lvert H(\omega)\rvert$:

![Superficie |H(s)| y respuesta en frecuencia](Capitulo-11/images/fig02_superficie_y_respuesta.svg)

> **Conexión con acústica.** Los polos cerca del eje $j\omega$ producen picos agudos en $\lvert H(\omega)\rvert$ y oscilaciones que tardan en apagarse. Una campana, una cuerda o un modo de una sala se modelan con pares de polos $-\alpha \pm j\omega_d$: $\omega_d$ es la frecuencia del modo y $\alpha$ su amortiguamiento. Por ejemplo, con $\alpha = 0{,}5$ s⁻¹ el modo decae a $e^{-1}$ en 2 s.

---

← [Índice del Cap. 11](C11-Indice) | [Siguiente: Propiedades →](C11-2-Propiedades-de-Laplace)
