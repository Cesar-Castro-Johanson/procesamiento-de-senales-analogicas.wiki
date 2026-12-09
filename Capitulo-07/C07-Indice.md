# Capítulo 7 — Transformada de Fourier y respuesta de sistemas LTI a señales de energía

← [Inicio](Home) | [Capítulo anterior](C06-Indice) | [Empezar: La transformada de Fourier →](C07-1-Transformada-de-Fourier)

Repaso del Capítulo 7 del libro (*Fourier Transform and LTI System Response to Energy Signals*). Las señales reales casi nunca son periódicas: una palabra, un golpe, un pulso. La **transformada de Fourier** extiende la serie del Capítulo 6 a señales **aperiódicas**, que ahora se describen con un continuo de frecuencias, $F(\omega)$. Con ella se define la **energía** y el **ancho de banda** de una señal, y se obtiene la respuesta completa de un sistema LTI con la regla $Y(\omega) = H(\omega)F(\omega)$.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. La transformada de Fourier](C07-1-Transformada-de-Fourier) | De la serie a la transformada, definición e inversa, existencia, funciones $u$, sgn, rect, sinc y $\Delta$ |
| [2. Pares de transformadas](C07-2-Pares-de-transformadas) | Exponenciales, rectángulo y sinc, triángulo, tabla de pares |
| [3. Propiedades](C07-3-Propiedades-de-la-transformada) | Tabla de 16 propiedades, desplazamiento, escalamiento, modulación, derivada, simetría |
| [4. Energía y ancho de banda](C07-4-Energia-y-ancho-de-banda) | Parseval, espectro de energía, señales pasabajos y pasabanda, ancho de banda de 3 dB y del r % |
| [5. Respuesta de sistemas LTI](C07-5-Respuesta-LTI-a-senales-de-energia) | $Y = HF$, fracciones parciales, filtro ideal, retardo sin distorsión, circuitos en el dominio de Fourier |
| [6. Formulario y autoevaluación](C07-6-Formulario-y-autoevaluacion) | Fórmulas, pares, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Serie de Fourier<br/>(Cap. 6)"] --> B["T → ∞<br/>señal aperiódica"]
    B --> C["Transformada F(ω)<br/>e inversa"]
    C --> D["Pares y<br/>propiedades"]
    C --> E["Energía W<br/>Parseval"]
    E --> F["Ancho de banda<br/>3 dB y r %"]
    C --> G["Y(ω) = H(ω)·F(ω)<br/>respuesta de estado cero"]
    G --> H["Circuitos con<br/>impedancias de Fourier"]
    D --> I["Modulación<br/>(Cap. 8: AM)"]
```

## Ruta de estudio sugerida

1. Entiende cómo la serie se convierte en transformada y aprende a leer $\mathrm{rect}$, sinc y $\Delta$ escaladas y desplazadas ([página 1](C07-1-Transformada-de-Fourier)).
2. Calcula a mano las transformadas de $e^{-at}u(t)$ y $\mathrm{rect}(t/\tau)$ ([página 2](C07-2-Pares-de-transformadas)); el resto se obtiene con propiedades.
3. Practica las [propiedades](C07-3-Propiedades-de-la-transformada) de desplazamiento, escalamiento y modulación: son las que más se usan.
4. Relaciona duración y ancho de banda: un pulso de $\tau$ segundos ocupa unos $1/\tau$ Hz ([página 4](C07-4-Energia-y-ancho-de-banda)).
5. Resuelve los ejemplos de [respuesta LTI](C07-5-Respuesta-LTI-a-senales-de-energia) con fracciones parciales y termina con la [autoevaluación](C07-6-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 6](C06-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 8 →](C08-Indice)
