# Autómatas de pila — transcripción

[PDF original](lf-g05.pdf) · [Resumen](lf-g05.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g05.pdf#page=1)

~~~~text
                  Lenguajes Formales, Autómatas y Computabilidad

                               Práctica 5: Autómatas de pila
                                     Versión del 28 de septiembre de 2024



Ejercicio 1. Para cada uno de los siguientes lenguajes, construir un autómata de pila que los
acepte. Hacer una versión determinística en los casos en que sea posible.
  a. {𝑎𝑛 𝑏𝑛 }.
  b. {𝑎𝑛 𝑏𝑚 | 𝑚 > 𝑛}.
  c. {𝑎𝑛 𝑏𝑚 | 𝑚 ≠ 𝑛}.
  d. {𝜔#𝜔r | 𝜔 ∈ {𝑎, 𝑏}∗ }.
                         ∗
  e. {𝜔𝜔r | 𝜔 ∈ {𝑎, 𝑏} }.
   f. {𝜔 | 𝜔 ∈ {𝑎, 𝑏}∗ ∧ 𝜔 = 𝜔r }.
  g. {𝜔 | 𝜔 ∈ {𝑎, 𝑏}∗ ∧ 𝜔 ≠ 𝜔r }.
                     ∗
  h. {𝜔 | 𝜔 ∈ {𝑎, 𝑏} ∧ |𝜔|𝑎 = |𝜔|𝑏 }.
   i. {𝜔 | 𝜔 ∈ {𝑎, 𝑏}∗ ∧ |𝜔|𝑎 > |𝜔|𝑏 }.
                     ∗
   j. {𝜔 | 𝜔 ∈ {𝑎, 𝑏} ∧ |𝜔|𝑎 ≠ |𝜔|𝑏 }.
  k. {𝜔 | 𝜔 ∈ {𝑎, 𝑏}∗ ∧ |𝜔|𝑎 = 2|𝜔|𝑏 }.
   l. {𝑎𝑛 𝑏𝑚 𝑐𝑘 | 𝑛 ≠ 𝑚 ∨ 𝑚 ≠ 𝑘}.
 m. {𝑎𝑛 𝑏𝑚 | 𝑚 = 2𝑛} ∪ {𝑎𝑛 𝑐𝑚 | 𝑛 = 2𝑚}.
  n. Cadenas de paréntesis balanceados.

Ejercicio 2. Sea el autómata de pila 𝑀 = ⟨𝑄, Σ, Γ, 𝛿, 𝑞0 , 𝑍0 , 𝐹 ⟩, donde:
                 𝑄 = {𝑞0 , 𝑞1 },      Σ = {𝑎, 𝑏, 𝑐},        Γ = {𝑍0 , 𝐴, 𝐵, 𝐶},     𝐹 = {𝑞0 }
                             𝛿(𝑞0 , 𝑎, 𝑍0 ) = (𝑞1 , 𝐴𝑍0 )       𝛿(𝑞0 , 𝑏, 𝑍0 ) = (𝑞1 , 𝐵𝑍0 )
                              𝛿(𝑞1 , 𝑎, 𝐴) = (𝑞1 , 𝐴𝐶)           𝛿(𝑞0 , 𝑏, 𝐵) = (𝑞1 , 𝐵𝐶)
                    𝛿:        𝛿(𝑞1 , 𝑐, 𝐴) = (𝑞1 , 𝜆)            𝛿(𝑞1 , 𝑐, 𝐵) = (𝑞1 , 𝜆)
                              𝛿(𝑞1 , 𝑐, 𝐶) = (𝑞1 , 𝜆)           𝛿(𝑞1 , 𝜆, 𝑍0 ) = (𝑞0 , 𝑍0 )

Deﬁnir por comprensión el lenguaje aceptado por 𝑀 .

Ejercicio 3. Dadas dos cadenas 𝛼 y 𝛽, decimos que 𝛼 es una subcadena no contigua de 𝛽
si todos los caracteres de 𝛼 aparecen en 𝛽 exactamente en el mismo orden, pero de forma no
necesariamente contigua. Por ejemplo, 𝑎𝑏, 𝑎𝑏𝑎 y 𝑎𝑎𝑎 son subcadenas no contiguas de 𝑎𝑎𝑏𝑏𝑎.
Sea ℒ el siguiente lenguaje:
            ℒ = {𝛼#𝛽 | 𝛼, 𝛽 ∈ {𝑎, 𝑏}∗ y 𝛼r es una subcadena no contigua de 𝛽}.

Dar un autómata de pila que reconozca ℒ. ¿Es un autómata determinístico?




                                                         1
~~~~

## Página 2

[Ver página en el PDF](lf-g05.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                     Práctica 5: Autómatas de pila


Ejercicio 4. Dado el alfabeto {↑, ←, ↓, →}, podemos interpretar una cadena como una serie
de pasos a dar sobre una cuadrícula. Por ejemplo, siguiendo la cadena ←←←↓, terminamos
tres pasos al oeste y un paso al sur del lugar donde comenzamos.
Sea ℒ el lenguaje de las cadenas que terminan dos pasos al norte del punto inicial (sin importar
cuántos pasos al este o al oeste), y en las que un paso al sur nunca es inmediatamente seguido
por un paso al este. Por ejemplo, ↓↑→↑→↑ es una cadena de ℒ, mientras que →↓→ y ↑↓→↑↑
no lo son.
Dar un autómata de pila que reconozca ℒ. ¿Es un autómata determinístico?

Ejercicio 5. Un lenguaje ℒ se dice libre de preﬁjos si ninguna cadena de ℒ es un preﬁjo
propio de otra cadena de ℒ. Decidir si las siguientes aﬁrmaciones son verdaderas (explicar) o
falsas (dar un contraejemplo).
 a. ℒ = 𝒩(𝑀 ) para un APD ⟹ ℒ es libre de preﬁjos.
  b. ℒ = 𝒩(𝑀 ) para un APND ⟹ ℒ es libre de preﬁjos.
  c. ℒ = ℒ(𝑀 ) para un APD ⟹ ℒ es libre de preﬁjos.
𝒩(𝑀 ) es el lenguaje aceptado por el autómata 𝑀 por pila vacía.

Ejercicio 6. Para cada uno de los siguientes lenguajes, dar un autómata de pila que los reco-
nozca por pila vacía. Si es posible, hacerlo determinístico. En caso contrario, explicar por qué
no se puede.
 a. {𝑎𝑛 𝑏𝑚 | 𝑛 ≥ 1, 𝑚 = 2𝑛}.
  b. {𝑎𝑛 𝑏𝑚 | 𝑚 ≥ 1, 𝑛 = 2𝑚}.
  c. {𝑎𝑛 𝑏𝑚 | 1 ≤ 𝑛 ≤ 2𝑚}.




                                               2
~~~~
