# Demostración 5. Teorema 3.3 (Retropropagación, regla de la cadena en modo inverso)

## 5.1 Enunciado

$$\mathcal L(\theta)=\ell(a_L),\qquad a_0=x,\qquad a_k=f_k(a_{k-1};\theta_k)\in\mathbb R^{n_k},$$

con $f_k$ y $\ell:\mathbb R^{n_L}\to\mathbb R$ de clase $C^1$. Se define hacia atrás:

$$\delta_L=\nabla\ell(a_L),\qquad\delta_{k-1}=J_k^\top\delta_k,\qquad J_k=\frac{\partial f_k}{\partial a_{k-1}}(a_{k-1};\theta_k)\in\mathbb R^{n_k\times n_{k-1}}.$$

**Tesis.** Para todo $k$:

$$\text{(i)}\ \ \nabla_{a_k}\mathcal L=\delta_k,\qquad\text{(ii)}\ \ \nabla_{\theta_k}\mathcal L=\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k,$$

$$\text{(iii)}\ \ \text{costo del pase hacia atrás}\ \le\ c\cdot\text{costo del pase hacia adelante.}$$

## 5.2 Lema: regla de la cadena para gradientes

Si $g(u)=h(F(u))$, con $F:\mathbb R^p\to\mathbb R^q$ y $h:\mathbb R^q\to\mathbb R$ de clase $C^1$, entonces

$$\nabla g(u)=DF(u)^\top\,\nabla h\bigl(F(u)\bigr).$$

*Prueba.* La regla de la cadena para jacobianos da $Dg(u)=Dh(F(u))\,DF(u)$, de tamaño $1\times q$ por $q\times p$, o sea $1\times p$. El gradiente es la transpuesta del jacobiano (fila) de una función escalar: $\nabla g=(Dg)^\top=DF^\top(Dh)^\top=DF^\top\nabla h$. $\square$

## 5.3 Prueba de (i): inducción hacia atrás

Sea $\mathcal L_k(a_k)$ la pérdida vista como función de $a_k$, con todos los parámetros fijos:

$$\mathcal L_k(a_k)=\ell\Bigl(f_L\bigl(\cdots f_{k+1}(a_k;\theta_{k+1})\cdots;\theta_L\bigr)\Bigr).$$

Así, $\nabla_{a_k}\mathcal L$ significa $\nabla\mathcal L_k(a_k)$.

**Base, $k=L$.** $\mathcal L_L=\ell$, así que $\nabla_{a_L}\mathcal L=\nabla\ell(a_L)=\delta_L$.

**Paso inductivo.** Se supone $\nabla\mathcal L_k(a_k)=\delta_k$. Por definición,

$$\mathcal L_{k-1}(a_{k-1})=\mathcal L_k\bigl(f_k(a_{k-1};\theta_k)\bigr).$$

Se aplica el lema con $F=f_k(\cdot;\theta_k)$, cuyo jacobiano es $J_k$, y $h=\mathcal L_k$:

$$\nabla_{a_{k-1}}\mathcal L=J_k^\top\,\nabla\mathcal L_k(a_k)\overset{\text{H.I.}}{=}J_k^\top\delta_k=\delta_{k-1}.$$

Por inducción, (i) vale para $k=L,L-1,\dots,0$. $\square$

## 5.4 Prueba de (ii): gradiente respecto a los parámetros

$\theta_k$ aparece solo en la capa $k$. Con las demás variables fijas, $\mathcal L$ como función de $\theta_k$ es

$$\theta_k\ \longmapsto\ \mathcal L_k\bigl(f_k(a_{k-1};\theta_k)\bigr).$$

$a_{k-1}$ no depende de $\theta_k$, porque se calcula antes. Por el lema, con $F=f_k(a_{k-1};\cdot)$ y $h=\mathcal L_k$:

$$\nabla_{\theta_k}\mathcal L=\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\nabla\mathcal L_k(a_k)\overset{\text{(i)}}{=}\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k.\qquad\square$$

## 5.5 Prueba de (iii): costo

Sea $C_k$ el costo de evaluar $f_k$ y $C_{\mathrm{fwd}}=\sum_kC_k$. La hipótesis es que cada producto $J_k^\top\delta_k$ y $(\partial f_k/\partial\theta_k)^\top\delta_k$ cuesta a lo sumo $c'\,C_k$.

* El pase hacia atrás hace, por cada capa, esos dos productos. Su costo es $\le2c'C_k$.
* Sumando sobre las capas: $C_{\mathrm{back}}\le\sum_k2c'C_k=2c'\,C_{\mathrm{fwd}}$.

Luego $C_{\mathrm{back}}\le c\,C_{\mathrm{fwd}}$ con $c=2c'$, un único pase, independiente del número de parámetros. $\square$

**Por qué no hace falta formar los jacobianos.** Ejemplo: en una capa densa $f_k(a)=\varphi(Wa+b)$, con $z=Wa+b$, se tiene $J_k=\operatorname{diag}(\varphi'(z))\,W$. Entonces

$$J_k^\top\delta_k=W^\top\bigl(\varphi'(z)\odot\delta_k\bigr).$$

Esto cuesta lo mismo que el pase hacia adelante, $O(n_kn_{k-1})$, y nunca se construye $J_k$ como matriz. En modo directo, en cambio, habría que propagar matrices $\partial a_k/\partial\theta$ con una columna por parámetro, y el costo crecería con el número de parámetros.

**Observación (forma de producto).** Por (i), $\delta_k=J_{k+1}^\top J_{k+2}^\top\cdots J_L^\top\,\nabla\ell(a_L)$. Al multiplicar de derecha a izquierda, cada paso es matriz por **vector**; nunca matriz por matriz. Esa es la ventaja del modo inverso cuando la salida $\ell$ es escalar. $\blacksquare$

