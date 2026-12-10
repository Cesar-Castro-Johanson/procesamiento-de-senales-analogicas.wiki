# Capítulo 11 — Transformada de Laplace, función de transferencia y respuesta de sistemas LTIC

← [Inicio](Home) | [Capítulo anterior](C10-Indice) | [Empezar: La transformada de Laplace →](C11-1-Transformada-de-Laplace)

Repaso del Capítulo 11 del libro (*Laplace Transform, Transfer Function, and LTIC System Response*). La transformada de Laplace generaliza la de Fourier: con $s = \sigma + j\omega$ en lugar de $j\omega$, existe también para sistemas **inestables** y para entradas que crecen. La **función de transferencia** $\hat H(s)$ y la ubicación de sus **polos** en el plano $s$ resumen todo sobre un sistema: su estabilidad, la forma de su respuesta y su respuesta en frecuencia. Con impedancias $sL$ y $1/(sC)$ se resuelven circuitos con **condiciones iniciales**, y con cascadas, paralelos y **realimentación** se construyen sistemas de orden alto.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. La transformada de Laplace](C11-1-Transformada-de-Laplace) | Definición, plano $s$, ROC, polos y ceros, tabla de pares, estabilidad según la ubicación de los polos |
| [2. Propiedades](C11-2-Propiedades-de-Laplace) | Tabla de 15 propiedades, señales no causales, retardo, derivada con condiciones iniciales, valores inicial y final |
| [3. Transformada inversa y fracciones parciales](C11-3-Transformada-inversa-y-fracciones-parciales) | Método de tapar (cover-up), polos complejos y repetidos, funciones impropias |
| [4. Análisis de circuitos en el dominio s](C11-4-Analisis-de-circuitos-en-s) | Impedancias $sL$ y $1/(sC)$, RC con entrada creciente, RLC serie, integradores con amplificador operacional |
| [5. Respuesta general y estabilidad](C11-5-Respuesta-general-y-estabilidad) | EDO, modos característicos, respuesta de entrada cero, estabilidad asintótica y marginal, fuentes de valor inicial |
| [6. Combinaciones de sistemas](C11-6-Combinaciones-de-sistemas) | Cascada, paralelo (crossover de altavoces) y realimentación (acople, control) |
| [7. Formulario y autoevaluación](C11-7-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Fourier: H(ω)<br/>(Caps. 7 y 10)"] --> B["Laplace: Ĥ(s)<br/>s = σ + jω"]
    B --> C["Polos y ROC<br/>estabilidad: polos en el LHP"]
    B --> D["Propiedades<br/>derivada con y(0⁻)"]
    B --> E["Inversa con<br/>fracciones parciales"]
    D --> F["Circuitos en s<br/>sL, 1/(sC)"]
    E --> F
    F --> G["Respuesta total<br/>entrada cero + estado cero"]
    C --> G
    G --> H["Estabilidad asintótica<br/>y marginal (osciladores)"]
    B --> I["Cascada, paralelo<br/>y realimentación"]
    I --> J["Cap. 12: diseño<br/>de filtros"]
```

## Ruta de estudio sugerida

1. Calcula a mano las transformadas de $e^{pt}u(t)$ y de un pulso, y dibuja sus polos en el plano $s$ ([página 1](C11-1-Transformada-de-Laplace)).
2. Aprende a leer la estabilidad y la forma de $h(t)$ mirando dónde están los polos (figura de los modos).
3. Practica mucho las fracciones parciales: es la herramienta que más se usa ([página 3](C11-3-Transformada-inversa-y-fracciones-parciales)).
4. Resuelve circuitos en el dominio $s$, primero en estado cero ([página 4](C11-4-Analisis-de-circuitos-en-s)) y luego con condiciones iniciales ([página 5](C11-5-Respuesta-general-y-estabilidad)).
5. Termina con las [combinaciones de sistemas](C11-6-Combinaciones-de-sistemas) y la [autoevaluación](C11-7-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 10](C10-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 12 →](C12-Indice)
