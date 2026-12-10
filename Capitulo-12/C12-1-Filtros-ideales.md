# Cap. 12 · 1. Filtros ideales: sin distorsión y no dispersivos

← [Índice del Cap. 12](C12-Indice) | [Siguiente: Filtros de 1er y 2º orden →](C12-2-Filtros-de-primer-y-segundo-orden)

---

Hasta ahora **analizamos** circuitos: dado el circuito, obteníamos $\hat H(s)$ y $H(\omega)$. En este último capítulo damos vuelta el problema y pasamos al **diseño**: queremos una respuesta en frecuencia determinada y debemos encontrar $\hat H(s)$ y un circuito que la realice. Antes de diseñar hay que saber cuál es el objetivo. Eso es lo que define esta página.

## 1.1 Banda de paso y banda de rechazo

Un filtro deja pasar el contenido de una señal en una banda de frecuencias y atenúa el resto.

- **Banda de paso** (*passband*): frecuencias que el filtro deja pasar.
- **Banda de rechazo** (*stopband*): frecuencias que el filtro atenúa (idealmente, elimina).

En la banda de paso queremos que la señal salga **sin distorsión**. Solo se permite un cambio de escala $K$ y un retardo $t_o$:

$$y(t) = K\,f(t-t_o) \quad\Longleftrightarrow\quad H(\omega) = K\,e^{-j\omega t_o}\ \ \text{(dentro de la banda de paso)}.$$

Por lo tanto, un filtro ideal **sin distorsión** (*distortionless*) cumple dos condiciones. Su amplitud es plana, $\lvert H(\omega)\rvert = K$, en la banda de paso y cero fuera de ella. Su fase es lineal, $\angle H(\omega) = -\omega t_o$, y la recta pasa por el origen.

![Filtros ideales pasabajos, pasabanda y pasaaltos](Capitulo-12/images/fig01_filtros_ideales.svg)

*Figura 1. Amplitud (izquierda) y fase (derecha) de los tres filtros ideales sin distorsión. En naranja, la fase dentro de la banda de paso. La recta gris de pendiente $-t_o$ pasa por el origen.*

El pasabajos ideal, por ejemplo, es

$$H(\omega) = K\,\mathrm{rect}\left(\frac{\omega}{2\Omega}\right)e^{-j\omega t_o}.$$

Si la entrada tiene ancho de banda menor que $\Omega$, la salida es $K f(t-t_o)$, una copia escalada y retardada.

## 1.2 Los filtros ideales no son causales

Con la tabla de transformadas (Cap. 7) y la propiedad de desplazamiento, la respuesta al impulso del pasabajos ideal es

$$h(t) = \frac{K\Omega}{\pi}\,\mathrm{sinc}\big(\Omega(t-t_o)\big), \qquad \mathrm{sinc}(x)=\frac{\sin x}{x}.$$

La sinc se extiende hacia $t\to-\infty$. El sistema respondería **antes** de que llegue el impulso, así que es **no causal** y ningún circuito puede implementarlo. Aumentar $t_o$ reduce la parte de $h(t)$ con $t<0$, pero nunca la elimina.

> **Ejemplo 1.** Un pasabajos ideal tiene $K=2$, corte $\Omega = 2\pi\cdot 4000$ rad/s y retardo $t_o = 0{,}3$ ms.
>
> - El pico de $h(t)$ ocurre en $t=t_o$ y vale $K\Omega/\pi = 2\cdot 8000 = 16\,000$.
> - En $t=0$: $\Omega(0-t_o) = -8000\pi\cdot 0{,}0003 = -2{,}4\pi$, de modo que
>
> $$h(0) = 16\,000\cdot\frac{\sin(2{,}4\pi)}{2{,}4\pi} \approx 16\,000\cdot 0{,}126 \approx 2018 \neq 0.$$
>
> Como $h(0)\neq 0$ y $h(t)$ sigue oscilando para $t<0$, el filtro es no causal.
>
> - Si la entrada es una señal de audio limitada a 3 kHz, la salida sería $y(t) = 2f(t-0{,}3\ \text{ms})$.

![Respuesta al impulso del pasabajos ideal](Capitulo-12/images/fig04_h_ideal_no_causal.svg)

*Figura 2. Respuesta al impulso del Ejemplo 1. La parte sombreada ($t<0$) muestra que el sistema no es causal.*

## 1.3 Criterios prácticos de diseño

Como no podemos construir el ideal, buscamos una $\hat H(s)$ **realizable y estable** (todos los polos en el LHP) que cumpla tres criterios:

