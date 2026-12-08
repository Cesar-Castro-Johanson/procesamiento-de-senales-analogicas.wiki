# Cap. 2 · 4. Linealidad, superposición, Thevenin y Norton

← [Anterior: Método de mallas](C02-3-Metodo-de-mallas) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Máxima transferencia de potencia →](C02-5-Maxima-transferencia-de-potencia)

## Linealidad

Al aplicar el método de nodos a un circuito resistivo se obtiene un sistema de ecuaciones **lineales** cuyos términos independientes (*forzantes*) son los valores de las **fuentes independientes**. Las fuentes **dependientes** aparecen como coeficientes que multiplican a las incógnitas, así que **no** son forzantes.

Consecuencia: cualquier voltaje o corriente del circuito es una **combinación lineal** de las fuentes independientes.

> **Principio de superposición.** Si $f_1, f_2, \ldots, f_N$ son las fuentes independientes de un circuito resistivo, cualquier respuesta $y$ (un voltaje o una corriente) se puede escribir como
>
> $$y = K_1 f_1 + K_2 f_2 + \cdots + K_N f_N$$
>
> donde $K_1, \ldots, K_N$ son constantes que dependen solo del circuito y de qué respuesta se mide.

Por eso estos circuitos se llaman **lineales**: si se duplican todas las fuentes, se duplican todas las respuestas, y cada respuesta es la suma de los efectos de cada fuente por separado.

Un circuito con un elemento **no lineal** (como un diodo, cuya curva $v$–$i$ no es una recta) en general **no** cumple superposición.

> **Ejemplo 1 (usar la linealidad sin ver el circuito).** En un circuito lineal con dos fuentes de corriente $i_1$ e $i_2$, se mide $v_x = 3\,\text{V}$ cuando $i_1 = 1\,\text{A}$, $i_2 = 0$, y $v_x = 1\,\text{V}$ cuando $i_1 = 1\,\text{A}$, $i_2 = 1\,\text{A}$. ¿Cuánto vale $v_x$ si $i_1 = 4\,\text{A}$ e $i_2 = 1\,\text{A}$?
>
> Como $v_x = K_1 i_1 + K_2 i_2$:
>
> - Primera medida: $3 = K_1$.
> - Segunda medida: $1 = K_1 + K_2 \Rightarrow K_2 = -2\,\Omega$.
>
> Entonces $v_x = 3(4) - 2(1) = 10\,\text{V}$.

## Método de superposición

Para calcular una respuesta con superposición:

1. Deja **una sola** fuente independiente activa y **suprime** las demás:
   - fuente de **voltaje** suprimida → **corto circuito** ($v = 0$);
   - fuente de **corriente** suprimida → **circuito abierto** ($i = 0$).
2. Calcula la respuesta debida a esa fuente.
3. Repite con cada fuente y **suma** todas las contribuciones.

> **Las fuentes dependientes nunca se suprimen**: se dejan en el circuito en todos los pasos.

![Superposición en el ejemplo del método de nodos](Capitulo-02/images/fig08_superposicion.svg)

> **Ejemplo 2.** Calcula $v_2$ en el circuito del [ejemplo de nodos](C02-2-Metodo-de-nodos) usando superposición.
>
> **(a) Solo la fuente de 3 A** (la de 12 V pasa a ser un corto). Con nodos:
>
> $$\frac{v_1}{6} + \frac{v_1 - v_2}{2} = 3, \qquad \frac{v_2 - v_1}{2} + \frac{v_2}{6} + \frac{v_2}{3} = 0$$
>
> De la segunda, $v_2 = v_1/2$; sustituyendo: $v_1 = 7{,}2\,\text{V}$ y $v_2' = 3{,}6\,\text{V}$.
>
> **(b) Solo la fuente de 12 V** (la de 3 A pasa a ser un abierto):
>
> $$\frac{v_1}{6} + \frac{v_1 - v_2}{2} = 0, \qquad \frac{v_2 - v_1}{2} + \frac{v_2}{6} + \frac{v_2 - 12}{3} = 0$$
>
> De la primera, $v_1 = 0{,}75\,v_2$; sustituyendo: $v_2'' = 6{,}4\,\text{V}$.
>
> **Suma:** $v_2 = 3{,}6 + 6{,}4 = 10\,\text{V}$, el mismo resultado que con el método de nodos ✔.

## Equivalentes de Thevenin y Norton

Visto desde dos terminales $a$-$b$, **cualquier red resistiva lineal** (aunque tenga muchas fuentes independientes y dependientes) cumple una relación lineal:

$$v = v_T - R_T\, i$$

