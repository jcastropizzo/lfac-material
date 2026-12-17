# Final de LFAC · 2025-12-12 · desarrollo de estudio

[Enunciado reformulado](final-2025-12-12.enunciado.md) · [Foto original](https://www.cubawiki.com.ar/images/5/5e/Final_del_12-12-25_%28LFAC%29.jpeg)

Resoluciones de estudio, no oficiales.

## 1. Rotar preserva regularidad

Sea D un AFD completo para L. Para cada a∈Σ, usar una copia de D con inicial δ(q₀,a); su lenguaje intermedio es {u : au∈L}, ya que arrancar ahí equivale a haber leído a. Desde cada final de esa copia agregar una arista con a a un nuevo estado final sin salidas. Hacer una unión no determinística de esas ramas desde un inicial común, y dejar de considerar finales a los estados originales de las copias. Las palabras aceptadas son exactamente las de la forma ua con au∈L, como se ve asignando a la última letra la rama correspondiente. Si el ejercicio extiende la operación a la palabra vacía, agregar λ cuando λ∈L.

## 2. A* ∩ B* es computablemente enumerable

Para w≠λ de largo n, sus factorizaciones en bloques no vacíos se obtienen eligiendo cortes entre letras: hay 2ⁿ⁻¹. No se pierde ninguna posibilidad de pertenencia al descartar los bloques λ. Decidir A* ejecutando el decisor de A sobre todos los bloques de las descomposiciones y aceptando si alguna pasa completa. Para B*, intercalar un paso de cada simulación del reconocedor de B sobre cada bloque de cada descomposición; aceptar en cuanto todos los bloques de alguna acepten. Aunque una simulación no termine, no bloquea a las demás. Ambos cierres aceptan λ directamente. Para la intersección, primero decidir A*; si no pertenece, no aceptar, y si pertenece, ejecutar el reconocedor de B*. La función semicaracterística devuelve 1 en la intersección y queda indefinida fuera de ella; no necesitamos una característica total de B.
