# Cap. 5 · 5. Sistemas resonantes y no disipativos

← [Anterior: Entradas multifrecuencia](C05-4-Entradas-multifrecuencia) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Formulario y autoevaluación →](C05-6-Formulario-y-autoevaluacion)

## ¿Cuándo vale todo lo anterior?

Todas las reglas del capítulo describen la respuesta en **estado estacionario**: la que queda cuando la respuesta transitoria (la de "encendido") ya se apagó. Eso exige que el sistema sea **disipativo**, es decir, que tenga resistencia que convierta energía en calor. Así, cualquier energía que no venga de la entrada termina desapareciendo.

```mermaid
flowchart LR
    A["Sistema LTI"] --> B{"¿Disipativo?<br/>(tiene R)"}
    B -->|"sí"| C["El transitorio se apaga<br/>y H(ω) da la respuesta completa<br/>de estado estacionario"]
    B -->|"no (solo L y C)"| D["Oscilaciones que no decaen<br/>H(ω) puede ser infinito"]
```

## El RLC serie cuando R → 0

Considera un RLC serie con $L = 1$ H y $C = 1$ F, cuya entrada es el voltaje de la fuente y cuya salida es la corriente. La admitancia total es

$$H(\omega) = \frac{I}{V} = \frac{1}{R + j\omega + \frac{1}{j\omega}} = \frac{j\omega}{(1 - \omega^2) + j\omega R}$$

En la frecuencia de resonancia $\omega_0 = 1/\sqrt{LC} = 1$ rad/s, las reactancias del inductor y del capacitor se cancelan y queda

$$H(\omega_0) = \frac{1}{R}$$

| $R$ (Ω) | $\lvert H(\omega_0)\rvert$ (S) |
|---|---|
| 1 | 1 |
| 0,3 | 3,33 |
| 0,1 | 10 |
| 0,01 | 100 |
| 0 | ∞ |

![Respuesta del RLC serie al reducir R](Capitulo-05/images/fig11_resonancia_r_cero.svg)

Cuanto menor es la resistencia, más **alto y angosto** es el pico de resonancia. Con $R = 0$ el sistema es **no disipativo** (solo L y C): $H(\omega_0)$ es infinito y una entrada en $\omega_0$ haría crecer la corriente sin límite. En ese caso no existe un estado estacionario, y $H(\omega)$ no describe correctamente la respuesta en esa frecuencia.

> **Ejemplo.** Con $R = 0$ y $\omega = 0{,}5$ rad/s, $H(0{,}5) = \dfrac{j0{,}5}{1 - 0{,}25} = j0{,}667$, un valor finito. El problema aparece solo en $\omega_0$ y, además, cualquier oscilación natural del circuito a $\omega_0$ (provocada al encender la fuente) **nunca se apaga**. Por eso la salida real no es solo el término que predice $H$.

## Resumen práctico

- En circuitos reales siempre hay algo de resistencia (cables, bobinas, fuentes), así que los sistemas son disipativos y $H(\omega)$ funciona.
- Los modelos ideales con solo L y C son útiles, pero hay que tratarlos con cuidado cerca de la resonancia.
- Un sistema de **Q alto** (poca resistencia) tiene un pico agudo: es muy **selectivo** en frecuencia, que es lo que se busca en un sintonizador de radio. A cambio, su transitorio tarda más en apagarse.
- Más adelante en el libro, la **transformada de Laplace** y la **función de transferencia** $\hat H(s)$ permiten tratar la respuesta completa, transitorio incluido, y también los sistemas no disipativos.

> **Conexión con acústica.** Un resonador acústico (una cavidad de Helmholtz, una cuerda, la caja de un instrumento) se comporta como el RLC serie: la masa del aire o de la cuerda hace de inductor, la elasticidad hace de capacitor y la fricción o la radiación de sonido hacen de resistor. Con poco amortiguamiento, el pico de resonancia es alto y el sonido sigue sonando mucho tiempo después de la excitación.

---

← [Anterior: Entradas multifrecuencia](C05-4-Entradas-multifrecuencia) | [Índice del Cap. 5](C05-Indice) | [Siguiente: Formulario y autoevaluación →](C05-6-Formulario-y-autoevaluacion)
