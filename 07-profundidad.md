# Demostración 7. Teorema 3.4 (Beneficio de la profundidad)

## 7.1 Enunciado

$$m(x)=2\,\mathrm{ReLU}(x)-4\,\mathrm{ReLU}\bigl(x-\tfrac12\bigr).$$

Para todo $k\ge1$:

1. $m^{\circ k}$ (es decir, $m$ compuesta $k$ veces) se calcula exactamente en $[0,1]$ con una red ReLU de $k$ capas ocultas de ancho 2.
2. $m^{\circ k}$ tiene $2^k$ tramos lineales en $[0,1]$.
3. Toda red ReLU de **una** capa oculta que coincida con $m^{\circ k}$ en $[0,1]$ necesita al menos $2^k-1$ neuronas.

## 7.2 Paso 0: $m$ es la función "tienda"

* Si $0\le x\le\frac12$: $\mathrm{ReLU}(x)=x$ y $\mathrm{ReLU}(x-\frac12)=0$, así que $m(x)=2x$.
* Si $\frac12\le x\le1$: $\mathrm{ReLU}(x)=x$ y $\mathrm{ReLU}(x-\frac12)=x-\frac12$, así que $m(x)=2x-4x+2=2-2x$.

En particular, $m([0,1])=[0,1]$: $m$ manda $[0,1]$ en sí mismo, y por eso se puede componer consigo misma en $[0,1]$.

## 7.3 Prueba de (1): red profunda de ancho 2

Se define la red, para $x\in[0,1]$:

$$\text{capa 1:}\quad h^{(1)}_1=\mathrm{ReLU}(x),\qquad h^{(1)}_2=\mathrm{ReLU}\bigl(x-\tfrac12\bigr)$$

$$\text{capa }j\ (2\le j\le k):\quad h^{(j)}_1=\mathrm{ReLU}\bigl(2h^{(j-1)}_1-4h^{(j-1)}_2\bigr),\qquad h^{(j)}_2=\mathrm{ReLU}\bigl(2h^{(j-1)}_1-4h^{(j-1)}_2-\tfrac12\bigr)$$

$$\text{salida:}\quad y=2h^{(k)}_1-4h^{(k)}_2.$$

Cada capa es lineal (pesos $2,-4$ y sesgos $0,-\frac12$) seguida de ReLU, con 2 neuronas.

**Afirmación.** $2h^{(j)}_1-4h^{(j)}_2=m^{\circ j}(x)$ para $j=1,\dots,k$.

* $j=1$: $2\mathrm{ReLU}(x)-4\mathrm{ReLU}(x-\frac12)=m(x)$, por definición.
* De $j-1$ a $j$: por hipótesis de inducción, la entrada lineal de la capa $j$ es $u=m^{\circ(j-1)}(x)$. Entonces $h^{(j)}_1=\mathrm{ReLU}(u)$ y $h^{(j)}_2=\mathrm{ReLU}(u-\frac12)$, y
$$2h^{(j)}_1-4h^{(j)}_2=m(u)=m\bigl(m^{\circ(j-1)}(x)\bigr)=m^{\circ j}(x).$$

Con $j=k$, la salida es $y=m^{\circ k}(x)$ exactamente. $\square$

## 7.4 Prueba de (2): $2^k$ tramos lineales (diente de sierra)

**Afirmación.** Se parte $[0,1]$ en $2^k$ intervalos $I_i=\bigl[\frac{i}{2^k},\frac{i+1}{2^k}\bigr]$, $i=0,\dots,2^k-1$. En cada $I_i$, $m^{\circ k}$ es lineal:

* sube de 0 a 1 (pendiente $+2^k$) si $i$ es par;
* baja de 1 a 0 (pendiente $-2^k$) si $i$ es impar.

**Base, $k=1$.** En $I_0=[0,\frac12]$, $m(x)=2x$ sube de 0 a 1. En $I_1=[\frac12,1]$, $m(x)=2-2x$ baja de 1 a 0. Las pendientes son $\pm2$. ✓

