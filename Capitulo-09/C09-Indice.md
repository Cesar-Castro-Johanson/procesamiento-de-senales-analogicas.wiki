# Capítulo 9 — Convolución, impulso, muestreo y reconstrucción

← [Inicio](Home) | [Capítulo anterior](C08-Indice) | [Empezar: Convolución →](C09-1-Convolucion)

Repaso del Capítulo 9 del libro (*Convolution, Impulse, Sampling, and Reconstruction*). Hasta ahora los sistemas LTI se describían en frecuencia, con $H(\omega)$. Este capítulo da la descripción equivalente **en el tiempo**: la salida es la **convolución** de la entrada con la **respuesta al impulso** $h(t)$. Además, presenta el **impulso** $\delta(t)$, extiende la transformada de Fourier a **señales de potencia** (cosenos, escalones, señales periódicas) y explica el **muestreo**: el criterio de Nyquist, el aliasing y cómo un conversor D/A reconstruye la señal, que es la base del audio digital.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Convolución](C09-1-Convolucion) | Definición, convolución ↔ producto en frecuencia, propiedades (inicio, fin, ancho), convoluciones frecuentes |
| [2. Convolución gráfica](C09-2-Convolucion-grafica) | Reflejar, desplazar, multiplicar e integrar; exponenciales, pulso por un RC, trapecio, promedio móvil |
| [3. El impulso δ(t)](C09-3-El-impulso) | El impulso como límite, tabla de propiedades, derivadas con saltos, respuesta al impulso, reverberación por convolución |
| [4. Señales de potencia](C09-4-Senales-de-potencia) | Transformadas de constantes, cosenos, escalones, señales periódicas y trenes de impulsos; resolución de un analizador |
| [5. Muestreo y reconstrucción](C09-5-Muestreo-y-reconstruccion) | Criterio de Nyquist, fórmula de reconstrucción, aliasing, conversores A/D y D/A, audio digital |
| [6. Formulario y autoevaluación](C09-6-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Y(ω) = H(ω)·F(ω)<br/>(Cap. 7)"] --> B["Convolución<br/>y = h * f"]
    B --> C["Convolución gráfica<br/>y propiedades"]
    B --> D["Impulso δ(t)<br/>δ * f = f"]
    D --> E["Respuesta al impulso<br/>h(t) ↔ H(ω)"]
    D --> F["Transformada de<br/>señales de potencia"]
    F --> G["Tren de impulsos"]
    G --> H["Muestreo y<br/>criterio de Nyquist"]
    H --> I["Reconstrucción<br/>y aliasing"]
    E --> J["Cap. 10: estabilidad<br/>y causalidad"]
```

## Ruta de estudio sugerida

1. Entiende la convolución como promedio ponderado y memoriza sus propiedades de inicio, fin y ancho ([página 1](C09-1-Convolucion)).
2. Practica la convolución gráfica dibujando siempre $h(\tau)$ y $f(t - \tau)$ antes de integrar ([página 2](C09-2-Convolucion-grafica)).
3. Domina las propiedades del impulso, sobre todo el cribado y el muestreo, y aprende a derivar señales con saltos ([página 3](C09-3-El-impulso)).
4. Aprende los pares de señales de potencia ([página 4](C09-4-Senales-de-potencia)).
5. Entiende el muestreo dibujando el espectro repetido y calcula algunas frecuencias alias ([página 5](C09-5-Muestreo-y-reconstruccion)); termina con la [autoevaluación](C09-6-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 8](C08-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 10 →](C10-Indice)
