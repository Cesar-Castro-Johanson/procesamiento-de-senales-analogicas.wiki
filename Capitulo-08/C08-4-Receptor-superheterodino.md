# Cap. 8 · 4. Receptor AM superheterodino

← [Anterior: Detección de envolvente](C08-3-Deteccion-de-envolvente) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Formulario y autoevaluación →](C08-5-Formulario-y-autoevaluacion)

## El problema: elegir una emisora

La antena recibe decenas de emisoras a la vez, cada una en su propio canal de 10 kHz:

![Una parte de la banda de AM](Capitulo-08/images/fig10_banda_am.svg)

Para quedarse con una, haría falta un filtro pasabanda **sintonizable** de 10 kHz de ancho, centrado en cualquier frecuencia entre 540 y 1700 kHz. La razón ancho de banda / frecuencia central es $B/f = 10/1000 = 1\ \%$ o menos, y un filtro tan angosto **y además variable** es muy difícil y caro de construir.

## La solución: llevar la emisora a una frecuencia fija

Se usa un **filtro de frecuencia intermedia (FI)** de frecuencia **fija**, $f_{IF} = 455$ kHz, y se **heterodina** la emisora deseada hacia esa frecuencia, mezclándola con un **oscilador local** (LO):

```mermaid
flowchart LR
    A["r(t)"] --> M(("×"))
    LO["Oscilador local<br/>cos(ωLO t)"] --> M
    M --> F["Filtro de FI<br/>centrado en ωIF"] --> D["Detector<br/>de envolvente"] --> S["Audio"]
```

Con $r(t) = f(t)\cos(\omega_c t)$ y la identidad $\cos a\cos b = \frac12\cos(b - a) + \frac12\cos(b + a)$:

$$m(t) = f(t)\cos(\omega_c t)\cos(\omega_{LO}t) = \frac12f(t)\cos\big((\omega_{LO} - \omega_c)t\big) + \frac12f(t)\cos\big((\omega_{LO} + \omega_c)t\big)$$

Eligiendo

> $$\omega_{LO} = \omega_c + \omega_{IF}$$

queda $m(t) = \frac12f(t)\cos(\omega_{IF}t) + \frac12f(t)\cos\big((2\omega_c + \omega_{IF})t\big)$: el mismo audio en **dos portadoras**. El filtro de FI deja pasar solo la primera, y el detector entrega una salida proporcional a $f(t)$ (o a $f + \alpha$).

**Para sintonizar otra emisora, solo se cambia la frecuencia del LO**; el filtro de FI no cambia nunca.

> **Ejemplo 1 (sintonizar).** Para una emisora en $f_c = 730$ kHz:
>
> - $f_{LO} = 730 + 455 = 1185$ kHz.
> - A la salida del mezclador hay componentes en $1185 - 730 = 455$ kHz (pasa por la FI) y en $1185 + 730 = 1915$ kHz (se elimina).
>
> Para otra emisora en 1290 kHz, $f_{LO} = 1745$ kHz.

> **Ejemplo 2 (la perilla de sintonía).** El LO es un oscilador LC con $\frac{1}{\sqrt{LC}} = 2\pi f_{LO}$: la perilla cambia la capacitancia. Para cubrir de 540 a 1700 kHz con $f_{LO} = f_c + 455$, el LO va de **995 a 2155 kHz**: una razón de frecuencias de 2,17. Como $f \propto 1/\sqrt C$, el capacitor variable debe cambiar en un factor $2{,}17^2 \approx 4{,}7$, algo fácil de construir.

## La emisora imagen

Hay un problema. Una **segunda** emisora con portadora en $\omega_c + 2\omega_{IF}$ también cae en la FI:

$$(\omega_c + 2\omega_{IF}) - \omega_{LO} = (\omega_c + 2\omega_{IF}) - (\omega_c + \omega_{IF}) = \omega_{IF}$$

Esa emisora se llama **emisora imagen** e **interfiere** con la deseada: las dos se oirían mezcladas.

> **Ejemplo 3.** Sintonizando 730 kHz (LO = 1185 kHz), la imagen está en $730 + 2\cdot 455 = 1640$ kHz, que está dentro de la banda de AM. Si hay una emisora ahí, $1640 - 1185 = 455$ kHz: cae justo en la FI.
>
> ![Emisora imagen y preselector](Capitulo-08/images/fig11_superheterodino_imagen.svg)

**Solución:** un **preselector**, un filtro pasabanda **antes** del mezclador, centrado en $\omega_c$ y sintonizado con la misma perilla que el LO. Como la deseada y la imagen están separadas $2f_{IF} = 910$ kHz, el preselector puede ser **ancho** (cualquier ancho de banda menor que unos 910 kHz sirve). Su razón $B/f$ es del orden del 100 %, así que es barato aunque sea variable. La selectividad fina (10 kHz) la da el filtro de FI, que es fijo.

## El receptor superheterodino completo

```mermaid
flowchart LR
    ANT["Antena"] --> PRE["Preselector<br/>H_RF(ω), en ωc"] --> RFA["Amplificador<br/>de RF"] --> MIX(("×"))
    LO["Oscilador local<br/>ωLO = ωc + ωIF"] --> MIX
    MIX --> IF["Filtro de FI<br/>455 kHz"] --> IFA["Amplificador<br/>de FI"] --> DET["Detector de<br/>envolvente"] --> AA["Amplificador<br/>de audio"] --> SP["Altavoz"]
    K["Perilla de sintonía"] -.-> PRE
    K -.-> LO
```

| Bloque | Función |
|---|---|
| Preselector | Elimina la emisora imagen (filtro ancho y sintonizable) |
| Amplificador de RF | Amplifica la señal débil de la antena |
| Mezclador + LO | Traslada la emisora deseada a 455 kHz |
| Filtro y amplificador de FI | Eliminan los canales vecinos (filtro fijo y selectivo) y dan la mayor parte de la ganancia |
| Detector de envolvente | Recupera $f(t) + \alpha$ |
| Amplificador de audio | Bloquea $\alpha$, ajusta el volumen y alimenta el altavoz |

## ¿Por qué FI baja y LO alto?

- **FI de 455 kHz (debajo de la banda de AM):** la razón $B/f_{IF} = 10/455 \approx 2{,}2\ \%$ es más grande que el 1 % que haría falta en la banda, y eso abarata el filtro de FI.
- **LO alto** ($\omega_{LO} = \omega_c + \omega_{IF}$) frente a **LO bajo** ($\omega_{LO} = \omega_c - \omega_{IF}$), que también funciona:

| Opción | Rango del LO | Razón de frecuencias | Razón de capacitancias |
|---|---|---|---|
| LO alto, $f_c + 455$ | 995 – 2155 kHz | 2,2 : 1 | ≈ 4,7 : 1 |
| LO bajo, $f_c - 455$ | 85 – 1245 kHz | 14,6 : 1 | ≈ 215 : 1 |

El LO alto requiere un oscilador mucho más fácil de construir.

> **Conexión con acústica.** El principio superheterodino (trasladar la banda de interés a una frecuencia fija donde está el filtro selectivo) también se usa en algunos analizadores de espectro de barrido: un LO que barre lleva cada frecuencia, por turno, a un filtro de FI fijo y angosto.

---

← [Anterior: Detección de envolvente](C08-3-Deteccion-de-envolvente) | [Índice del Cap. 8](C08-Indice) | [Siguiente: Formulario y autoevaluación →](C08-5-Formulario-y-autoevaluacion)