**Paso inductivo.** Se supone cierto para $k$ y se escribe $m^{\circ(k+1)}(x)=m^{\circ k}\bigl(m(x)\bigr)$.

* *Mitad izquierda, $x\in[0,\frac12]$:* $m(x)=2x$ recorre $[0,1]$ de forma creciente, y $m^{\circ(k+1)}(x)=m^{\circ k}(2x)$. El intervalo $I_i$ de $m^{\circ k}$, en la variable $2x$, corresponde a $x\in\bigl[\frac{i}{2^{k+1}},\frac{i+1}{2^{k+1}}\bigr]$, que es el intervalo $i$ del nivel $k+1$. El patrón sube/baja se conserva, y la pendiente se multiplica por 2: $\pm2^{k+1}$.
* *Mitad derecha, $x\in[\frac12,1]$:* $m(x)=2-2x$ recorre $[0,1]$ de forma **decreciente**, y $m^{\circ(k+1)}(x)=m^{\circ k}(2-2x)$. El intervalo $I_{i'}$ de $m^{\circ k}$ corresponde al intervalo $i=2^{k+1}-1-i'$ del nivel $k+1$, recorrido al revés: lo que subía ahora baja y viceversa. Como $2^{k+1}-1$ es impar, $i$ e $i'$ tienen paridad distinta. Por tanto la regla "par sube, impar baja" se mantiene, con pendientes $\pm2^{k+1}$.

Hay así $2^{k+1}$ intervalos, todos lineales y con pendientes que alternan entre $+2^{k+1}$ y $-2^{k+1}$. Como dos tramos vecinos tienen pendientes distintas, no se pueden unir en uno solo. El número de tramos lineales es exactamente $2^{k+1}$. $\square$

En particular, $m^{\circ k}$ tiene **$2^k-1$ puntos de quiebre** en $(0,1)$, los puntos $\frac{i}{2^k}$ con $i=1,\dots,2^k-1$, donde la pendiente cambia de signo.

## 7.5 Prueba de (3): una sola capa necesita $2^k-1$ neuronas

**Paso 1. Forma de una red de una capa oculta con $N$ neuronas.**

$$g(x)=c+\sum_{j=1}^N\alpha_j\,\mathrm{ReLU}(w_jx+b_j).$$

**Paso 2. Cada neurona tiene a lo sumo un quiebre.** Si $w_j\neq0$, $\mathrm{ReLU}(w_jx+b_j)$ es lineal a cada lado de $x_j=-b_j/w_j$: vale $0$ de un lado y $w_jx+b_j$ del otro. Si $w_j=0$, es constante. En ambos casos su pendiente solo puede cambiar en $x_j$.

**Paso 3. Quiebres de la suma.** Fuera del conjunto $\{x_1,\dots,x_N\}$, cada término es localmente lineal, así que $g$ también lo es. La pendiente de $g$ solo puede cambiar en esos puntos: $g$ tiene **a lo sumo $N$** puntos de quiebre, es decir, a lo sumo $N+1$ tramos.

**Paso 4. Comparar.** Si $g=m^{\circ k}$ en $[0,1]$, $g$ tiene que cambiar de pendiente en los $2^k-1$ quiebres de $m^{\circ k}$ (paso 7.4). Cada uno tiene que ser algún $x_j$. Luego

$$N\ \ge\ 2^k-1.\qquad\blacksquare$$

## 7.6 Conclusión

| Arquitectura | Neuronas para calcular $m^{\circ k}$ |
|:--|:-:|
| profunda: $k$ capas de ancho 2 | $2k$ |
| superficial: 1 capa oculta | $\ge2^k-1$ |

Con $k=10$: 20 neuronas en profundidad frente a al menos 1023 en una sola capa. La profundidad compone funciones, y con eso el número de tramos se duplica en cada capa; el ancho solo los suma.
