# Análisis de circuitos — Repaso de los Capítulos 1 y 2

Bienvenido/a. Este wiki es una **guía de repaso y consulta rápida** de los Capítulos 1 (*Circuit Fundamentals*) y 2 (*Analysis of Linear Resistive Circuits*) del libro de circuitos que usamos en el curso. Cada página resume la teoría, muestra los gráficos importantes y resuelve ejemplos sencillos paso a paso.

> **Importante:** este wiki complementa al libro, no lo reemplaza. Los ejemplos son versiones simplificadas con valores distintos a los del libro: úsalos para practicar el método y luego resuelve los ejercicios del capítulo por tu cuenta.
>
> Referencia: *[Título y autores del libro]*, Capítulos 1 y 2.

## Capítulo 1 — Fundamentos de circuitos

| Página | Qué encontrarás |
|---|---|
| [1. Voltaje, corriente y potencia](1-Voltaje-corriente-y-potencia) | Definiciones, polaridad, voltaje de nodo, sentido de la corriente, potencia absorbida y entregada |
| [2. Leyes de Kirchhoff](2-Leyes-de-Kirchhoff) | KVL y KCL, método para plantear ecuaciones, ejemplos con balance de potencia |
| [3. Elementos ideales de circuito](3-Elementos-ideales-de-circuito) | Resistor, corto y abierto, fuentes independientes y dependientes, capacitor e inductor |
| [4. Números complejos](4-Numeros-complejos) | Formas rectangular, polar y exponencial, fórmula de Euler, propiedades |
| [5. Formulario y glosario](5-Formulario-y-glosario) | Todas las fórmulas del capítulo en una sola tabla y vocabulario español–inglés |
| [6. Autoevaluación](6-Autoevaluacion) | Preguntas cortas con respuesta desplegable para comprobar lo aprendido |

## Capítulo 2 — Análisis de circuitos resistivos lineales

| Página | Qué encontrarás |
|---|---|
| [1. Combinaciones y transformación de fuentes](C2-1-Combinaciones-de-resistores-y-fuentes) | Serie y paralelo, divisores de voltaje y de corriente, transformación de fuentes |
| [2. Método de nodos](C2-2-Metodo-de-nodos) | Procedimiento con KCL, fuentes dependientes, supernodo |
| [3. Método de mallas](C2-3-Metodo-de-mallas) | Corrientes de lazo con KVL, supermalla, cuándo usar cada método |
| [4. Superposición, Thevenin y Norton](C2-4-Superposicion-Thevenin-y-Norton) | Linealidad, supresión de fuentes, equivalentes de Thevenin y Norton, señal de prueba |
| [5. Máxima transferencia de potencia](C2-5-Maxima-transferencia-de-potencia) | Potencia disponible y carga adaptada |
| [6. Formulario y autoevaluación](C2-6-Formulario-y-autoevaluacion) | Fórmulas, glosario y preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Carga y energía"] --> B["Voltaje v"]
    A --> C["Corriente i"]
    B --> D["Potencia p = v·i"]
    C --> D
    B --> E["KVL: conservación de la energía"]
    C --> F["KCL: conservación de la carga"]
    E --> G["Análisis de circuitos simples"]
    F --> G
    H["Relaciones v–i: R, L, C, fuentes"] --> G
    G --> I["Números complejos<br/>(para el análisis AC)"]
    G --> J["Cap. 2: simplificación<br/>serie, paralelo, divisores"]
    G --> K["Cap. 2: métodos sistemáticos<br/>nodos y mallas"]
    K --> L["Linealidad y superposición"]
    L --> M["Thevenin y Norton"]
    M --> N["Máxima transferencia<br/>de potencia"]
```

## Ruta de estudio sugerida

1. Lee [Voltaje, corriente y potencia](1-Voltaje-corriente-y-potencia) y asegúrate de dominar el **signo** de cada variable.
2. Aplica las [Leyes de Kirchhoff](2-Leyes-de-Kirchhoff) a los ejemplos: siempre verifica que la suma de potencias sea cero.
3. Repasa los [elementos ideales](3-Elementos-ideales-de-circuito) y sus relaciones $v$–$i$.
4. Repasa [números complejos](4-Numeros-complejos) antes de los Capítulos 3 y 4: serán indispensables.
5. Cierra el Capítulo 1 con la [autoevaluación](6-Autoevaluacion).
6. En el Capítulo 2, practica primero la [simplificación](C2-1-Combinaciones-de-resistores-y-fuentes) y luego los métodos de [nodos](C2-2-Metodo-de-nodos) y [mallas](C2-3-Metodo-de-mallas): resuelve el mismo circuito con ambos y compara.
7. Termina con [Thevenin y Norton](C2-4-Superposicion-Thevenin-y-Norton), [máxima potencia](C2-5-Maxima-transferencia-de-potencia) y la [autoevaluación del Capítulo 2](C2-6-Formulario-y-autoevaluacion).
