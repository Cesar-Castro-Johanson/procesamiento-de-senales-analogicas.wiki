# Cap. 10 · 2. Estabilidad BIBO

← [Anterior: Respuesta al impulso](C10-1-Respuesta-al-impulso) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Causalidad y sistemas LTIC →](C10-3-Causalidad-y-sistemas-LTIC)

## Entradas acotadas, salidas acotadas

Si la salida de un circuito crece sin límite, ocurre una de dos cosas: algún componente se quema o la salida se **satura** en el voltaje de alimentación (un efecto no lineal). En ambos casos el circuito deja de hacer lo que se diseñó.

Por eso se busca que los sistemas sean **BIBO estables** (*bounded input, bounded output*): **toda** entrada acotada, $\lvert f(t)\rvert \leq \alpha < \infty$, debe producir una salida acotada, $\lvert y(t)\rvert \leq \beta < \infty$. Si existe **al menos una** entrada acotada que produce una salida no acotada, el sistema es **inestable**.

- Señales acotadas: $e^{-t}u(t)$, $u(t)$, $e^{-\lvert t\rvert}$, $\cos(2t)$, $e^{j3t}$ (todas con $\lvert f\rvert \leq 1$).
- Señales no acotadas: $e^{-t}$ (para $t \to -\infty$), $t\,u(t)$, $e^{t}u(t)$.

## Criterio de estabilidad BIBO

> Un sistema LTI es **BIBO estable si y solo si** su respuesta al impulso es **absolutamente integrable**:
>
> $$\int_{-\infty}^{\infty}\lvert h(t)\rvert\,dt < \infty$$

**Suficiencia.** Con la desigualdad triangular:

$$\lvert y(t)\rvert = \left\lvert\int h(\tau)f(t - \tau)d\tau\right\rvert \leq \int\lvert h(\tau)\rvert\lvert f(t - \tau)\rvert d\tau \leq \lvert f\rvert_{\max}\int\lvert h(\tau)\rvert d\tau = \gamma\,\lvert f\rvert_{\max}$$

Si $\gamma = \int\lvert h\rvert < \infty$, toda entrada acotada da una salida acotada, con $\lvert y\rvert_{\max} \leq \gamma\lvert f\rvert_{\max}$.

**Necesidad.** Si $\int\lvert h\rvert = \infty$, la entrada acotada $f(t) = \mathrm{sgn}\big(h(-t)\big)$ (que solo vale ±1) da

$$y(0) = \int h(\tau)\,\mathrm{sgn}\big(h(\tau)\big)d\tau = \int\lvert h(\tau)\rvert d\tau = \infty$$

## Ejemplos

![Respuestas al impulso estables e inestables](Capitulo-10/images/fig02_estables_e_inestables.svg)

| $h(t)$ | $\int\lvert h\rvert dt$ | ¿Estable? | Entrada acotada que lo "rompe" |
|---|---|---|---|
| $4e^{-2t}u(t)$ | 2 | sí | — |
| $e^{-\lvert t\rvert}$ | 2 | sí | — |
| $\mathrm{rect}\left(\frac{t - 3}{2}\right)$ | 2 | sí | — |
| $t\,e^{-t}u(t)$ | 1 | sí | — |
| $2\delta(t) - 6e^{-3t}u(t)$ | — (contiene $\delta$) | sí: $y = 2f - 6e^{-3t}u \ast f$, y $\int 6e^{-3t}dt = 2$ | — |
| $3\delta(t - 1)$ | — | sí: $y = 3f(t - 1)$ | — |
| $u(t - 2)$ | ∞ | no | $f = u(t)$ da $y = (t - 2)u(t - 2)$ |
| $e^{0{,}5t}u(t)$ | ∞ | no | $f = u(t)$ da $2(e^{0{,}5t} - 1)u(t)$ |
| $\sin(3t)u(t)$ | ∞ | no | $f = \sin(3t)u(t)$ (ver figura de abajo) |
| $\mathrm{sinc}(4t)$ | ∞ | no | $f = \mathrm{sgn}(\mathrm{sinc}(4t))$ |
| $\delta'(t)$ (derivador) | — | no: $y = f'(t)$ | $f = u(t)$ da $y = \delta(t)$ |

Cuando $h$ contiene impulsos, el criterio no se aplica directamente y se analiza la salida a partir de su expresión.

> **Ejemplo 1 (cota de la salida).** Con $h(t) = 4e^{-2t}u(t)$, $\gamma = \int_0^{\infty}4e^{-2t}dt = 2$. Si la entrada nunca supera 5 V, la salida nunca supera $2\times 5 = 10$ V.

> **Ejemplo 2 (un $h$ acotado puede ser inestable).** $h(t) = \sin(3t)u(t)$ es la respuesta al impulso de un **resonador sin pérdidas** (por ejemplo, un LC ideal). $h$ nunca supera 1, pero no es absolutamente integrable. Si se excita en su frecuencia de resonancia con $f(t) = \sin(3t)u(t)$:
>
> $$y(t) = \int_0^t\sin(3\tau)\sin\big(3(t - \tau)\big)d\tau = \frac{\sin(3t) - 3t\cos(3t)}{6}\,u(t)$$
>
> La amplitud crece como $t/2$, sin límite:
>
> ![Resonador sin pérdidas excitado en resonancia](Capitulo-10/images/fig03_resonador_inestable.svg)
>
> Es lo que se anticipó en el [Capítulo 5](C05-5-Sistemas-resonantes-y-no-disipativos): sin resistencia, la respuesta en resonancia no tiene límite.

> **Conexión con acústica: el acople (efecto Larsen).** Un micrófono cerca del altavoz que lo amplifica forma un sistema realimentado. Si la ganancia del lazo llega a 1 en alguna frecuencia, el sistema se vuelve **inestable**: un pequeño ruido crece hasta que el amplificador satura, y se oye el clásico pitido. Los ecualizadores y supresores de acople buscan mantener la ganancia del lazo por debajo de 1 en todas las frecuencias.

## Observaciones importantes

1. **El criterio es la integrabilidad absoluta, no la acotación de $h$.** $u(t - 2)$ y $\sin(3t)u(t)$ son acotadas, y aun así los sistemas son inestables.
2. **Todo sistema BIBO estable tiene $H(\omega)$ bien definida**, porque la integrabilidad absoluta garantiza que exista la transformada ([Capítulo 7](C07-1-Transformada-de-Fourier)).
3. **Lo contrario no se cumple.** $h(t) = \mathrm{sinc}(4t)$ tiene $H(\omega) = \frac{\pi}{4}\mathrm{rect}\left(\frac{\omega}{8}\right)$ (un pasabajos ideal), pero no es absolutamente integrable: es inestable.
4. **Muchos sistemas importantes son inestables:** el integrador ideal ($h = u(t)$) y el derivador ideal ($h = \delta'(t)$). Para analizarlos en frecuencia se usa la transformada de Laplace (Capítulo 11). En la práctica, se aproximan con sistemas estables (diseño de filtros, Capítulo 12).

---

← [Anterior: Respuesta al impulso](C10-1-Respuesta-al-impulso) | [Índice del Cap. 10](C10-Indice) | [Siguiente: Causalidad y sistemas LTIC →](C10-3-Causalidad-y-sistemas-LTIC)
