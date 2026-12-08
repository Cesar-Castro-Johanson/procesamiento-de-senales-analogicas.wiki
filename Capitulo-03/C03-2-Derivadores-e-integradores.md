# Cap. 3 · 2. Derivadores e integradores

← [Anterior: Amplificadores operacionales](C03-1-Amplificadores-operacionales) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Sistemas LTI →](C03-3-Sistemas-LTI)

Agregando capacitores o inductores se obtienen circuitos que **derivan** e **integran** señales. Como estas operaciones solo tienen sentido con señales que cambian en el tiempo, este es nuestro primer contacto con los circuitos **AC**.

## Capacitores e inductores como derivadores

Las relaciones $v$–$i$ del [Capítulo 1](C01-3-Elementos-ideales-de-circuito) ya son derivadas:

$$i = C\,\frac{dv}{dt} \quad (\text{capacitor}) \qquad\qquad v = L\,\frac{di}{dt} \quad (\text{inductor})$$

- El **capacitor** deriva el **voltaje** que se le impone: su corriente es proporcional a $dv/dt$.
- El **inductor** deriva la **corriente** que se le impone: su voltaje es proporcional a $di/dt$.

> **Ejemplo 1 (capacitor).** A un capacitor de 4 µF se le impone $v(t) = 10\cos(50t)\,\text{V}$.
>
> $$i(t) = C\,\frac{dv}{dt} = 4\times10^{-6} \cdot 10 \cdot (-50)\sin(50t) = -2\sin(50t)\,\text{mA}$$

> **Ejemplo 2 (inductor).** Por un inductor de 2 H circula una corriente en rampa $i(t) = 3t\,\text{A}$ para $t > 0$ (y cero antes).
>
> Para $t > 0$, $\;v = L\,\dfrac{di}{dt} = 2 \times 3 = 6\,\text{V}$, y para $t < 0$, $v = 0$. El voltaje es un **escalón**: $v(t) = 6\,u(t)\,\text{V}$, donde $u(t)$ es la función **escalón unitario** (vale 0 para $t < 0$ y 1 para $t > 0$).

## Derivador con op-amp

![Derivador e integrador con op-amp](Capitulo-03/images/fig08_derivador_integrador.svg)

En el circuito (a), $v_- \approx 0$ (tierra virtual). La corriente del capacitor es $C\,\dfrac{d}{dt}(v_s - 0)$ y, como $i_- \approx 0$, toda ella pasa por $R$ hacia la salida, donde vale $(0 - v_o)/R$. Igualando:

$$v_o(t) = -RC\,\frac{dv_s}{dt}$$

Con un inductor en la realimentación y un resistor en la entrada se obtiene otro derivador: $v_o = -\dfrac{L}{R}\,\dfrac{dv_s}{dt}$.

> **Ejemplo 3 (derivador).** Con $R = 10\,\text{k}\Omega$ y $C = 1\,\mu\text{F}$ ($RC = 0{,}01\,\text{s}$) y entrada $v_s(t) = 2\sin(100t)\,\text{V}$:
>
> $$v_o(t) = -0{,}01 \cdot 2 \cdot 100\cos(100t) = -2\cos(100t)\,\text{V}$$

## Capacitores e inductores como integradores

Integrando $i = C\,dv/dt$ entre un instante inicial $t_0$ y $t$:

$$v(t) = v(t_0) + \frac{1}{C}\int_{t_0}^{t} i(\tau)\,d\tau$$

El voltaje del capacitor depende del **valor inicial** $v(t_0)$ (el **estado inicial**) y de la **integral** de la corriente desde $t_0$. De la misma forma, para el inductor:

$$i(t) = i(t_0) + \frac{1}{L}\int_{t_0}^{t} v(\tau)\,d\tau$$

