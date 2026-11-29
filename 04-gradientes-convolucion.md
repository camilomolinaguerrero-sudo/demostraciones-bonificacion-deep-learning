# Demostración 4. Proposición 3.1 (Gradientes de una capa convolucional)

## 4.1 Enunciado

$$O(i,j)=\sum_{t=1}^m\sum_{r=1}^mh(t,r)\,I(i+t-1,\ j+r-1)+b,\qquad I\in\mathbb R^{l\times l},\quad O\in\mathbb R^{k\times k},\quad k=l-m+1,$$

con *stride* 1 y sin *padding*. Sea $\delta(i,j)=\partial\mathcal L/\partial O(i,j)$, extendida con ceros fuera de $\{1,\dots,k\}^2$. Entonces:

$$\text{(a)}\ \ \frac{\partial\mathcal L}{\partial h(t,r)}=\sum_{i,j=1}^k\delta(i,j)\,I(i+t-1,\ j+r-1)$$

$$\text{(b)}\ \ \frac{\partial\mathcal L}{\partial I(u,v)}=\sum_{t,r=1}^mh(t,r)\,\delta(u-t+1,\ v-r+1)$$

$$\text{(c)}\ \ \frac{\partial\mathcal L}{\partial b}=\sum_{i,j}\delta(i,j)$$

## 4.2 Paso 0: herramienta

$\mathcal L$ depende de $h$, $I$ y $b$ solo a través de las $k^2$ salidas $O(i,j)$. Por la regla de la cadena, para cualquier variable $\xi$ (un peso del filtro, un píxel o el sesgo):

$$\frac{\partial\mathcal L}{\partial\xi}=\sum_{i=1}^k\sum_{j=1}^k\frac{\partial\mathcal L}{\partial O(i,j)}\,\frac{\partial O(i,j)}{\partial\xi}=\sum_{i,j=1}^k\delta(i,j)\,\frac{\partial O(i,j)}{\partial\xi}.\tag{$*$}$$

Se usa el indicador $[P]=1$ si $P$ es cierto y $0$ si no.

## 4.3 Prueba de (c): el sesgo

$b$ aparece sumado en cada salida, así que $\dfrac{\partial O(i,j)}{\partial b}=1$. Por ($*$):

$$\frac{\partial\mathcal L}{\partial b}=\sum_{i,j}\delta(i,j)\cdot1=\sum_{i,j}\delta(i,j).\qquad\square$$

## 4.4 Prueba de (a): los pesos del filtro

Se deriva $O(i,j)$ respecto a un peso fijo $h(t,r)$. Para no confundir índices, la suma se escribe con $(t',r')$:

$$O(i,j)=\sum_{t'=1}^m\sum_{r'=1}^mh(t',r')\,I(i+t'-1,j+r'-1)+b.$$

Solo el término con $(t',r')=(t,r)$ contiene a $h(t,r)$, y en él $h(t,r)$ multiplica a $I(i+t-1,j+r-1)$. Los demás términos y $b$ son constantes. Luego

$$\frac{\partial O(i,j)}{\partial h(t,r)}=I(i+t-1,\ j+r-1).$$

Por ($*$):

$$\frac{\partial\mathcal L}{\partial h(t,r)}=\sum_{i,j=1}^k\delta(i,j)\,I(i+t-1,\ j+r-1).\qquad\square$$

Es la correlación de la entrada $I$ con el mapa de errores $\delta$.

## 4.5 Prueba de (b): la entrada

**Paso 1. Derivada de una salida respecto a un píxel.** El píxel $I(u,v)$ aparece en $O(i,j)$ solo en los términos con $i+t'-1=u$ y $j+r'-1=v$:

$$\frac{\partial O(i,j)}{\partial I(u,v)}=\sum_{t'=1}^m\sum_{r'=1}^mh(t',r')\,[\,i+t'-1=u\,]\,[\,j+r'-1=v\,].$$

**Paso 2. Sustituir en ($*$) e intercambiar las sumas finitas.**

$$\frac{\partial\mathcal L}{\partial I(u,v)}=\sum_{t',r'=1}^mh(t',r')\sum_{i,j=1}^k\delta(i,j)\,[\,i=u-t'+1\,]\,[\,j=v-r'+1\,].$$

**Paso 3. Evaluar la suma interna.** Para $(t',r')$ fijos, los indicadores dejan un solo término posible, $i=u-t'+1$ y $j=v-r'+1$:

* si ese $(i,j)$ está en $\{1,\dots,k\}^2$, la suma vale $\delta(u-t'+1,\ v-r'+1)$;
* si no está, ningún término sobrevive y la suma vale $0$, que coincide con $\delta(u-t'+1,v-r'+1)$ gracias a la extensión por ceros.

En ambos casos:

$$\sum_{i,j=1}^k\delta(i,j)\,[\,i=u-t'+1\,]\,[\,j=v-r'+1\,]=\delta(u-t'+1,\ v-r'+1).$$

**Paso 4.** Renombrando $(t',r')\to(t,r)$:

$$\frac{\partial\mathcal L}{\partial I(u,v)}=\sum_{t,r=1}^mh(t,r)\,\delta(u-t+1,\ v-r+1).\qquad\square$$

Es una convolución "completa" de $\delta$ (rellenada con ceros) con el filtro $h$. Equivale a correlacionar con el filtro rotado $180^\circ$. Para eso sirve la extensión por ceros: los píxeles del borde participan en menos salidas.

## 4.6 Comprobación numérica pequeña

$l=3$, $m=2$, $k=2$, filtro $h=\begin{bmatrix}1&2\\3&4\end{bmatrix}$ y supuesto $\delta=\begin{bmatrix}1&0\\0&0\end{bmatrix}$ (solo $O(1,1)$ afecta a la pérdida).

* $O(1,1)=h(1,1)I(1,1)+h(1,2)I(1,2)+h(2,1)I(2,1)+h(2,2)I(2,2)+b$, así que directamente $\partial\mathcal L/\partial I(2,2)=h(2,2)=4$.
* Con la fórmula (b), $u=v=2$: $\sum_{t,r}h(t,r)\delta(3-t,3-r)$. El único término no nulo es $t=r=2$, que da $\delta(1,1)=1$. Luego el resultado es $h(2,2)\cdot1=4$. Coincide.

