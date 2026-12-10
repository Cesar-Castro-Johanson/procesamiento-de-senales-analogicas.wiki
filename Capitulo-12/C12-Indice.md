# Capítulo 12 — Filtros analógicos y diseño de filtros pasabajos

← [Inicio](Home) | [Capítulo anterior](C11-Indice) | [Empezar: Filtros ideales →](C12-1-Filtros-ideales)

Repaso del Capítulo 12 del libro (*Analog Filters and Low-Pass Filter Design*), el último. En los capítulos anteriores **analizamos** circuitos. Aquí pasamos al **diseño**: partimos de la respuesta deseada (un pasabajos casi ideal con un corte dado) y llegamos al circuito.

El camino tiene cuatro pasos:

1. Entender qué es un filtro ideal y por qué no se puede construir.
2. Elegir una función de transferencia $\hat H(s)$ realizable, con el método de **Butterworth**.
3. Factorizarla en secciones de 1er y 2º orden, caracterizadas por su **factor de calidad $Q$**.
4. Implementar cada sección con un **op-amp** (circuito Sallen-Key).

Al final se ven otras familias (Chebyshev, elíptico) y cómo obtener pasaaltos y pasabanda desde un prototipo pasabajos.

## Páginas del capítulo

| Página | Qué encontrarás |
|---|---|
| [1. Filtros ideales](C12-1-Filtros-ideales) | Banda de paso y de rechazo, filtros sin distorsión y no dispersivos, no causalidad, criterios de diseño, retardo de grupo |
| [2. Filtros de 1er y 2º orden](C12-2-Filtros-de-primer-y-segundo-orden) | RC pasivo, por qué usar filtros activos, pasabajos activo de 1er orden, circuito Sallen-Key y efecto de la ganancia |
| [3. Sistemas de 2º orden y factor Q](C12-3-Sistemas-de-segundo-orden-y-factor-Q) | Sub-, sobre- y críticamente amortiguado, pasabanda RLC, interpretaciones de $Q$ (ancho de banda, energía y conteo) |
| [4. Filtros Butterworth](C12-4-Filtros-Butterworth) | Respuesta máximamente plana, elección del orden, polos sobre la semicircunferencia, tabla de $Q$ por orden |
| [5. Implementación en cascada](C12-5-Implementacion-en-cascada) | Forma en cascada, retardo de grupo, diseño completo de 3er orden con Sallen-Key, forma en paralelo |
| [6. Otros filtros y transformaciones](C12-6-Otros-filtros-y-transformaciones) | Chebyshev y elíptico, pasabajos → pasaaltos y pasabanda, diseño con SciPy |
| [7. Formulario y autoevaluación](C12-7-Formulario-y-autoevaluacion) | Fórmulas, glosario y 20 preguntas con respuesta desplegable |

## Mapa de ideas

```mermaid
flowchart LR
    A["Filtro ideal<br/>(no causal)"] --> B["Criterios prácticos:<br/>planitud, caída, fase lineal"]
    B --> C["Butterworth: abs(H) máximamente plano"]
    C --> D["Polos en semicircunferencia<br/>de radio Ω en el LHP"]
    D --> E["Factorizar en secciones<br/>de 1er y 2º orden"]
    F["Sistemas de 2º orden<br/>Q = ωo / 2α"] --> E
    E --> G["Cascada de filtros activos<br/>(Sallen-Key)"]
    C --> H["Otras familias:<br/>Chebyshev, elíptico"]
    C --> I["Transformaciones:<br/>pasaaltos, pasabanda"]
    J["Caps. 5 y 11:<br/>H(ω) y Ĥ(s)"] --> A
```

## Ruta de estudio sugerida

1. Repasa la respuesta en frecuencia ([Cap. 5](C05-Indice)) y los polos de $\hat H(s)$ ([Cap. 11](C11-Indice)). Luego lee qué significa "sin distorsión" ([página 1](C12-1-Filtros-ideales)).
2. Analiza el Sallen-Key con los valores del Ejemplo 3 de la [página 2](C12-2-Filtros-de-primer-y-segundo-orden) y verifica el $Q$ que se obtiene.
3. Domina las tres interpretaciones de $Q$ ([página 3](C12-3-Sistemas-de-segundo-orden-y-factor-Q)): se usan en todo el audio.
4. Ubica a mano los polos de un Butterworth y arma la tabla de $Q$ ([página 4](C12-4-Filtros-Butterworth)).
5. Repite el diseño de 3er orden de la [página 5](C12-5-Implementacion-en-cascada) con otra frecuencia de corte. Después compara familias y transformaciones con el código de la [página 6](C12-6-Otros-filtros-y-transformaciones).
6. Cierra con la [autoevaluación](C12-7-Formulario-y-autoevaluacion).

---

← [Capítulo anterior: Capítulo 11](C11-Indice) | [Inicio](Home)
