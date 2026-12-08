# Capítulo 4 — Fasores y estado estacionario sinusoidal

← [Inicio](Home) | [Capítulo anterior](C03-Indice) | [Empezar: Fasores →](C04-1-Fasores)

Repaso del Capítulo 4 del libro (*Phasors and Sinusoidal Steady State*). Aquí se aprende a calcular la respuesta en estado estacionario de circuitos con fuentes sinusoidales **sin resolver ecuaciones diferenciales**: cada señal se reemplaza por un número complejo (su **fasor**) y cada capacitor e inductor por una **impedancia**. Con eso, todas las técnicas del Capítulo 2 vuelven a servir. El capítulo termina con la potencia en circuitos AC y el fenómeno de la **resonancia**.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Fasores](C04-1-Fasores) | Fasor de un coseno y de un seno, adelanto y atraso, superposición, derivada, EDOs resueltas con fasores |
| [2. Impedancia y método fasorial](C04-2-Impedancia-y-metodo-fasorial) | Relaciones V–I fasoriales, impedancia, reactancia y admitancia, los cuatro pasos del método fasorial |
| [3. Análisis en estado estacionario](C04-3-Analisis-en-estado-estacionario) | Serie y paralelo, divisores, transformación de fuentes, superposición, Thevenin y Norton, nodos |
| [4. Potencia promedio y disponible](C04-4-Potencia-promedio-y-disponible) | $P = \frac12\mathrm{Re}\lbrace VI^{\ast}\rbrace$, valores rms, máxima transferencia de potencia, carga adaptada |
| [5. Resonancia](C04-5-Resonancia) | Frecuencia de resonancia, RLC serie y paralelo, voltajes amplificados en resonancia |
| [6. Formulario y autoevaluación](C04-6-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Números complejos<br/>(Cap. 1)"] --> B["Fasor<br/>módulo y ángulo"]
    B --> C["Superposición y<br/>derivada → jωF"]
    C --> D["Impedancia<br/>R, jωL, 1/(jωC)"]
    D --> E["Método fasorial<br/>técnicas del Cap. 2"]
    E --> F["Potencia promedio<br/>½ Re(V I*)"]
    F --> G["Carga adaptada<br/>Z_L = Z_T*"]
    D --> H["Resonancia<br/>ω0 = 1/√(LC)"]
    H --> I["Cap. 5: respuesta<br/>en frecuencia y filtros"]
```

## Ruta de estudio sugerida

1. Practica pasar de una señal a su fasor y de vuelta hasta hacerlo sin pensar, incluidos los senos ([Fasores](C04-1-Fasores)).
2. Memoriza las tres impedancias y qué significa que el voltaje adelante o atrase a la corriente ([Impedancia](C04-2-Impedancia-y-metodo-fasorial)).
3. Resuelve los ejemplos de [análisis en estado estacionario](C04-3-Analisis-en-estado-estacionario) con calculadora en modo complejo: son los mismos métodos del Capítulo 2.
4. En [potencia](C04-4-Potencia-promedio-y-disponible), no olvides el factor $\frac12$ cuando uses amplitudes pico.
5. Termina con [resonancia](C04-5-Resonancia), que prepara el tema de filtros, y con la [autoevaluación](C04-6-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 3](C03-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 5 →](C05-Indice)
