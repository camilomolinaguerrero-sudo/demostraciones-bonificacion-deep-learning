# Demostraciones — Bonificación

Este libro reúne, resueltas paso a paso, las demostraciones de bonificación del curso de Deep Learning. Cada capítulo empieza con el enunciado y luego desarrolla la prueba en pasos numerados. Cada paso dice qué definición o regla usa.

| Capítulo | Resultado | Tema |
|:-:|:--|:--|
| 1 | [Cinco iteraciones de gradiente descendente](01-gradiente-descendente.ipynb) | Ejercicio §2.7, con verificación en Python |
| 2 | [Cálculo de $\delta^r_{nj}$ y derivada de la sigmoide](02-calculo-delta.md) | §2.8–2.9, backpropagation |
| 3 | [Longitud de paso $0<\mu<2/\lambda_{\max}$](03-paso-ecm.md) | Error cuadrático medio |
| 4 | [Proposición 3.1](04-gradientes-convolucion.md) | Gradientes de una capa convolucional |
| 5 | [Teorema 3.3](05-retropropagacion.md) | Retropropagación en modo inverso |
| 6 | [Lema 3.1](06-campo-receptivo.md) | Campo receptivo |
| 7 | [Teorema 3.4](07-profundidad.md) | Beneficio de la profundidad |

**Fuentes.** Notas del curso: *Teoría de redes neuronales artificiales* y *Redes convolucionales* (lihkir.github.io/DeepLearning).

## Cómo compilar este libro

```bash
jupyter-book start          # vista previa local
jupyter-book build --html   # sitio estático en _build/html
```
