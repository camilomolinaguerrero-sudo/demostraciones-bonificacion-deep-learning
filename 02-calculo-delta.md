# Demostración 2. Cálculo de $\delta^r_{nj}$ y verificación de $f'(z)=af(z)(1-f(z))$ (§2.8–2.9)

## 2.1 Notación completa

* Hay $N$ muestras de entrenamiento $(\mathbf y_n,\mathbf x_n)$, $n=1,\dots,N$.
* La red tiene $L$ capas: $L-1$ ocultas y la de salida. La capa $r$ tiene $k_r$ neuronas, y la entrada tiene $k_0=l$ componentes.
* $f$ es la función de activación, derivable.
* El vector de pesos de la neurona $j$ de la capa $r$, con el sesgo en la primera posición, es (ec. 2.2)
$$\boldsymbol\theta^r_j=\bigl[\theta^r_{j0},\ \theta^r_{j1},\ \dots,\ \theta^r_{jk_{r-1}}\bigr]^T.$$
Aquí $\theta^r_{jm}$ es el peso de la conexión que va de la neurona $m$ de la capa $r-1$ a la neurona $j$ de la capa $r$, y $\theta^r_{j0}$ es el sesgo.
* $y^r_{nm}$ es la salida de la neurona $m$ de la capa $r$ cuando se presenta $\mathbf x_n$. Por convención $y^r_{n0}\equiv1$ (la "entrada" del sesgo), y en la capa de entrada $y^0_{nm}=x_{nm}$. (La nota escribe esta condición como $y^1_{nm}=x_{nm}$. Aquí se llama capa 0 a la entrada para que la fórmula (2.5) valga sin cambios también en $r=1$; el contenido es el mismo.)
* $\mathbf y^{r-1}_n=[1,\ y^{r-1}_{n1},\ \dots,\ y^{r-1}_{nk_{r-1}}]^T$.
* El combinador lineal de la neurona $j$ de la capa $r$ es (ec. 2.5)
$$z^r_{nj}=\sum_{m=1}^{k_{r-1}}\theta^r_{jm}\,y^{r-1}_{nm}+\theta^r_{j0}=\sum_{m=0}^{k_{r-1}}\theta^r_{jm}\,y^{r-1}_{nm}={\boldsymbol\theta^r_j}^T\mathbf y^{r-1}_n.$$
La segunda igualdad mete el sesgo en la suma usando $y^{r-1}_{n0}=1$, y la tercera es la definición de producto punto.
* La salida de la neurona es $y^r_{nj}=f(z^r_{nj})$, y en la última capa $\hat y_{nj}=y^L_{nj}=f(z^L_{nj})$.
* La pérdida es (ec. 2.4)
$$J=\sum_{n=1}^NJ_n,\qquad J_n=\frac12\sum_{k=1}^{k_L}(\hat y_{nk}-y_{nk})^2.$$
* Definición clave: $\displaystyle\delta^r_{nj}:=\frac{\partial J_n}{\partial z^r_{nj}}$, la sensibilidad de la pérdida de la muestra $n$ respecto a la entrada neta de la neurona $j$ de la capa $r$.

## 2.2 Qué se va a demostrar

**Teorema (backpropagation).** Con la notación anterior:

(a) $\dfrac{\partial J_n}{\partial\boldsymbol\theta^r_j}=\delta^r_{nj}\,\mathbf y^{r-1}_n$ para toda capa $r$ y neurona $j$.

(b) $\delta^L_{nj}=e_{nj}\,f'(z^L_{nj})$, con $e_{nj}=\hat y_{nj}-y_{nj}$.

(c) $\delta^{r-1}_{nj}=\Bigl(\sum_{k=1}^{k_r}\delta^r_{nk}\theta^r_{kj}\Bigr)f'(z^{r-1}_{nj})$ para $r=L,L-1,\dots,2$.

