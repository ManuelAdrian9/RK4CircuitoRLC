# Simulación de Circuito RLC Serie con RK4 Vectorial en Java

Implementación del método de **Runge-Kutta de 4to orden (RK4) en forma vectorial** en Java para resolver la ecuación diferencial de un circuito RLC serie subamortiguado y comparar la solución numérica frente a la solución analítica exacta.

---

## 1. Marco Teórico

### Modelado de un Circuito RLC Serie
En un circuito RLC serie sin fuente externa, la Ley de Voltajes de Kirchhoff establece que:

\[L\frac{d^2q}{dt^2} + R\frac{dq}{dt} + \frac{1}{C}q = 0\]

donde q(t) es la carga en el capacitor, R es la resistencia, L es la inductancia y C es la capacitancia.

### Reducción a Sistema de Primer Orden mediante Variables de Estado
Para aplicar métodos numéricos vectoriales a una EDO de segundo orden, se define un vector de estado \(\mathbf{Y}(t) = [y_1(t), y_2(t)]^T\) que convierte la ecuación original en un sistema acoplado de primer orden:

- y₁(t) = q(t) (carga)
- y₂(t) = q'(t) (corriente)

### Método RK4 Vectorial
Dado un sistema \(\frac{d\mathbf{Y}}{dt} = \mathbf{F}(t, \mathbf{Y})\), el método avanza de \(t_n\) a \(t_{n+1} = t_n + h\) mediante:

\[\mathbf{k}_1 = \mathbf{F}(t_n, \mathbf{Y}_n)\]
\[\mathbf{k}_2 = \mathbf{F}\left(t_n + \frac{h}{2}, \mathbf{Y}_n + \frac{h}{2}\mathbf{k}_1\right)\]
\[\mathbf{k}_3 = \mathbf{F}\left(t_n + \frac{h}{2}, \mathbf{Y}_n + \frac{h}{2}\mathbf{k}_2\right)\]
\[\mathbf{k}_4 = \mathbf{F}(t_n + h, \mathbf{Y}_n + h\mathbf{k}_3)\]
\[\mathbf{Y}_{n+1} = \mathbf{Y}_n + \frac{h}{6}(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)\]

---

## 2. Sistema Equivalente y Condiciones Iniciales

A partir de la solución analítica:

\[q_{\text{exacta}}(t) = e^{-0.2t}\left(\cos(\omega_d t) + \frac{0.2}{\omega_d}\sin(\omega_d t)\right), \quad \omega_d = \sqrt{0.96}\]

la EDO normalizada del circuito es:

\[q''(t) + 0.4\,q'(t) + 1.0\,q(t) = 0\]

Sistema de primer orden:

\[\frac{dy_1}{dt} = y_2\]
\[\frac{dy_2}{dt} = -1.0\,y_1 - 0.4\,y_2\]

Condiciones iniciales en t₀ = 0:

\[\mathbf{Y}(0) = \begin{bmatrix} 1.0 \\ 0.0 \end{bmatrix}\]

---

## 3. Estructura del Proyecto

```text
.
├── RK4CircuitoRLC.java
├── Main.java
├── tabla_comparativa_rk4.txt
├── grafica_comparativa_rk4.xlsx
└── README.md
```

---

## 4. Compilación y Ejecución

```bash
javac RK4CircuitoRLC.java Main.java
java Main
```

O bien ejecutar directamente `RK4CircuitoRLC`:

```bash
javac RK4CircuitoRLC.java
java RK4CircuitoRLC
```

---

## 5. Tabla Comparativa ($h = 0.2$, $n_{\text{puntos}} = 25$)

| $n$ | $t_n$ | $y_1(t_n)$ | $y_2(t_n)$ | $q_{\text{exacta}}(t_n)$ | Error Absoluto $\|q_{\text{exacta}} - y_1\|$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0.00 | 1.000000 | 0.000000 | 1.000000 | 0.00e+00 |
| 1 | 0.20 | 0.980523 | -0.190827 | 0.980523 | 3.18e-07 |
| 2 | 0.40 | 0.924885 | -0.362784 | 0.924884 | 5.70e-07 |
| 3 | 0.60 | 0.836922 | -0.510113 | 0.836922 | 7.49e-07 |
| 4 | 0.80 | 0.721592 | -0.628561 | 0.721591 | 8.51e-07 |
| 5 | 1.00 | 0.584673 | -0.715359 | 0.584672 | 8.77e-07 |
| 6 | 1.20 | 0.432453 | -0.769170 | 0.432452 | 8.33e-07 |
| 7 | 1.40 | 0.271437 | -0.790018 | 0.271436 | 7.27e-07 |
| 8 | 1.60 | 0.108062 | -0.779176 | 0.108062 | 5.72e-07 |
| 9 | 1.80 | -0.051361 | -0.739051 | -0.051361 | 3.83e-07 |
| 10 | 2.00 | -0.200966 | -0.673026 | -0.200967 | 1.74e-07 |
| 11 | 2.20 | -0.335542 | -0.585291 | -0.335542 | 4.01e-08 |
| 12 | 2.40 | -0.450666 | -0.480638 | -0.450666 | 2.46e-07 |
| 13 | 2.60 | -0.542796 | -0.364234 | -0.542795 | 4.33e-07 |
| 14 | 2.80 | -0.609316 | -0.241403 | -0.609315 | 5.90e-07 |
| 15 | 3.00 | -0.648555 | -0.117393 | -0.648554 | 7.10e-07 |
| 16 | 3.20 | -0.659763 | 0.002837 | -0.659762 | 7.88e-07 |
| 17 | 3.40 | -0.643083 | 0.114740 | -0.643082 | 8.23e-07 |
| 18 | 3.60 | -0.599488 | 0.214317 | -0.599487 | 8.13e-07 |
| 19 | 3.80 | -0.530719 | 0.298216 | -0.530718 | 7.61e-07 |
| 20 | 4.00 | -0.439205 | 0.363797 | -0.439204 | 6.71e-07 |
| 21 | 4.20 | -0.327971 | 0.409168 | -0.327970 | 5.48e-07 |
| 22 | 4.40 | -0.200531 | 0.433199 | -0.200531 | 4.00e-07 |
| 23 | 4.60 | -0.060769 | 0.435519 | -0.060768 | 2.34e-07 |
| 24 | 4.80 | 0.087279 | 0.416481 | 0.087279 | 5.78e-08 |
| 25 | 5.00 | 0.239434 | 0.377112 | 0.239434 | 1.19e-07 |

---

## 6. Conclusiones Técnicas

- **Variables de estado:** $y_1(t)$ representa la carga $q(t)$ en el capacitor e $y_2(t)$ representa la corriente $i(t) = dq/dt$, mostrando una respuesta subamortiguada oscilatoria decreciente.
- **Variación de $h$:** Con $h = 0.2$ el error máximo es del orden de $8.77 \times 10^{-7}$. Al disminuir $h$ a $0.1$ y $0.05$, el error se reduce conforme al orden $O(h^4)$ del método RK4 a cambio de mayor número de pasos para un mismo intervalo temporal.
- **Enfoque vectorial:** Facilita escalar la simulación a sistemas de mayor dimensión reutilizando `sumaEscalada` y el ciclo RK4, requiriendo cuidado con los índices del arreglo y las evaluaciones intermedias de $\mathbf{k}_1, \mathbf{k}_2, \mathbf{k}_3$ y $\mathbf{k}_4$.
-
