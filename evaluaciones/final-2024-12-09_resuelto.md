# Final de LFAC · 2024-12-09 · desarrollo de estudio

[Enunciado reformulado](final-2024-12-09.enunciado.md) · [Foto original](https://www.cubawiki.com.ar/images/1/12/Final_del_09-12-24_%28LFAC%29.jpeg)

Resoluciones de estudio, no oficiales.

## 1. Reversión y cantidad de iniciales

Con un conjunto de estados iniciales, invertir las aristas de M e intercambiar iniciales con finales; así se reconoce L(M)^R, porque cada camino aceptante se puede leer al revés. Determinizar por subconjuntos: obtenemos un AFD D para L(M)^R. Volver a invertir D. El único final del nuevo AF es el inicial de D y no hay dos aristas con el mismo destino y etiqueta, pues en D habría dos aristas salientes con la misma etiqueta desde ese estado. Los iniciales del nuevo AF son los finales de D. Por doble reversión reconoce L(M).

Si N debe tener exactamente un inicial y ninguna transición λ (como en la definición literal), la afirmación general es falsa. Tomá L={a,ba}, que tiene un AFD de único final: desde el inicial, a llega al final y b lleva a un estado que con a llega al final; lo demás va al pozo. Si existiera N con un solo inicial para L, su reverso sería un AFD parcial de único final para {a,ab}. Ese AFD tendría que llegar al mismo estado final leyendo a y ab desde el inicial; luego ese estado tendría un lazo con b y aceptaría abb, absurdo. Completar el AFD parcial con un pozo no cambia el argumento. En la definición se entiende que los dos posibles orígenes son distintos.

## 2. Récords de la enumeración

Con dominio finito T es finito y, por lo tanto, computable (esto no construye uniformemente su lista desde un programa arbitrario para g). Con dominio infinito y una enumeración total secuencial, si el rango es finito T también es finito. Si el rango es infinito, los récords crecen sin cota. Dado n, evaluar g(0),g(1),… y mantener el máximo previo. En el primer récord r≥n aceptar si r=n y rechazar si r>n. Termina por la falta de cota y es correcto porque los récords siguientes son mayores. Si g se entiende como una función parcial con huecos arbitrarios, no se puede computar directamente esa sucesión de índices: la prueba usa una enumeración secuencial (total en el caso infinito), como la notación del enunciado.
