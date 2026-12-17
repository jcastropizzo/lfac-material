# Final de LFAC · 2024-12-16 · desarrollo de estudio

[Enunciado reformulado](final-2024-12-16.enunciado.md) · [Foto original](https://www.cubawiki.com.ar/images/a/a5/Final_del_16-12-24_%28LFAC%29.jpeg)

Resoluciones de estudio, no oficiales.

## 1. Complementar finales antes de determinizar

Falso. Sean Q={s,t}, Σ={a}, inicial s, F={t}, δ(s,a)={s,t} y δ(t,a)={t}. Las transiciones están completas y, tras leer a, el conjunto alcanzable es {s,t}. Por eso a es aceptada por M y N: en cada uno hay algún estado final alcanzable. Determinizar conserva el lenguaje, así que a pertenece a L(Mᵈᵉᵗ) y no al complemento de L(Nᵈᵉᵗ). La negación correcta de «algún camino acaba en F» es «ningún camino acaba en F», no «algún camino acaba fuera de F». Se complementa el AFD completo después de determinizar.

## 2. Grafo de la función de código mínimo

Falso. f es total porque hay un programa constante para todo n. Si su grafo fuera c.e., al buscar la primera pareja con primera componente n en una enumeración acabaríamos computando f(n). Para cada k existe algún n con f(n)>k: los códigos 0,…,k pueden devolver a lo sumo k+1 resultados distintos sin entrada. Por hipótesis sería computable la función h(k)=min{n:f(n)>k}. El teorema de recursión (aplicado a la transformación efectiva k↦código de un programa constante que imprime h(k)) da un código e cuyo programa sin entrada devuelve h(e). Por la definición de f resulta f(h(e))≤e, contra f(h(e))>e. Luego f no es computable y el grafo no es c.e.