(d) La corrección de gradiente descendente es $\Delta\boldsymbol\theta^r_j=-\mu\sum_{n=1}^N\delta^r_{nj}\,\mathbf y^{r-1}_n$.

(e) Si $f(z)=1/(1+e^{-az})$, entonces $f'(z)=a\,f(z)\bigl(1-f(z)\bigr)$.

## 2.3 Herramienta: regla de la cadena multivariable

Si $J$ depende de una variable $u$ solo a través de las funciones $v_1(u),\dots,v_K(u)$, es decir, $J=\Psi(v_1(u),\dots,v_K(u))$, entonces

$$\frac{\partial J}{\partial u}=\sum_{k=1}^K\frac{\partial J}{\partial v_k}\,\frac{\partial v_k}{\partial u}.$$

Si la dependencia pasa por una sola función ($K=1$), la suma tiene un único término.

## 2.4 Prueba de (a): gradiente respecto a $\boldsymbol\theta^r_j$ (§2.8)

**Paso 1. Por dónde entra $\boldsymbol\theta^r_j$ en $J_n$.** Los pesos $\theta^r_{j0},\dots,\theta^r_{jk_{r-1}}$ solo aparecen en la fórmula de $z^r_{nj}$.

* No aparecen en $z^r_{nk}$ con $k\neq j$, porque esas usan $\boldsymbol\theta^r_k$.
* No aparecen en las capas $1,\dots,r-1$, que se calculan antes.
* Las capas $r+1,\dots,L$ dependen de ellos solo a través de $y^r_{nj}=f(z^r_{nj})$.

Así que $J_n$ depende de $\boldsymbol\theta^r_j$ únicamente a través de la variable escalar $z^r_{nj}$. Por la regla de la cadena con $K=1$, para cada componente $m=0,1,\dots,k_{r-1}$:

$$\frac{\partial J_n}{\partial\theta^r_{jm}}=\frac{\partial J_n}{\partial z^r_{nj}}\cdot\frac{\partial z^r_{nj}}{\partial\theta^r_{jm}}.$$

**Paso 2. Derivada del combinador lineal.** Se cambia el índice de la suma a $s$ para no confundirlo con $m$:

$$z^r_{nj}=\sum_{s=0}^{k_{r-1}}\theta^r_{js}\,y^{r-1}_{ns}=\theta^r_{j0}y^{r-1}_{n0}+\theta^r_{j1}y^{r-1}_{n1}+\cdots+\theta^r_{jk_{r-1}}y^{r-1}_{nk_{r-1}}.$$

Al derivar respecto a $\theta^r_{jm}$:

* Los factores $y^{r-1}_{ns}$ son constantes, porque son salidas de la capa anterior y no dependen de los pesos de la capa $r$.
* El término $s$ de la suma tiene derivada $y^{r-1}_{ns}$ si $s=m$ y $0$ si $s\neq m$. Es decir, $\frac{\partial\theta^r_{js}}{\partial\theta^r_{jm}}=\delta_{sm}$ (delta de Kronecker).

Por tanto

$$\frac{\partial z^r_{nj}}{\partial\theta^r_{jm}}=\sum_{s=0}^{k_{r-1}}\delta_{sm}\,y^{r-1}_{ns}=y^{r-1}_{nm}.$$

En particular, para $m=0$ (el sesgo) la derivada es $y^{r-1}_{n0}=1$.

**Paso 3. Juntar.** Con la definición de $\delta^r_{nj}$:

$$\frac{\partial J_n}{\partial\theta^r_{jm}}=\delta^r_{nj}\,y^{r-1}_{nm},\qquad m=0,1,\dots,k_{r-1}.$$

**Paso 4. Forma vectorial.** Se apilan las $k_{r-1}+1$ derivadas en un vector columna:

