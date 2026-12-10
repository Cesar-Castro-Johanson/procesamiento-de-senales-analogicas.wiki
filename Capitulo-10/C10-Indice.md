# Capítulo 10 — Respuesta al impulso, estabilidad, causalidad y sistemas LTIC

← [Inicio](Home) | [Capítulo anterior](C09-Indice) | [Empezar: Respuesta al impulso →](C10-1-Respuesta-al-impulso)

Repaso del Capítulo 10 del libro (*Impulse Response, Stability, Causality, and LTIC Systems*). La respuesta al impulso $h(t)$ del Capítulo 9 resulta ser la descripción más completa de un sistema LTI. La fórmula $y = h \ast f$ vale incluso cuando $H(\omega)$ no existe, y basta mirar $h(t)$ para responder dos preguntas prácticas: ¿el sistema es **estable** (no "se dispara")? ¿es **causal** (se puede construir en tiempo real)? El capítulo termina con los modelos no causales y las **líneas de retardo**.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Respuesta al impulso](C10-1-Respuesta-al-impulso) | Cómo medir $h(t)$, respuesta al escalón, validez general de $y = h \ast f$, cómo reconocer un sistema LTI, de $h$ a $H$ |
| [2. Estabilidad BIBO](C10-2-Estabilidad-BIBO) | Criterio $\int\lvert h\rvert < \infty$ y su demostración, tabla de sistemas estables e inestables, resonador sin pérdidas, acople acústico |
| [3. Causalidad y sistemas LTIC](C10-3-Causalidad-y-sistemas-LTIC) | Criterio $h(t) = 0$ para $t < 0$, señales causales, filtros ideales no causales, sistemas no LTI, clasificación |
| [4. Modelos no causales y líneas de retardo](C10-4-Modelos-no-causales-y-lineas-de-retardo) | Usos de los modelos no causales, cables coaxiales, retardos acústicos, eco y filtro peine |
| [5. Formulario y autoevaluación](C10-5-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Respuesta al impulso h(t)"] --> B["y = h ∗ f<br/>(aunque no exista H)"]
    A --> C["Medición:<br/>h = dg/dt"]
    A --> D["Estabilidad BIBO<br/>∫ abs(h) dt finita"]
    A --> E["Causalidad<br/>h = 0 para t menor que 0"]
    D --> F["Sistemas LTIC<br/>estables = realizables"]
    E --> F
    E --> G["Modelos no causales<br/>filtros ideales, imágenes, DSP"]
    A --> H["Líneas de retardo<br/>K·δ(t − to)"]
    F --> I["Cap. 11: transformada<br/>de Laplace"]
```

## Ruta de estudio sugerida

1. Practica obtener $h(t)$ derivando respuestas al escalón y detecta cuándo $h$ contiene un impulso ([página 1](C10-1-Respuesta-al-impulso)).
2. Aplica el criterio de estabilidad a muchas $h(t)$ y, para cada inestable, busca una entrada acotada que la "rompa" ([página 2](C10-2-Estabilidad-BIBO)).
3. Revisa la causalidad mirando si $h(t)$ se "adelanta" a $t = 0$ ([página 3](C10-3-Causalidad-y-sistemas-LTIC)).
4. Relaciona las líneas de retardo con el eco y el filtro peine ([página 4](C10-4-Modelos-no-causales-y-lineas-de-retardo)); termina con la [autoevaluación](C10-5-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 9](C09-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 11 →](C11-Indice)
