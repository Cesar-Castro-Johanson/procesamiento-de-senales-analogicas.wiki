# Capítulo 6 — Series de Fourier y respuesta de sistemas LTI a señales periódicas

← [Inicio](Home) | [Capítulo anterior](C05-Indice) | [Empezar: Señales periódicas →](C06-1-Senales-periodicas-y-series-de-Fourier)

Repaso del Capítulo 6 del libro (*Fourier Series and LTI System Response to Periodic Signals*). Toda señal periódica que se puede generar en un laboratorio (cuadrada, triangular, pulsos, la forma de onda de una nota musical) es una **suma de cosinusoides armónicas**: su **serie de Fourier**. Con ella, la respuesta en frecuencia del Capítulo 5 permite calcular la salida de un sistema LTI para cualquier entrada periódica. El capítulo termina con la **potencia** de una señal (teorema de Parseval) y la **distorsión armónica** (THD), muy usada para especificar amplificadores y equipos de audio.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Señales periódicas y series de Fourier](C06-1-Senales-periodicas-y-series-de-Fourier) | Periodo, fundamental y armónicos, formas exponencial, trigonométrica y compacta, sumas periódicas y no periódicas |
| [2. Coeficientes de Fourier](C06-2-Coeficientes-de-Fourier) | Condiciones de Dirichlet, ortogonalidad, fórmula de $F_n$, onda cuadrada, diente de sierra y tren de pulsos |
| [3. Propiedades y fenómeno de Gibbs](C06-3-Propiedades-y-fenomeno-de-Gibbs) | Tabla de propiedades, desplazamiento y escalamiento en el tiempo, derivada, fase y forma de onda, Gibbs |
| [4. Respuesta de sistemas LTI a entradas periódicas](C06-4-Respuesta-LTI-a-entradas-periodicas) | $Y_n = H(n\omega_o)F_n$, cuadrada a través de un pasabajos, un pasaaltos y un pasabanda |
| [5. Potencia, Parseval y distorsión](C06-5-Potencia-Parseval-y-distorsion) | Potencia promedio, teorema de Parseval, espectro de potencia, distorsión de 2.º armónico y THD |
| [6. Formulario y autoevaluación](C06-6-Formulario-y-autoevaluacion) | Fórmulas, series útiles, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Señal periódica<br/>periodo T"] --> B["Serie de Fourier<br/>armónicos nωo"]
    B --> C["Coeficientes Fn<br/>(proyecciones)"]
    C --> D["Propiedades<br/>y Gibbs"]
    C --> E["Sistema LTI<br/>Yn = H(nωo)·Fn"]
    F["H(ω)<br/>(Cap. 5)"] --> E
    C --> G["Parseval<br/>P = suma de potencias"]
    G --> H["Distorsión armónica<br/>THD"]
    E --> I["Cap. 7: transformada<br/>de Fourier"]
```

## Ruta de estudio sugerida

1. Aprende a encontrar el periodo de una suma de cosinusoides y a leer sus coeficientes sin integrar ([página 1](C06-1-Senales-periodicas-y-series-de-Fourier)).
2. Repite el cálculo de los coeficientes de la onda cuadrada y del diente de sierra a mano ([página 2](C06-2-Coeficientes-de-Fourier)); simplifica siempre con $e^{\pm jn\pi} = (-1)^n$.
3. Usa las [propiedades](C06-3-Propiedades-y-fenomeno-de-Gibbs) para obtener series nuevas a partir de las que ya conoces.
4. Practica la regla $Y_n = H(n\omega_o)F_n$ armando tablas por armónico ([página 4](C06-4-Respuesta-LTI-a-entradas-periodicas)).
5. Comprueba Parseval con un ejemplo y calcula alguna THD ([página 5](C06-5-Potencia-Parseval-y-distorsion)); termina con la [autoevaluación](C06-6-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 5](C05-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 7 →](C07-Indice)
