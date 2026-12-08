# Capítulo 5 — Respuesta en frecuencia H(ω) de sistemas LTI

← [Inicio](Home) | [Capítulo anterior](C04-Indice) | [Empezar: Respuesta en frecuencia →](C05-1-Respuesta-en-frecuencia)

Repaso del Capítulo 5 del libro (*Frequency Response H(ω) of LTI Systems*). Con los fasores del Capítulo 4 se puede describir un circuito con una sola función, la **respuesta en frecuencia** $H(\omega)$, que dice cuánto amplifica o atenúa y cuánto desfasa el sistema cada frecuencia. Con $H(\omega)$ se diseñan y entienden los **filtros** (pasabajos, pasaaltos, pasabanda), se calcula la salida para entradas con muchas frecuencias y se aprende a leer gráficas en **decibeles**.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Respuesta en frecuencia](C05-1-Respuesta-en-frecuencia) | Definición de $H(\omega)$, amplitud y fase, filtros RC pasabajos, CR pasaaltos y RLC pasabanda, $H(\omega)$ desde una EDO |
| [2. Propiedades de H(ω)](C05-2-Propiedades-de-H) | Simetría conjugada, amplitud par y fase impar, $H(0)$ real, $e^{j\omega t}$ como autofunción |
| [3. Respuesta a cosinusoides y decibeles](C05-3-Respuesta-a-cosinusoides) | Regla entrada–salida, frecuencia de media potencia, respuesta en DC, medición en laboratorio, escala en dB |
| [4. Entradas multifrecuencia](C05-4-Entradas-multifrecuencia) | Superposición en frecuencia, señal más ruido, DC más seno, espectro de entrada y salida |
| [5. Sistemas resonantes y no disipativos](C05-5-Sistemas-resonantes-y-no-disipativos) | RLC serie con $R \to 0$, cuándo deja de valer $H(\omega)$ |
| [6. Formulario y autoevaluación](C05-6-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Fasores e impedancia<br/>(Cap. 4)"] --> B["H(ω) = Y/F<br/>amplitud y fase"]
    B --> C["Filtros<br/>pasabajos, pasaaltos, pasabanda"]
    B --> D["Propiedades<br/>H(-ω) = H*(ω)"]
    B --> E["Regla entrada-salida<br/>para cosinusoides"]
    E --> F["Media potencia<br/>y decibeles"]
    E --> G["Entradas multifrecuencia<br/>(superposición)"]
    G --> H["Caps. 6 y 7:<br/>series y transformada de Fourier"]
    B --> I["Resonancia y<br/>sistemas no disipativos"]
```

## Ruta de estudio sugerida

1. Practica obtener $H(\omega)$ de un circuito con divisores de voltaje o de corriente y de una EDO ([Respuesta en frecuencia](C05-1-Respuesta-en-frecuencia)).
2. Aprende a reconocer un pasabajos, un pasaaltos y un pasabanda mirando $H(0)$ y $H(\infty)$.
3. Usa las [propiedades](C05-2-Propiedades-de-H) para comprobar rápido si un $H(\omega)$ tiene sentido.
4. Domina la regla entrada–salida y los decibeles ([Respuesta a cosinusoides](C05-3-Respuesta-a-cosinusoides)): es lo que más se usa en la práctica.
5. Resuelve los ejemplos de [entradas multifrecuencia](C05-4-Entradas-multifrecuencia) evaluando $H$ en cada frecuencia por separado.
6. Lee la página de [sistemas resonantes](C05-5-Sistemas-resonantes-y-no-disipativos) y termina con la [autoevaluación](C05-6-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 4](C04-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 6 →](C06-Indice)
