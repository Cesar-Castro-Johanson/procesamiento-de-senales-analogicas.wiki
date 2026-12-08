# Cap. 2 · 5. Potencia disponible y máxima transferencia de potencia

← [Anterior: Superposición, Thevenin y Norton](C02-4-Superposicion-Thevenin-y-Norton) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Formulario y autoevaluación →](C02-6-Formulario-y-autoevaluacion)

¿Cuánta potencia puede entregar una red a una carga externa $R_L$? Para responder, se reemplaza la red por su [equivalente de Thevenin](C02-4-Superposicion-Thevenin-y-Norton):

![Equivalente de Thevenin con una carga](Capitulo-02/images/fig13_thevenin_carga.svg)

Por divisor de voltaje y $p = v^2/R$:

$$v_L = v_T\,\frac{R_L}{R_T + R_L}, \qquad p_L = \frac{v_L^2}{R_L} = \frac{R_L}{(R_T + R_L)^2}\,v_T^2$$

- Si $R_L = 0$ (corto), $v_L = 0$ y $p_L = 0$.
- Si $R_L \to \infty$ (abierto), $i_L = 0$ y $p_L = 0$.
- Entre ambos extremos hay un **máximo**.

![Curva de potencia en la carga frente a R_L](Capitulo-02/images/fig12_maxima_potencia.svg)

## Teorema de máxima transferencia de potencia

Derivando $p_L$ respecto de $R_L$ e igualando a cero se obtiene que, si $R_T > 0$, la potencia en la carga es **máxima cuando**

$$R_L = R_T \qquad (\text{carga adaptada})$$

Esa potencia máxima es la **potencia disponible** de la red:

$$p_a = \frac{v_T^2}{4R_T} = \frac{i_N^2\,R_T}{4}$$

Para conocer la potencia disponible de cualquier red basta con su equivalente de Thevenin o de Norton.

> **Ejemplo 1.** La red del [Ejemplo 3 de Thevenin](C02-4-Superposicion-Thevenin-y-Norton) tiene $v_T = 4\,\text{V}$ y $R_T = 4\,\Omega$.
>
> - Carga para máxima potencia: $R_L = R_T = 4\,\Omega$.
> - Potencia disponible: $p_a = \dfrac{4^2}{4 \times 4} = 1\,\text{W}$.
> - Con otras cargas se entrega menos. Por ejemplo, con $R_L = 2\,\Omega$: $p_L = \dfrac{2 \times 16}{(4+2)^2} = 0{,}89\,\text{W}$; con $R_L = 8\,\Omega$: $p_L = \dfrac{8 \times 16}{(4+8)^2} = 0{,}89\,\text{W}$.

### Observaciones

- **Adaptar no es lo mismo que ser eficiente.** Con $R_L = R_T$, en el modelo se pierde en $R_T$ la misma potencia que llega a la carga.
- **Aplicación en audio:** un amplificador con resistencia de Thevenin de 8 Ω entrega su potencia máxima a un parlante de 8 Ω; un parlante de otra impedancia recibe menos de la disponible. (Ojo: los amplificadores de audio reales se diseñan con resistencia de salida muy baja, mucho menor que la del parlante; ahí el objetivo es controlar bien el voltaje en la carga, no extraer la máxima potencia del modelo.)
- Si $R_T < 0$ (posible con fuentes dependientes), el modelo predice potencia infinita con $R_L = -R_T$; en la práctica el modelo deja de ser válido antes y la red entrega una potencia finita.

---

← [Anterior: Superposición, Thevenin y Norton](C02-4-Superposicion-Thevenin-y-Norton) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Formulario y autoevaluación →](C02-6-Formulario-y-autoevaluacion)
