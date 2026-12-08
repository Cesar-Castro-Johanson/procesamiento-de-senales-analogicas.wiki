# Capítulo 1 — Fundamentos de circuitos

← [Inicio](Home) | [Empezar: Voltaje, corriente y potencia →](C01-1-Voltaje-corriente-y-potencia)

Repaso del Capítulo 1 del libro (*Circuit Fundamentals*). Cubre las variables con que se describe cualquier circuito, las dos leyes que lo gobiernan, los elementos ideales con que se construyen los modelos y los números complejos que se usarán desde el Capítulo 3.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Voltaje, corriente y potencia](C01-1-Voltaje-corriente-y-potencia) | Polaridad, caída y subida, voltaje de nodo y referencia, corriente neta, serie y paralelo, potencia absorbida y balance |
| [2. Leyes de Kirchhoff](C01-2-Leyes-de-Kirchhoff) | KVL y KCL paso a paso, un circuito resuelto completo con balance de potencia, errores frecuentes |
| [3. Elementos ideales de circuito](C01-3-Elementos-ideales-de-circuito) | Resistor, corto y abierto, fuentes independientes, circuitos imposibles, fuentes dependientes, capacitor e inductor, DC y AC |
| [4. Números complejos](C01-4-Numeros-complejos) | Formas rectangular, polar y exponencial, operaciones, fórmula de Euler, fasor giratorio, propiedades |
| [5. Formulario y glosario](C01-5-Formulario-y-glosario) | Todas las fórmulas en tablas y vocabulario español–inglés |
| [6. Autoevaluación](C01-6-Autoevaluacion) | 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Carga y energía"] --> B["Voltaje v<br/>energía por coulomb"]
    A --> C["Corriente i<br/>carga neta por segundo"]
    B --> D["Potencia p = v·i"]
    C --> D
    B --> E["KVL<br/>conservación de la energía"]
    C --> F["KCL<br/>conservación de la carga"]
    D --> K["Balance: Σp = 0"]
    E --> G["Análisis de circuitos"]
    F --> G
    H["Relaciones v–i<br/>R, fuentes, L, C"] --> G
    G --> I["Números complejos<br/>para el análisis AC"]
```

## Ruta de estudio sugerida

1. Lee [Voltaje, corriente y potencia](C01-1-Voltaje-corriente-y-potencia) y domina el **signo** de cada variable: es la fuente de la mayoría de los errores.
2. Sigue el circuito de cuatro elementos de [Leyes de Kirchhoff](C01-2-Leyes-de-Kirchhoff) hasta comprobar que la suma de potencias es cero.
3. Repasa los [elementos ideales](C01-3-Elementos-ideales-de-circuito) y sus relaciones $v$–$i$, en especial cómo el capacitor y el inductor almacenan y devuelven energía.
4. Practica [números complejos](C01-4-Numeros-complejos) antes de los Capítulos 3 y 4.
5. Cierra con la [autoevaluación](C01-6-Autoevaluacion) y luego resuelve los ejercicios del libro.

---

← [Inicio](Home) | [Siguiente capítulo: Capítulo 2 →](C02-Indice)