$$\frac{\partial J_n}{\partial\boldsymbol\theta^r_j}=\begin{bmatrix}\delta^r_{nj}\,y^{r-1}_{n0}\\ \delta^r_{nj}\,y^{r-1}_{n1}\\ \vdots\\ \delta^r_{nj}\,y^{r-1}_{nk_{r-1}}\end{bmatrix}=\delta^r_{nj}\begin{bmatrix}1\\ y^{r-1}_{n1}\\ \vdots\\ y^{r-1}_{nk_{r-1}}\end{bmatrix}=\delta^r_{nj}\,\mathbf y^{r-1}_n.$$

Esto prueba (a). $\square$

## 2.5 Prueba de (d): regla de actualización (ec. 2.6)

El gradiente descendente sobre la pérdida total (ec. 2.3) es

$$\Delta\boldsymbol\theta^r_j=-\mu\,\frac{\partial J}{\partial\boldsymbol\theta^r_j}\bigg|_{\boldsymbol\theta^r_j(\text{old})}.$$

Como $J=\sum_nJ_n$ y la derivada de una suma es la suma de las derivadas,

$$\frac{\partial J}{\partial\boldsymbol\theta^r_j}=\frac{\partial}{\partial\boldsymbol\theta^r_j}\sum_{n=1}^NJ_n=\sum_{n=1}^N\frac{\partial J_n}{\partial\boldsymbol\theta^r_j}.$$

Al sustituir (a):

$$\Delta\boldsymbol\theta^r_j=-\mu\sum_{n=1}^N\delta^r_{nj}\,\mathbf y^{r-1}_n,\qquad r=1,2,\dots,L.$$

Los vectores $\mathbf y^{r-1}_n$ salen del paso hacia adelante. Lo único que falta es calcular los $\delta^r_{nj}$, y de eso se ocupan (b) y (c). $\square$

## 2.6 Prueba de (b): capa de salida, $r=L$ (ec. 2.7)

**Paso 1. Escribir $J_n$ en función de las $z^L$.** Como $\hat y_{nk}=f(z^L_{nk})$,

$$J_n=\frac12\sum_{k=1}^{k_L}\bigl(f(z^L_{nk})-y_{nk}\bigr)^2=\frac12\bigl(f(z^L_{n1})-y_{n1}\bigr)^2+\cdots+\frac12\bigl(f(z^L_{nk_L})-y_{nk_L}\bigr)^2.$$

**Paso 2. Derivar respecto a $z^L_{nj}$.** Cada sumando $k$ depende solo de $z^L_{nk}$. Por tanto, los sumandos con $k\neq j$ son constantes respecto a $z^L_{nj}$ y su derivada es $0$. Solo queda el sumando $k=j$.

