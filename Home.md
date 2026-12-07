# Fundamentos de circuitos — Repaso del Capítulo 1

Bienvenido/a. Este wiki es una **guía de repaso y consulta rápida** del Capítulo 1 (*Circuit Fundamentals*) del libro de circuitos que usamos en el curso. Cada página resume la teoría, muestra los gráficos importantes y resuelve ejemplos sencillos paso a paso.

> **Importante:** este wiki complementa al libro, no lo reemplaza. Los ejemplos son versiones simplificadas con valores distintos a los del libro: úsalos para practicar el método y luego resuelve los ejercicios del capítulo por tu cuenta.
>
> Referencia: *[Título y autores del libro]*, Capítulo 1.

## Contenido

| Página | Qué encontrarás |
|---|---|
| [1. Voltaje, corriente y potencia](1-Voltaje-corriente-y-potencia) | Definiciones, polaridad, voltaje de nodo, sentido de la corriente, potencia absorbida y entregada |
| [2. Leyes de Kirchhoff](2-Leyes-de-Kirchhoff) | KVL y KCL, método para plantear ecuaciones, ejemplos con balance de potencia |
| [3. Elementos ideales de circuito](3-Elementos-ideales-de-circuito) | Resistor, corto y abierto, fuentes independientes y dependientes, capacitor e inductor |
| [4. Números complejos](4-Numeros-complejos) | Formas rectangular, polar y exponencial, fórmula de Euler, propiedades |
| [5. Formulario y glosario](5-Formulario-y-glosario) | Todas las fórmulas del capítulo en una sola tabla y vocabulario español–inglés |
| [6. Autoevaluación](6-Autoevaluacion) | Preguntas cortas con respuesta desplegable para comprobar lo aprendido |

## Mapa de ideas del capítulo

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
```

## Ruta de estudio sugerida

1. Lee [Voltaje, corriente y potencia](1-Voltaje-corriente-y-potencia) y asegúrate de dominar el **signo** de cada variable.
2. Aplica las [Leyes de Kirchhoff](2-Leyes-de-Kirchhoff) a los ejemplos: siempre verifica que la suma de potencias sea cero.
3. Repasa los [elementos ideales](3-Elementos-ideales-de-circuito) y sus relaciones $v$–$i$.
4. Repasa [números complejos](4-Numeros-complejos) antes de los Capítulos 3 y 4: serán indispensables.
5. Cierra con la [autoevaluación](6-Autoevaluacion).
