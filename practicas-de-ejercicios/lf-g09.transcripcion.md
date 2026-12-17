# Indecidibilidad — transcripción

[PDF original](lf-g09.pdf) · [Resumen](lf-g09.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g09.pdf#page=1)

~~~~text
                    Lenguajes Formales, Autómatas y Computabilidad

                                 Práctica 9: Indecidibilidad
                                    Versión del 6 de noviembre de 2024



Ejercicio 1. Usando la técnica de diagonalizacón, probar que las siguientes funciones no son
computables:
                    1    si Φ(1)
                             𝑥 (𝑦) ↓                                         1    si Φ(1)
                                                                                      𝑥 (𝑦) = 0
 a. 𝑓1 (𝑥, 𝑦) = {                                         b. 𝑓2 (𝑥, 𝑦) = {
                    0    si no                                               0    si no

                    1      si Φ(1)        (1)
                               𝑥 (𝑦) ↓ y Φ𝑥 (𝑦) > 𝑧                      1       si Φ(1)        (1)
                                                                                     𝑥 (𝑥) ↓ y Φ𝑥 (𝑥) ≠ 𝑥
 c. 𝑓3 (𝑥, 𝑦, 𝑧) = {                                      d. 𝑓4 (𝑥) = {
                    0      si no                                         0       si no

Ejercicio 2. Reduciendo cualquier función del ejercicio 1, probar que las siguientes funciones
no son computables:
                    1    si Φ(1)
                             𝑥 (𝑦) ↑
 a. 𝑔1 (𝑥, 𝑦) = {
                    0    si no

                          1   si Φ(1)        (1)        (1)      (1)
                                  𝑥 (𝑧) ↓ y Φ𝑦 (𝑤) ↓ y Φ𝑥 (𝑧) > Φ𝑦 (𝑤)
 b. 𝑔2 (𝑥, 𝑦, 𝑧, 𝑤) = {
                          0   si no

                        𝑧 + 1 si Φ(1)        (1)
                                  𝑥 (𝑦) ↓ y Φ𝑥 (𝑦) ≠ 𝑧
 c. 𝑔3 (𝑥, 𝑦, 𝑧) = {
                        0     si no

                        (Φ(1)  (1)
                          𝑥 ∘ Φ𝑦 )(𝑧)      si Φ(1)         (1)  (1)
                                               𝑦 (𝑧) ↓ y (Φ𝑥 ∘ Φ𝑦 )(𝑧) ↓
 d. 𝑔4 (𝑥, 𝑦, 𝑧) = {
                        0                  si no

Ejercicio 3. Probar que la siguiente función no es computable, reduciendo la función 𝑓4 del
ejercicio 1.

                                               𝑧   si Φ(1)        (1)
                                                       𝑥 (𝑦) ↓ y Φ𝑥 (𝑦) ≠ 𝑧
                              𝑔3′ (𝑥, 𝑦, 𝑧) = {
                                               0   si no

Sugerencia: Revisar que la reducción maneje correctamente el caso 𝑓4 (0).

Ejercicio 4. Decimos que una función parcialmente computable 𝑓 es extensible si existe una
función computable 𝑔 tal que 𝑔(𝑥) = 𝑓(𝑥) para todo 𝑥 ∈ Dom(𝑓). Probar que existen funciones
parcialmente computables que no son extensibles. (Sugerencia: considerar una función tal que,
con su extensión, se podría computar alguna variabnte del halting problem).

Ejercicio 5. Determinar si la siguiente función es o no computable.
                  {      si la cantidad de estrellas en el universo el 23 de junio
                  {𝑥 + 1
           𝑓(𝑥) = {      de 1912 a las 2:15, hora de Londres, era impar
                  {0     si no
                  {




                                                     1
~~~~

## Página 2

[Ver página en el PDF](lf-g09.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                       Práctica 9: Indecidibilidad

Ejercicio 6. Demostrar o refutar cada una de las siguientes afirmaciones:
 a. Si 𝑆 es computable, entonces es c.e.
 b. Si 𝑆 es c.e., entonces 𝑆 es computable o su complemento lo es.
 c. Si 𝑆 es c.e., entonces su complemento es c.e.

Ejercicio 7. Decidir cuáles de los siguientes conjuntos son primitivos recursivos, cuáles son
computables, cuáles son c.e. y cuáles son co-c.e.:
 a. {𝑥 | Φ(1)
          𝑥 (𝑥) = 2𝑥}

 b. {𝑥 | 1 ∈ Dom Φ(1)
                  𝑥 }

 c. {𝑥 | Dom Φ(1)
              𝑥 ⊆ {0, …, 𝑥}}

 d. {⟨𝑥, 𝑦⟩ | ∀𝑧 ∈ (Dom Φ(1)      (1)           (1)      (1)
                         𝑥 ∩ Dom Φ𝑦 ) vale que Φ𝑥 (𝑧) < Φ𝑦 (𝑧)}

 e. {⟨𝑥, 𝑦, 𝑖, 𝑡⟩ | ∃𝜎 tal que Snap(1) (𝑥, 𝑦, 𝑡) = ⟨𝑖, 𝜎⟩}
  f. {⟨𝑥, 𝑦, 𝑖⟩ | ∃𝜎, 𝑡 tales que Snap(1) (𝑥, 𝑦, 𝑡) = ⟨𝑖, 𝜎⟩}




                                                   2
~~~~
