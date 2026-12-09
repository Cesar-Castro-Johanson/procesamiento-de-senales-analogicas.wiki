# Capítulo 8 — Modulación y radio AM

← [Inicio](Home) | [Capítulo anterior](C07-Indice) | [Empezar: Modulación y mezcladores →](C08-1-Modulacion-y-mezcladores)

Repaso del Capítulo 8 del libro (*Modulation and AM Radio*). Es una aplicación directa de la transformada de Fourier del Capítulo 7: la **propiedad de modulación** explica cómo una señal de audio se "sube" a la frecuencia de una portadora para transmitirla por radio. Luego se estudia cómo recuperarla, con **demodulación coherente** o con **detección de envolvente**, y cómo funciona el **receptor superheterodino**, que está en todas las radios AM comerciales.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Modulación y mezcladores](C08-1-Modulacion-y-mezcladores) | Señal AM, propiedades de desplazamiento y modulación, bandas laterales, mezclador con onda cuadrada, por qué modular |
| [2. Demodulación coherente](C08-2-Demodulacion-coherente) | Transmisor, canal y receptor coherente, efecto de los errores de fase y de frecuencia |
| [3. Detección de envolvente](C08-3-Deteccion-de-envolvente) | Offset e índice de modulación, sobremodulación, detector ideal, detector con diodo y elección de RC |
| [4. Receptor superheterodino](C08-4-Receptor-superheterodino) | Frecuencia intermedia, oscilador local, emisora imagen, preselector, LO alto frente a LO bajo |
| [5. Formulario y autoevaluación](C08-5-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Transformada de Fourier<br/>(Cap. 7)"] --> B["Propiedad de modulación<br/>copias en ±ωc"]
    B --> C["Mezclador<br/>(heterodinar)"]
    C --> D["Transmisor AM"]
    D --> E["Demodulación coherente<br/>(necesita sincronía)"]
    D --> F["Offset α<br/>+ detector de envolvente"]
    C --> G["Superheterodino<br/>LO + FI de 455 kHz"]
    F --> G
    G --> H["Emisora imagen<br/>y preselector"]
```

## Ruta de estudio sugerida

1. Repasa la propiedad de modulación y dibuja el espectro de $f(t)\cos(\omega_c t)$ para una $F(\omega)$ cualquiera ([página 1](C08-1-Modulacion-y-mezcladores)).
2. Sigue paso a paso los espectros del receptor coherente y entiende por qué la fase importa tanto ([página 2](C08-2-Demodulacion-coherente)).
3. Compara las envolventes con y sin offset, y practica el diseño de $RC$ del detector con diodo ([página 3](C08-3-Deteccion-de-envolvente)).
4. Calcula el LO y la imagen para varias emisoras ([página 4](C08-4-Receptor-superheterodino)) y termina con la [autoevaluación](C08-5-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 7](C07-Indice) | [Inicio](Home) | [Siguiente capítulo: Capítulo 9 →](C09-Indice)