1. Amplitud $\lvert \hat H(j\omega)\rvert$ **tan plana como se necesite** en la banda de paso.
2. **Caída tan rápida como se necesite** fuera de la banda de paso.
3. Fase $\angle \hat H(j\omega)$ **tan lineal como se necesite** en la banda de paso.

Estos objetivos compiten entre sí. Las especificaciones más exigentes requieren una $\hat H(s)$ de **mayor orden**, es decir, un circuito más complejo. La fase solo importa dentro de la banda de paso, porque lo que cae en la banda de rechazo casi no llega a la salida.

## 1.4 Filtros no dispersivos

Hay una segunda forma aceptable de linealidad de fase. La fase es lineal **solo dentro de la banda de paso**, y la recta **no** necesita pasar por el origen. Un filtro así se llama **no dispersivo** (*nondispersive*).

![Fase de un pasabanda sin distorsión y uno no dispersivo](Capitulo-12/images/fig02_sin_distorsion_vs_no_dispersivo.svg)

*Figura 3. (a) Pasabanda sin distorsión: los dos tramos de fase están sobre la misma recta que pasa por el origen. (b) Pasabanda no dispersivo: cada tramo es lineal con pendiente $-t_o$, pero vale cero en $\pm\omega_c$.*

Un pasabanda no dispersivo centrado en $\omega_c$ con ancho $2\Omega$ es

$$H(\omega) = \mathrm{rect}\left(\frac{\omega-\omega_c}{2\Omega}\right)e^{-j(\omega-\omega_c)t_o} + \mathrm{rect}\left(\frac{\omega+\omega_c}{2\Omega}\right)e^{-j(\omega+\omega_c)t_o}.$$

**¿Qué le hace a una señal AM?** Sea la entrada $f(t) = m(t)\cos(\omega_c t)$, con $m(t)$ de banda angosta. Por la propiedad de modulación (Cap. 8), la salida es

$$y(t) = m(t-t_o)\cos(\omega_c t).$$

- El filtro no dispersivo retarda **la envolvente** $m(t)$, pero no la portadora.
- Un filtro sin distorsión retarda **la señal completa**: $f(t-t_o) = m(t-t_o)\cos(\omega_c(t-t_o))$.
- En ambos casos **la envolvente llega intacta**. Por eso los dos tipos de filtro cumplen los objetivos de diseño.

> **Ejemplo 2.** Un pulso AM tiene portadora $f_c = 4$ kHz y una envolvente gaussiana centrada en 2 ms. Pasa por un filtro con retardo $t_o = 1{,}0625$ ms.
>
> - La fase acumulada de la portadora es $\omega_c t_o = 2\pi\cdot 4000\cdot 1{,}0625\times10^{-3} = 8{,}5\pi$, que equivale a $\pi/2$ (módulo $2\pi$).
> - Salida sin distorsión: $m(t-t_o)\cos(\omega_c t - \pi/2) = m(t-t_o)\sin(\omega_c t)$.
> - Salida no dispersiva: $m(t-t_o)\cos(\omega_c t)$.
>
> Las dos salidas tienen **la misma envolvente**, centrada en $3{,}06$ ms. Solo difiere la fase de la portadora dentro de ella (Figura 4).

![Pulso AM a través de filtros sin distorsión y no dispersivo](Capitulo-12/images/fig03_am_no_dispersivo.svg)

*Figura 4. Entrada y salidas del Ejemplo 2. Las líneas discontinuas son las envolventes.*

**Retardo de fase y retardo de grupo.** En señales de banda angosta se definen dos retardos:

- el **retardo de fase**, $\tau_p = -\angle H(\omega_c)/\omega_c$, que afecta a la portadora;
- el **retardo de grupo**, $\tau_g = -\,d\angle H/d\omega$, que afecta a la envolvente.

En un filtro sin distorsión ambos valen $t_o$. En el filtro no dispersivo de arriba, $\tau_g = t_o$ pero $\tau_p = 0$. Si la fase **no** es lineal en la banda de paso, distintas frecuencias se retrasan distinto y la envolvente se ensancha. Eso es la **dispersión**.

> **Conexión con acústica/audio.** El oído es poco sensible a la fase absoluta. En cambio, es sensible a la **dispersión**, es decir, a un retardo de grupo que varía mucho con la frecuencia. En los transitorios de percusión o en los crossovers de altavoces, un retardo de grupo que cambia bruscamente cerca del corte se percibe como "ablandamiento" del ataque. Por eso, además de la curva de amplitud, se mira la curva de retardo de grupo (Página 5).

---

← [Índice del Cap. 12](C12-Indice) | [Siguiente: Filtros de 1er y 2º orden →](C12-2-Filtros-de-primer-y-segundo-orden)
