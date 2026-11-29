# Demostración 6. Lema 3.1 (Campo receptivo)

## 6.1 Enunciado

$L$ capas convolucionales sucesivas con filtros de lado $m_1,\dots,m_L$ y *strides* $s_1,\dots,s_L$. El lado del campo receptivo, en la entrada, de una unidad de la capa $L$ es

$$\boxed{\ r_L=1+\sum_{k=1}^L(m_k-1)\prod_{j=1}^{k-1}s_j\ }$$

(con producto vacío igual a 1). Basta hacerlo en una dimensión, porque en 2D cada eje se trata igual.

## 6.2 Definiciones

* Capa 0 = entrada. Las unidades de cada capa se numeran $p=1,2,\dots$
* La unidad $p$ de la capa $k$ lee las $m_k$ unidades consecutivas de la capa $k-1$ con índices
$$s_k(p-1)+1,\ \dots,\ s_k(p-1)+m_k.$$
* $[\,a_k(p),\ b_k(p)\,]$ es el intervalo de píxeles de entrada del que depende la unidad $p$ de la capa $k$, y $r_k=b_k(p)-a_k(p)+1$ es su lado.
* $S_k=\prod_{j=1}^ks_j$ es el salto acumulado, con $S_0=1$.

## 6.3 Afirmación (por inducción en $k$)

$$a_k(p)=S_k\,(p-1)+1,\qquad r_k=r_{k-1}+(m_k-1)\,S_{k-1},\qquad r_0=1.$$

**Base, $k=0$.** La unidad $p$ de la entrada es el píxel $p$: $a_0(p)=b_0(p)=p$. Entonces $a_0(p)=1\cdot(p-1)+1$ y $r_0=1$.

**Paso inductivo.** Se supone cierto para $k-1$. La unidad $p$ de la capa $k$ depende de las unidades $q$ de la capa $k-1$ con $q$ desde $q_{\min}=s_k(p-1)+1$ hasta $q_{\max}=s_k(p-1)+m_k$. Su intervalo va del extremo izquierdo de $q_{\min}$ al extremo derecho de $q_{\max}$.

*Extremo izquierdo:*

$$a_k(p)=a_{k-1}(q_{\min})=S_{k-1}\bigl(s_k(p-1)+1-1\bigr)+1=S_{k-1}s_k(p-1)+1=S_k(p-1)+1.$$

*Extremo derecho:*

$$b_k(p)=b_{k-1}(q_{\max})=a_{k-1}(q_{\max})+r_{k-1}-1=S_{k-1}\bigl(s_k(p-1)+m_k-1\bigr)+1+r_{k-1}-1.$$

*Lado:*

$$r_k=b_k(p)-a_k(p)+1=\Bigl[S_{k-1}s_k(p-1)+S_{k-1}(m_k-1)+r_{k-1}\Bigr]-\Bigl[S_{k-1}s_k(p-1)+1\Bigr]+1=r_{k-1}+(m_k-1)S_{k-1}.$$

Las demás unidades de $q_{\min}$ a $q_{\max}$ caen entre esos dos extremos, porque los $a_{k-1}(q)$ crecen con $q$. $\square$

## 6.4 Sumar la recurrencia (suma telescópica)

$$r_L-r_0=\sum_{k=1}^L(r_k-r_{k-1})=\sum_{k=1}^L(m_k-1)\,S_{k-1}.$$

Con $r_0=1$ y $S_{k-1}=\prod_{j=1}^{k-1}s_j$:

$$r_L=1+\sum_{k=1}^L(m_k-1)\prod_{j=1}^{k-1}s_j.\qquad\blacksquare$$

## 6.5 Ejemplos

* Tres capas $3\times3$ con stride 1: $r_3=1+2+2+2=7$. Tres filtros de $3\times3$ ven lo mismo que uno de $7\times7$, con menos parámetros ($3\cdot9=27$ frente a $49$).
* Tres capas $3\times3$ con stride 2: $r_3=1+2\cdot1+2\cdot2+2\cdot4=15$. El stride hace crecer el campo receptivo geométricamente.

