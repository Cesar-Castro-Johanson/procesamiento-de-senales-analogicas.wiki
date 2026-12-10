# Cap. 12 · 4. Filtros Butterworth pasabajos

← [Anterior: Sistemas de 2º orden y factor Q](C12-3-Sistemas-de-segundo-orden-y-factor-Q) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Implementación en cascada →](C12-5-Implementacion-en-cascada)

---

## 4.1 La respuesta de amplitud de Butterworth

Un **filtro Butterworth pasabajos de orden $n$** se define por su respuesta de amplitud:

$$\lvert H(\omega)\rvert = \frac{1}{\sqrt{1+\left(\dfrac{\omega}{\Omega}\right)^{2n}}}, \qquad \Omega>0,\ n\geq 1.$$

Sus propiedades principales son las siguientes.

- **Corte de 3 dB.** En $\omega = \Omega$, $\lvert H\rvert^2 = 1/2$ (−3 dB) para **todo** $n$. $\Omega$ es el ancho de banda de 3 dB.
- **Banda de paso.** Para $\omega \ll \Omega$, $\lvert H\rvert \approx 1$. La curva es **máximamente plana** (*maximally flat*): tiene el máximo número posible de derivadas nulas en $\omega = 0$ para un orden dado.
- **Banda de rechazo.** Para $\omega \gg \Omega$, $\lvert H\rvert \approx (\Omega/\omega)^n$. La caída es de **$-20n$ dB/década**, o $\approx -6n$ dB/octava.
- **Límite.** Al crecer $n$, la curva se acerca al rectángulo ideal.

![Respuesta de amplitud Butterworth](Capitulo-12/images/fig13_butterworth_magnitud.svg)

*Figura 1. (a) $\lvert H\rvert^2$ en escala lineal y (b) $\lvert H\rvert$ en dB, para $n = 1, 2, 4, 8$. Todas las curvas pasan por −3 dB en $\omega = \Omega$.*

> **Ejemplo 1 (elegir el orden).** Antes de un conversor A/D se necesita un pasabajos con corte de 3 dB en $\Omega$ que atenúe **al menos 48 dB** en $2\Omega$, una octava más arriba. Se pide $10\log_{10}\big(1 + 2^{2n}\big) \geq 48$, es decir,
>
> $$n \geq \frac{\log_{10}\left(10^{4{,}8}-1\right)}{2\log_{10}2} \approx 7{,}97 \quad\Rightarrow\quad n = 8.$$
>
> Verificación: con $n = 8$, la atenuación en $2\Omega$ es $10\log_{10}(1+2^{16}) \approx 48{,}2$ dB. Con $n = 7$ sería solo ≈ 42,1 dB.

## 4.2 De la amplitud a la función de transferencia

Conocemos $\lvert H(\omega)\rvert$, pero para construir el circuito necesitamos $\hat H(s)$. Para un sistema real y estable se cumple

$$\lvert H(\omega)\rvert^2 = H(\omega)H^{\ast}(\omega) = \hat H(j\omega)\hat H(-j\omega).$$

Escribimos $(\omega/\Omega)^{2n} = \big(j\omega/j\Omega\big)^{2n}$ y reemplazamos $j\omega \to s$:

$$\hat H(s)\,\hat H(-s) = \frac{1}{1+\left(\dfrac{s}{j\Omega}\right)^{2n}}.$$

El producto tiene $2n$ polos, que son las soluciones de $\left(s/j\Omega\right)^{2n} = -1 = e^{jm\pi}$ con $m$ impar. Tomando la raíz $2n$-ésima:

$$s = j\Omega\,e^{j\frac{\pi m}{2n}} = \Omega\angle 90^\circ\left(1+\frac{m}{n}\right).$$

- Con $m = 1, 3, 5, \ldots < 2n$ obtenemos $n$ polos en el **LHP**. Esos son los que asignamos a $\hat H(s)$, porque garantizan la estabilidad.
- Los otros $n$ polos, con $m$ impar negativo, están en el RHP y pertenecen a $\hat H(-s)$.
- Los polos complejos del LHP aparecen en **pares conjugados**, como se necesita para que $\hat H(s)$ tenga coeficientes reales.

> **Resultado principal.** Los $n$ polos de un Butterworth estable de orden $n$ y corte $\Omega$ están **uniformemente distribuidos sobre una semicircunferencia de radio $\Omega$ en el LHP**, separados $180^\circ/n$:
>
> $$p_m = \Omega\angle 90^\circ\left(1+\frac{m}{n}\right), \qquad m = 1, 3, 5, \ldots < 2n.$$

