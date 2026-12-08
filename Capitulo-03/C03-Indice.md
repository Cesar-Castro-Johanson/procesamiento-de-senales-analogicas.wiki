# Capítulo 3 — Circuitos para el procesamiento de señales

← [Inicio](Home) | [Capítulo anterior](C02-Indice) | [Empezar: Amplificadores operacionales →](C03-1-Amplificadores-operacionales)

Repaso del Capítulo 3 del libro (*Circuits for Signal Processing*). Desde aquí, los voltajes y corrientes se tratan como **señales**, y los circuitos como **sistemas** que operan sobre ellas: amplifican, suman, restan, derivan e integran. Además se introducen los conceptos de **sistema LTI**, respuestas de entrada cero y de estado cero, y la respuesta de los circuitos RC y RL.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Amplificadores operacionales](C03-1-Amplificadores-operacionales) | Modelo y saturación, aproximaciones ideales, seguidor, no inversor, inversor, sumador, restador, efecto de carga, realimentación negativa |
| [2. Derivadores e integradores](C03-2-Derivadores-e-integradores) | C y L como derivadores e integradores, continuidad de $v_C$ e $i_L$, derivador e integrador con op-amp |
| [3. Sistemas LTI](C03-3-Sistemas-LTI) | Respuestas de entrada cero y de estado cero, linealidad, invariancia en el tiempo |
| [4. Circuitos RC y RL](C03-4-Circuitos-RC-y-RL) | EDO de primer orden, constante de tiempo, circuitos conmutados, fuentes variables, transitorio y estado estacionario |
| [5. Sistemas de orden n](C03-5-Sistemas-de-orden-n) | EDOs de orden superior, polinomio característico, sistemas disipativos |
| [6. Formulario y autoevaluación](C03-6-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Op-amp ideal<br/>v+ ≈ v−, i ≈ 0"] --> B["Aritmética de señales<br/>amplificar, sumar, restar"]
    A --> C["Derivadores e<br/>integradores"]
    D["C y L<br/>(Cap. 1)"] --> C
    C --> E["Sistemas LTI<br/>entrada cero + estado cero"]
    E --> F["Circuitos RC y RL<br/>EDO de primer orden, τ"]
    F --> G["Orden n<br/>polinomio característico"]
    G --> H["Cap. 4: fasores"]
```

## Ruta de estudio sugerida

1. Memoriza las tres [aproximaciones del op-amp ideal](C03-1-Amplificadores-operacionales) y deduce tú mismo las ganancias del inversor y del no inversor.
2. En [derivadores e integradores](C03-2-Derivadores-e-integradores), fíjate en por qué el voltaje del capacitor y la corriente del inductor son continuos: lo usarás en todos los circuitos conmutados.
3. Practica con ejemplos propios cómo decidir si un sistema es [lineal e invariante en el tiempo](C03-3-Sistemas-LTI).
4. Domina la fórmula $y(t) = \left[y(0^-) - y(\infty)\right]e^{-t/\tau} + y(\infty)$ de los [circuitos RC y RL](C03-4-Circuitos-RC-y-RL): resuelve la mayoría de los problemas con fuentes constantes.
5. Lee [sistemas de orden n](C03-5-Sistemas-de-orden-n) como puente hacia los capítulos siguientes y termina con la [autoevaluación](C03-6-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 2](C02-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 4 →](C04-Indice)