> **Ejemplo 4 (capacitor como integrador).** Un capacitor de 0,5 F tiene $v(0) = 2\,\text{V}$ y recibe $i(t) = e^{-t}\,\text{A}$ para $t > 0$.
>
> $$v(t) = 2 + \frac{1}{0{,}5}\int_0^t e^{-\tau}\,d\tau = 2 + 2\,(1 - e^{-t}) = 4 - 2e^{-t}\,\text{V}$$
>
> El voltaje empieza en 2 V y tiende a 4 V.

### El voltaje del capacitor no puede "saltar"

> **El voltaje de un capacitor es continuo**, aunque su corriente cambie bruscamente. Del mismo modo, **la corriente de un inductor es continua**.

**¿Por qué?** Un salto de voltaje en un capacitor implicaría un salto en su carga ($q = Cv$) y en su energía ($\tfrac12 Cv^2$). Agregar carga o energía en tiempo cero requeriría corriente infinita, algo imposible en un circuito real. El mismo razonamiento, con $\tfrac12 Li^2$, vale para el inductor.

![Un pulso de corriente cargando un capacitor](Capitulo-03/images/fig09_capacitor_integrador.svg)

> **Ejemplo 5 (corriente por tramos).** Un capacitor de 0,5 F, inicialmente descargado, recibe 1 A entre $t = 0$ y $t = 2\,\text{s}$, y cero después.
>
> - **Para $0 < t < 2$:** $\;v(t) = 0 + \dfrac{1}{0{,}5}\int_0^t 1\,d\tau = 2t\,\text{V}$.
> - **En $t = 2$:** por continuidad, $v(2) = 4\,\text{V}$.
> - **Para $t > 2$:** la corriente es cero, así que $v(t) = v(2) = 4\,\text{V}$ para siempre.
>
> La corriente salta en $t = 0$ y en $t = 2$, pero el voltaje no.

> **Ejemplo 6 (inductor como integrador).** A un inductor de 2 H, con $i(t) = 0$ para $t < 0$, se le aplica $v(t) = 4\,u(t)\,\text{V}$.
>
> $$i(t) = 0 + \frac{1}{2}\int_0^t 4\,d\tau = 2t\,\text{A} \quad (t > 0), \qquad \text{es decir,} \quad i(t) = 2t\,u(t)\,\text{A}$$

## Integrador con op-amp

Intercambiando el capacitor y el resistor del derivador se obtiene el integrador (figura b). La corriente de entrada $v_s/R$ pasa toda por el capacitor, donde vale $C\,\dfrac{d}{dt}(0 - v_o)$:

$$v_s(t) \approx -RC\,\frac{dv_o}{dt} \;\;\Rightarrow\;\; v_o(t) \approx v_o(t_0) - \frac{1}{RC}\int_{t_0}^{t} v_s(\tau)\,d\tau$$

Con un inductor en la entrada y un resistor en la realimentación: $\;v_o(t) \approx v_o(t_0) - \dfrac{R}{L}\int_{t_0}^{t} v_s(\tau)\,d\tau$.

> **Ejemplo 7 (integrador y saturación).** Un integrador con $R = 100\,\text{k}\Omega$ y $C = 1\,\mu\text{F}$ ($RC = 0{,}1\,\text{s}$), con $v_o(0) = 0$ y $v_b = 12\,\text{V}$, recibe $v_s = 1\,\text{V}$ constante desde $t = 0$.
>
> $$v_o(t) = -\frac{1}{0{,}1}\int_0^t 1\,d\tau = -10\,t\,\text{V}$$
>
> La salida es una rampa descendente, pero no puede bajar de −12 V: en $t = 1{,}2\,\text{s}$ el op-amp se **satura** y el circuito deja de integrar.
>
> ![Rampa del integrador hasta la saturación](Capitulo-03/images/fig10_integrador_rampa.svg)

---

← [Anterior: Amplificadores operacionales](C03-1-Amplificadores-operacionales) | [Índice del Cap. 3](C03-Indice) | [Siguiente: Sistemas LTI →](C03-3-Sistemas-LTI)
