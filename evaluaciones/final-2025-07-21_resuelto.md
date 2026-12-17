# Final de LFAC · 2025-07-21 · desarrollo de estudio

[Enunciado reformulado](final-2025-07-21.enunciado.md) · [Foto original](https://www.cubawiki.com.ar/images/c/cc/Final_del_21-07-25_%28LFAC%29.jpeg)

Resoluciones de estudio, no oficiales.

## 1. Rotación a izquierda

Ambos incisos son verdaderos para palabras no vacías. En ambos modelos se usa la unión sobre a∈Σ de los lenguajes {u : au∈L}·{a}. Si se define shift(λ)=λ, agregar λ si y solo si λ∈L.

- **AF:** para cada a se hace desde un inicial común una elección λ a la copia del AFD que procesará u, arrancando en δ(q₀,a). Desde cualquier final de esa copia se permite consumir un a hacia un estado terminal nuevo, sin salidas y único final. Acepta exactamente ua con au∈L. Ejemplo: si L=ab*, la rotación es b*a (u=bᵏ).
- **AP no determinístico:** convertir primero a aceptación final con marca de fondo. Elegir a finitamente y simular el AP original con entrada virtual au: habilitar sus movimientos λ y usar un control que fuerce el consumo simulado de a antes de leer u. Al estar en un estado final de la simulación y una vez consumido el a virtual, elegir terminar la simulación consumiendo un a real hacia un estado final nuevo sin salidas, conservando el tope. El fin efectivo de la entrada obliga a que ese a sea el último. Cada ejecución aceptante se corresponde con una ejecución de la máquina original sobre au, y viceversa. Ejemplo: L={aⁿbⁿ:n≥1} produce {aⁿ⁻¹bⁿa:n≥1}: apilar por cada a inicial, desapilar por los primeros b, exigir exactamente un b extra y leer un a final.

## 2. Partir una subsucesión creciente

A partir de una enumeración efectiva de A, tomar el primer elemento visto x₀ y seguir hasta encontrar x₁>x₀; repetir para obtener xᵢ₊₁>xᵢ. No hace falta que la enumeración inicial esté ordenada. Cada búsqueda termina porque A es infinito y hay solo finitos enteros menores o iguales al umbral. Los elementos de índice par e impar forman dos subconjuntos disjuntos e infinitos de A. Para decidir pertenencia a cualquiera, generar xᵢ hasta hallar xᵢ≥n; aceptar si hay igualdad y la paridad coincide. Ejemplo: si la enumeración de A={3k:k≥0} entrega 0,3,6,…, se obtienen {6k:k≥0} y {6k+3:k≥0}.