donde $i$ es la corriente que sale por el terminal $a$ hacia el circuito externo. Por eso se puede modelar con un circuito muy simple:

![Equivalentes de Thevenin y Norton](Capitulo-02/images/fig09_thevenin_norton.svg)

- **Equivalente de Thevenin:** fuente de voltaje $v_T$ en serie con $R_T$.
- **Equivalente de Norton:** fuente de corriente $i_N$ en paralelo con $R_T$ (es la transformación de fuentes del anterior).

$$i_N = \frac{v_T}{R_T}$$

El equivalente es un **modelo matemático** del comportamiento en los terminales, no una descripción física de lo que hay dentro.

### Cómo calcular $v_T$, $i_N$ y $R_T$

| Cantidad | Cómo se obtiene |
|---|---|
| $v_T$ | **Voltaje de circuito abierto** entre $a$ y $b$ (sin carga, $i = 0$) |
| $i_N$ | **Corriente de corto circuito** de $a$ a $b$ (terminales unidos, $v = 0$) |
| $R_T$ | $R_T = v_T / i_N$, o bien por **supresión de fuentes** |

**Método de supresión de fuentes para $R_T$:**

1. Suprime todas las fuentes **independientes** (voltaje → corto, corriente → abierto).
2. Si **no hay fuentes dependientes**, $R_T$ es la resistencia equivalente vista desde $a$-$b$ (con combinaciones serie-paralelo).
3. Si **hay fuentes dependientes**, usa el **método de la señal de prueba**: conecta una fuente de prueba entre $a$ y $b$ (por ejemplo 1 A) y calcula $R_T = v / i_{\text{prueba}}$.

![Red para calcular su equivalente de Thevenin](Capitulo-02/images/fig10_ejemplo_thevenin.svg)

> **Ejemplo 3 (equivalentes de Thevenin y Norton).** Calcula el equivalente entre $a$ y $b$.
>
> - **$v_T$ (circuito abierto):** sin carga no pasa corriente por el resistor de 2 Ω, así que $v_T$ es el voltaje del de 3 Ω. Por divisor de voltaje: $v_T = 12 \cdot \dfrac{3}{6 + 3} = 4\,\text{V}$.
> - **$R_T$ (supresión):** la fuente de 12 V pasa a ser un corto. Desde $a$-$b$ se ve $2 + (6 \parallel 3) = 2 + 2 = 4\,\Omega$.
> - **$i_N$:** $\;i_N = v_T / R_T = 4/4 = 1\,\text{A}$.
>
> **Comprobación con la corriente de corto circuito:** al unir $a$ y $b$, la fuente ve $6 + (3 \parallel 2) = 7{,}2\,\Omega$, entrega $12/7{,}2 = 1{,}67\,\text{A}$, y por divisor de corriente al resistor de 2 Ω llegan $1{,}67 \cdot \dfrac{3}{3 + 2} = 1\,\text{A}$ ✔.
>
> **Resultado:** Thevenin = 4 V en serie con 4 Ω; Norton = 1 A en paralelo con 4 Ω.

![Red con fuente dependiente y fuente de prueba](Capitulo-02/images/fig11_dependiente_thevenin.svg)

> **Ejemplo 4 (fuente dependiente, señal de prueba).** La red entre $a$ y $b$ está formada por un resistor de 4 Ω y una fuente de corriente dependiente que inyecta $v/8$ hacia el nodo superior, donde $v$ es el voltaje entre $a$ y $b$. La fuente de 1 A es la **fuente de prueba** que conectamos nosotros. Calcula su equivalente.
>
> - Como la red no tiene fuentes **independientes**, $v_T = 0$: su equivalente es solo $R_T$.
> - Con la fuente dependiente no se puede usar serie-paralelo, así que conectamos una fuente de prueba de 1 A. **KCL en el nodo superior** (entran 1 A y $v/8$; sale $v/4$):
>
> $$1 + \frac{v}{8} = \frac{v}{4} \;\;\Rightarrow\;\; v = 8\,\text{V}, \qquad R_T = \frac{v}{1\,\text{A}} = 8\,\Omega$$
>
> Observa que $R_T = 8\,\Omega$ es **mayor** que el único resistor (4 Ω): la fuente dependiente cambia el comportamiento de la red. Con fuentes dependientes, $R_T$ puede incluso ser **cero o negativa**, cosa imposible en redes solo con resistores.

---

← [Anterior: Método de mallas](C02-3-Metodo-de-mallas) | [Índice del Cap. 2](C02-Indice) | [Siguiente: Máxima transferencia de potencia →](C02-5-Maxima-transferencia-de-potencia)