![Polos de filtros Butterworth](Capitulo-12/images/fig14_polos_butterworth.svg)

*Figura 2. Polos de $\hat H(s)$ (rojo) y de $\hat H(-s)$ (gris) para (a) $n=5$ con $f_c = 3$ kHz y (b) $n=8$ normalizado.*

Si queremos ganancia de continua 1, la ganancia del numerador es $K = \prod \lvert p_m\rvert = \Omega^n$:

$$\hat H(s) = \frac{\Omega^n}{(s-p_1)(s-p_3)\cdots(s-p_{2n-1})}.$$

> **Ejemplo 2 ($n = 2$).** Con $m = 1, 3$, los polos son $\Omega\angle 135^\circ$ y $\Omega\angle 225^\circ$, es decir, $-\frac{\Omega}{\sqrt2}\pm j\frac{\Omega}{\sqrt2}$. Entonces
>
> $$\hat H(s) = \frac{\Omega^2}{s^2 + \sqrt{2}\,\Omega s + \Omega^2}.$$
>
> Es una sección de 2º orden con $\omega_o = \Omega$, $2\alpha = \sqrt2\,\Omega$ y $Q = 1/\sqrt2 \approx 0{,}707$. Por eso "$Q = 0{,}707$" es sinónimo de "Butterworth de 2º orden". Se puede verificar con álgebra que $\hat H(s)\hat H(-s) = 1/\big(1+(s/j\Omega)^4\big)$.

> **Ejemplo 3 ($n = 5$, $f_c = 3$ kHz).** $\Omega = 2\pi\cdot 3000 \approx 18{,}85$ krad/s y los polos están separados $180^\circ/5 = 36^\circ$:
>
> | $m$ | ángulo | polo [krad/s] |
> |---|---|---|
> | 1 | 108° | $-5{,}825 + j17{,}927$ |
> | 3 | 144° | $-15{,}250 + j11{,}079$ |
> | 5 | 180° | $-18{,}850$ |
> | 7 | 216° | $-15{,}250 - j11{,}079$ |
> | 9 | 252° | $-5{,}825 - j17{,}927$ |
>
> Agrupando los pares conjugados, cada par da un factor $s^2 + 2\Omega\sin(\pi m/2n)\,s + \Omega^2$:
>
> $$\hat H(s) = \frac{\Omega}{s+\Omega}\cdot\frac{\Omega^2}{s^2 + 11\,650\,s + \Omega^2}\cdot\frac{\Omega^2}{s^2 + 30\,499\,s + \Omega^2},\qquad \Omega^2 \approx 3{,}553\times10^8.$$
>
> Las dos secciones de 2º orden tienen $Q = 1{,}618$ (polos cerca del eje $j\omega$) y $Q = 0{,}618$.

## 4.3 Tabla de Q de las secciones

Cada par conjugado $m$ aporta una sección de 2º orden con $\omega_o = \Omega$ y

$$Q_m = \frac{1}{2\sin\left(\dfrac{\pi m}{2n}\right)}.$$

Esta tabla vale para cualquier $\Omega$:

| $n$ | Q de las secciones de 2º orden | ¿sección de 1er orden? |
|---|---|---|
| 2 | 0,707 | no |
| 3 | 1,000 | sí |
| 4 | 1,307 · 0,541 | no |
| 5 | 1,618 · 0,618 | sí |
| 6 | 1,932 · 0,707 · 0,518 | no |
| 7 | 2,247 · 0,802 · 0,555 | sí |
| 8 | 2,563 · 0,900 · 0,601 · 0,510 | no |

A mayor orden, el par de polos más cercano al eje $j\omega$ tiene **$Q$ más alto**. Un buen pasabajos de orden alto necesita al menos una sección casi resonante.

> **Conexión con acústica/audio.** El crossover **Linkwitz-Riley** de 4º orden, estándar en sistemas de PA y monitores de estudio, se obtiene poniendo en cascada **dos Butterworth de 2º orden idénticos** ($Q = 0{,}707$ cada uno). El resultado vale −6 dB en el corte, de modo que las salidas pasabajos y pasaaltos suman una respuesta de amplitud plana. Muchos filtros antialiasing de interfaces de audio son Butterworth de orden 4 a 8.

---

← [Anterior: Sistemas de 2º orden y factor Q](C12-3-Sistemas-de-segundo-orden-y-factor-Q) | [Índice del Cap. 12](C12-Indice) | [Siguiente: Implementación en cascada →](C12-5-Implementacion-en-cascada)
