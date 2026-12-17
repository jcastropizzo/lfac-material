# Final de LFAC · 2025-02-24 · desarrollo de estudio

[Enunciado reformulado](final-2025-02-24.enunciado.md) · [Foto original](https://www.cubawiki.com.ar/images/2/21/Final_del_24-02-25_%28LFAC%29.jpeg)

Resoluciones de estudio, no oficiales.

## 1. Palíndromos en un regular

Sea M=(Q,Σ,δ,q₀,F) un AFD. Hacer una búsqueda en el grafo de pares, partiendo de (q₀,f) para cada f∈F. De (p,q) se puede pasar a (δ(p,a),r) por cada a y r tales que δ(r,a)=q. Esto consume la misma letra desde los dos extremos de un futuro camino. Si se alcanza (p,p), hay un palíndromo par (puede ser λ); si se alcanza (p,q) con δ(p,a)=q para algún a, hay uno impar. En efecto, si los pasos consumieron u a la izquierda, el camino completo lee u·v·uᴿ, con centro v=λ o v=a. Recíprocamente, recorrer ambos extremos de un camino aceptante rotulado por un palíndromo produce una búsqueda que alcanza uno de esos centros. Como hay |Q|² pares, el algoritmo termina. La cola de búsqueda puede guardar los predecesores para recuperar un testigo.

## 2. Tres ejemplos

- HALT={(e,x): el programa e termina en x}. Se semidecide simulando e(x) hasta que termine. Un decisor permitiría escribir un programa que se cuelga en x si predice que x(x) termina y termina si predice lo contrario; correrlo sobre su propio código contradice la predicción.
- K={e: e(e) termina}. Es c.e. por simulación. HALT se reduce a K: a partir de (e,x) producir el código d de un programa que ignora su entrada y simula e(x). Entonces d(d) termina si y solo si e(x) termina.
- H₀={e: e termina sin entrada}. Es c.e. por simulación. HALT se reduce a H₀ generando un programa sin entrada que simula la ejecución e(x). Un decisor para H₀ decidiría HALT. Usar una codificación computable para las parejas y, si se quieren tres subconjuntos distintos de ℕ con soportes disjuntos, etiquetar las tres codificaciones por su resto módulo 3; cada reducción sigue funcionando.