**Paso 3. Derivar ese sumando.** Por la regla de la cadena (exterior $\frac12u^2$ con derivada $u$; interior $u=f(z^L_{nj})-y_{nj}$ con derivada $f'(z^L_{nj})$, porque $y_{nj}$ es constante):

$$\delta^L_{nj}=\frac{\partial}{\partial z^L_{nj}}\left[\frac12\bigl(f(z^L_{nj})-y_{nj}\bigr)^2\right]=\frac12\cdot2\bigl(f(z^L_{nj})-y_{nj}\bigr)\cdot f'(z^L_{nj}).$$

**Paso 4. Simplificar.** $\frac12\cdot2=1$ y $f(z^L_{nj})=\hat y_{nj}$:

$$\delta^L_{nj}=(\hat y_{nj}-y_{nj})\,f'(z^L_{nj})=e_{nj}\,f'(z^L_{nj}),\qquad j=1,\dots,k_L.$$

Esto prueba (b). Este cálculo es directo porque en la capa de salida no hay funciones anidadas entre $z^L$ y la pérdida. $\square$

## 2.7 Prueba de (c): capas ocultas, $r<L$ (ec. 2.8–2.10)

**Paso 1. Por dónde influye $z^{r-1}_{nj}$ en $J_n$.** La neurona $j$ de la capa $r-1$ produce $y^{r-1}_{nj}=f(z^{r-1}_{nj})$. Ese valor entra en el combinador lineal de **todas** las neuronas de la capa $r$:

$$z^r_{nk}=\sum_{m=0}^{k_{r-1}}\theta^r_{km}\,y^{r-1}_{nm},\qquad k=1,\dots,k_r.$$

Y $J_n$ depende de la capa $r-1$ solo a través de $z^r_{n1},\dots,z^r_{nk_r}$, porque las capas siguientes se calculan a partir de ellas. Entonces se aplica la regla de la cadena con $K=k_r$ funciones intermedias:

$$\delta^{r-1}_{nj}=\frac{\partial J_n}{\partial z^{r-1}_{nj}}=\sum_{k=1}^{k_r}\frac{\partial J_n}{\partial z^r_{nk}}\cdot\frac{\partial z^r_{nk}}{\partial z^{r-1}_{nj}}=\sum_{k=1}^{k_r}\delta^r_{nk}\,\frac{\partial z^r_{nk}}{\partial z^{r-1}_{nj}}.$$

**Paso 2. Calcular $\partial z^r_{nk}/\partial z^{r-1}_{nj}$.** Se sustituye $y^{r-1}_{nm}=f(z^{r-1}_{nm})$ para $m\geq1$ y $y^{r-1}_{n0}=1$:

$$z^r_{nk}=\theta^r_{k0}\cdot1+\sum_{m=1}^{k_{r-1}}\theta^r_{km}\,f(z^{r-1}_{nm}).$$

* El término del sesgo, $\theta^r_{k0}$, es constante: su derivada es $0$.
* Para $m\neq j$, $f(z^{r-1}_{nm})$ no depende de $z^{r-1}_{nj}$: derivada $0$.
* Para $m=j$, la derivada de $\theta^r_{kj}f(z^{r-1}_{nj})$ es $\theta^r_{kj}f'(z^{r-1}_{nj})$.

Así,

$$\frac{\partial z^r_{nk}}{\partial z^{r-1}_{nj}}=\theta^r_{kj}\,f'(z^{r-1}_{nj}).$$

**Paso 3. Sustituir y factorizar.** $f'(z^{r-1}_{nj})$ no depende del índice de suma $k$, así que sale de la suma:

$$\delta^{r-1}_{nj}=\sum_{k=1}^{k_r}\delta^r_{nk}\,\theta^r_{kj}\,f'(z^{r-1}_{nj})=\Bigl(\sum_{k=1}^{k_r}\delta^r_{nk}\,\theta^r_{kj}\Bigr)f'(z^{r-1}_{nj}).$$

**Paso 4. Error retropropagado.** Se define $e^{r-1}_{nj}:=\sum_{k=1}^{k_r}\delta^r_{nk}\theta^r_{kj}$. Entonces

$$\delta^{r-1}_{nj}=e^{r-1}_{nj}\,f'(z^{r-1}_{nj}).\tag{2.10}$$

Es la misma forma que en (b), con el error de salida $e_{nj}$ reemplazado por el error que llega desde la capa siguiente.

**Paso 5. Inducción descendente.** Se quiere ver que con (b) y (c) se pueden calcular todos los $\delta^r_{nj}$, $r=1,\dots,L$.

* *Base* ($r=L$): (b) da todos los $\delta^L_{nj}$ directamente.
* *Paso inductivo*: si ya se conocen todos los $\delta^r_{nk}$, $k=1,\dots,k_r$, la fórmula (c) da cada $\delta^{r-1}_{nj}$, porque $\theta^r_{kj}$ es conocido y $z^{r-1}_{nj}$ se guardó en el paso hacia adelante.

Aplicando el paso inductivo con $r=L,L-1,\dots,2$ se obtienen todas las capas. Esto prueba (c), y con (a) y (d), todos los gradientes. $\square$

**Forma matricial.** Sea $\Theta^r$ la matriz $k_r\times k_{r-1}$ de entradas $\theta^r_{kj}$, con $k,j\geq1$ (sin los sesgos). Entonces (c) dice

$$\boldsymbol\delta^{r-1}_n=\bigl({\Theta^r}^T\boldsymbol\delta^r_n\bigr)\odot f'(\mathbf z^{r-1}_n),$$

porque la componente $j$ de ${\Theta^r}^T\boldsymbol\delta^r_n$ es $\sum_k\theta^r_{kj}\delta^r_{nk}$. El error viaja hacia atrás multiplicado por la *transpuesta* de los pesos del paso hacia adelante, y por eso el método se llama retropropagación.

## 2.8 Prueba de (e): derivada de la sigmoide con pendiente $a$

Sea $f(z)=(1+e^{-az})^{-1}$.

**Paso 1.** Regla de la cadena con exterior $u^{-1}$ (derivada $-u^{-2}$) e interior $u=1+e^{-az}$, cuya derivada es $e^{-az}\cdot(-a)=-a\,e^{-az}$:

$$f'(z)=-(1+e^{-az})^{-2}\cdot(-a\,e^{-az})=\frac{a\,e^{-az}}{(1+e^{-az})^2}.$$

**Paso 2.** Se separa en factores:

$$f'(z)=a\cdot\frac{1}{1+e^{-az}}\cdot\frac{e^{-az}}{1+e^{-az}}.$$

**Paso 3.** El segundo factor es $f(z)$. Para el tercero, se suma y se resta 1:

$$\frac{e^{-az}}{1+e^{-az}}=\frac{(1+e^{-az})-1}{1+e^{-az}}=1-\frac{1}{1+e^{-az}}=1-f(z).$$

**Paso 4.** Por tanto $f'(z)=a\,f(z)\bigl(1-f(z)\bigr)$. $\square$

**Consecuencia.** Con la sigmoide, $\delta^L_{nj}=a\,e_{nj}\,\hat y_{nj}(1-\hat y_{nj})$ y $\delta^{r-1}_{nj}=a\,e^{r-1}_{nj}\,y^{r-1}_{nj}(1-y^{r-1}_{nj})$. Solo se usan salidas ya calculadas; no hay que evaluar ninguna exponencial adicional.

## 2.9 Algoritmo resultante (Algoritmo 2.2 de la nota)

1. Inicializar los pesos al azar con valores pequeños y elegir $\mu$.
2. Repetir (cada repetición es una época):
   (i) para cada $n$, hacer el paso hacia adelante: calcular $z^r_{nj}$ con (2.5) e $y^r_{nj}=f(z^r_{nj})$, para $r=1,\dots,L$;
   (ii) paso hacia atrás: calcular $\delta^L_{nj}$ con (b) y luego $\delta^{r-1}_{nj}$ con (c), para $r=L,\dots,2$;
   (iii) para cada $r$ y $j$, calcular $\Delta\boldsymbol\theta^r_j$ con (d) y hacer $\boldsymbol\theta^r_j\leftarrow\boldsymbol\theta^r_j+\Delta\boldsymbol\theta^r_j$;
3. hasta que se cumpla un criterio de parada.

## 2.10 Comprobación con la red de la Demostración 1

En la red de la Demostración 1 hay $L=2$ capas, la salida es lineal ($f(z)=z$, $f'=1$) y la pérdida es $(y-\hat y)^2$ (sin el $\frac12$, lo que solo multiplica todo por 2). Entonces:

* $\delta^2=\dfrac{\partial L}{\partial\hat y}=-2(y-\hat y)$.
* Por (c), para la neurona $g_1$: $\delta^1_1=\delta^2\,\omega_5\,\sigma'(p_5)$.
* Por (a), $\dfrac{\partial L}{\partial\omega_1}=\delta^1_1\,x_1=-2(y-\hat y)\,\omega_5\,\sigma'(p_5)\,x_1$.

Es exactamente la fórmula del apartado 1.4. $\blacksquare$


