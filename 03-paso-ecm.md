# Demostración 3. Longitud de paso para el error cuadrático medio: $0<\mu<2/\lambda_{\max}$

## 3.1 Enunciado

$$J(\boldsymbol\theta)=\mathbb E\bigl[(y-\boldsymbol\theta^T\mathbf x)^2\bigr],\qquad\Sigma_x=\mathbb E[\mathbf x\mathbf x^T],\qquad\mathbf p=\mathbb E[\mathbf x\,y].$$

Se supone $\Sigma_x$ definida positiva, con valores propios $0<\lambda_1\le\dots\le\lambda_l=\lambda_{\max}$.

**Afirmación.** El gradiente descendente

$$\boldsymbol\theta^{(i)}=\boldsymbol\theta^{(i-1)}+\mu\bigl(\mathbf p-\Sigma_x\boldsymbol\theta^{(i-1)}\bigr)$$

converge al óptimo $\boldsymbol\theta_\star$, para cualquier punto inicial, **si y solo si** $0<\mu<2/\lambda_{\max}$.

## 3.2 Paso 1: desarrollar $J$ y su gradiente

Se expande el cuadrado y se usa la linealidad de la esperanza ($\boldsymbol\theta$ es constante):

$$J(\boldsymbol\theta)=\mathbb E[y^2]-2\,\boldsymbol\theta^T\mathbb E[\mathbf xy]+\boldsymbol\theta^T\mathbb E[\mathbf x\mathbf x^T]\boldsymbol\theta=\mathbb E[y^2]-2\boldsymbol\theta^T\mathbf p+\boldsymbol\theta^T\Sigma_x\boldsymbol\theta.$$

Con las reglas $\nabla_{\boldsymbol\theta}(\boldsymbol\theta^T\mathbf p)=\mathbf p$ y $\nabla_{\boldsymbol\theta}(\boldsymbol\theta^T\Sigma\boldsymbol\theta)=2\Sigma\boldsymbol\theta$ (porque $\Sigma$ es simétrica):

$$\nabla J(\boldsymbol\theta)=-2\mathbf p+2\Sigma_x\boldsymbol\theta=-2\bigl(\mathbf p-\Sigma_x\boldsymbol\theta\bigr).$$

El paso $\boldsymbol\theta^{(i)}=\boldsymbol\theta^{(i-1)}-\frac{\mu}{2}\nabla J$ es la regla del enunciado. Es la convención de Theodoridis: el factor 2 se absorbe en $\mu$.

## 3.3 Paso 2: el óptimo

$$\nabla J(\boldsymbol\theta_\star)=\mathbf 0\iff\Sigma_x\boldsymbol\theta_\star=\mathbf p\iff\boldsymbol\theta_\star=\Sigma_x^{-1}\mathbf p.$$

La inversa existe porque $\Sigma_x$ es definida positiva. Además $\nabla^2J=2\Sigma_x\succ0$, así que $J$ es estrictamente convexa y $\boldsymbol\theta_\star$ es su único mínimo.

## 3.4 Paso 3: ecuación del error

Sea $\mathbf c^{(i)}=\boldsymbol\theta^{(i)}-\boldsymbol\theta_\star$. Se resta $\boldsymbol\theta_\star$ a ambos lados de la regla y se sustituye $\mathbf p=\Sigma_x\boldsymbol\theta_\star$:

$$\mathbf c^{(i)}=\mathbf c^{(i-1)}+\mu\bigl(\Sigma_x\boldsymbol\theta_\star-\Sigma_x\boldsymbol\theta^{(i-1)}\bigr)=\mathbf c^{(i-1)}-\mu\Sigma_x\mathbf c^{(i-1)}=(I-\mu\Sigma_x)\,\mathbf c^{(i-1)}.$$

Aplicándolo $i$ veces:

$$\mathbf c^{(i)}=(I-\mu\Sigma_x)^i\,\mathbf c^{(0)}.$$

## 3.5 Paso 4: diagonalizar

$\Sigma_x$ es simétrica, así que (teorema espectral) $\Sigma_x=Q\Lambda Q^T$, con $Q$ ortogonal ($Q^TQ=I$) y $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_l)$. Entonces

$$I-\mu\Sigma_x=QQ^T-\mu Q\Lambda Q^T=Q(I-\mu\Lambda)Q^T.$$

Se cambia de coordenadas, $\mathbf v^{(i)}=Q^T\mathbf c^{(i)}$:

$$\mathbf v^{(i)}=Q^T Q(I-\mu\Lambda)Q^T\mathbf c^{(i-1)}=(I-\mu\Lambda)\,\mathbf v^{(i-1)}.$$

La matriz es diagonal, así que cada coordenada evoluciona sola:

$$v_k^{(i)}=(1-\mu\lambda_k)\,v_k^{(i-1)}=(1-\mu\lambda_k)^i\,v_k^{(0)},\qquad k=1,\dots,l.$$

## 3.6 Paso 5: condición de convergencia

Como $Q$ es ortogonal, $\|\mathbf c^{(i)}\|=\|\mathbf v^{(i)}\|$. Por tanto

$$\boldsymbol\theta^{(i)}\to\boldsymbol\theta_\star\ \ \forall\,\boldsymbol\theta^{(0)}\iff v_k^{(i)}\to0\ \ \forall k,\ \forall v_k^{(0)}\iff|1-\mu\lambda_k|<1\ \ \forall k.$$

(La sucesión geométrica $q^i$ tiende a 0 si y solo si $|q|<1$.) Se resuelve la desigualdad:

$$|1-\mu\lambda_k|<1\iff-1<1-\mu\lambda_k<1\iff0<\mu\lambda_k<2\iff0<\mu<\frac{2}{\lambda_k}.$$

En el último paso se dividió entre $\lambda_k>0$. Para que se cumpla en todas las coordenadas se necesita $\mu<2/\lambda_k$ para todo $k$, y la condición más exigente es la del $\lambda_k$ más grande:

$$\boxed{\ 0<\mu<\frac{2}{\lambda_{\max}}\ }\qquad\blacksquare$$

## 3.7 Observaciones y ejemplo

* La velocidad la fija el factor más lento, $\max_k|1-\mu\lambda_k|$. Si $\lambda_{\max}/\lambda_{\min}$ es grande (mal condicionamiento), alguna coordenada converge muy despacio.
* Si se usa el gradiente completo, $\boldsymbol\theta^{(i)}=\boldsymbol\theta^{(i-1)}-\mu\nabla J$, el factor es $1-2\mu\lambda_k$ y la condición queda $0<\mu<1/\lambda_{\max}$.

**Ejemplo.** $\Sigma_x=\operatorname{diag}(1,4)$, así que $\lambda_{\max}=4$ y el límite es $\mu<0.5$.

| $\mu$ | $1-\mu\cdot1$ | $1-\mu\cdot4$ | ¿Converge? |
|:-:|:-:|:-:|:-:|
| 0.1 | 0.9 | 0.6 | sí |
| 0.4 | 0.6 | −0.6 | sí (oscilando en la 2.ª coordenada) |
| 0.5 | 0.5 | −1 | no (oscila sin decaer) |
| 0.6 | 0.4 | −1.4 | no (diverge) |

