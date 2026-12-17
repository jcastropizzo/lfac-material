# Funciones primitivas recursivas — transcripción

[PDF original](lf-g07.pdf) · [Resumen](lf-g07.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g07.pdf#page=1)

~~~~text
                   Lenguajes Formales, Autómatas y Computabilidad

                  Práctica 7: Funciones primitivas recursivas
                                   Versión del 23 de octubre de 2024



Ejercicio 1. Mostrar que, dado un 𝑘 fijo, la función constante 𝑓(𝑥) = 𝑘 puede definirse usando
las funciones iniciales y composición (sin usar recursión primitiva).

Ejercicio 2. Probar que las siguientes funciones son primitivas recursivas, mostrando que
pueden obtenerse a partir de las funciones iniciales usando composición y/o recursión primitiva:
                                                                                                    𝑥
                                                                                                  𝑥⋰
 a. 𝑓(𝑥, 𝑦) = 𝑥 + 𝑦       b. 𝑓(𝑥, 𝑦) = 𝑥 ⋅ 𝑦       c. 𝑓(𝑥, 𝑦) = 𝑥𝑦                 d. 𝑓(𝑥, 𝑦) = 𝑥
                                                                                                ⏟
                                                                                                  𝑥

                                                                                               𝑦 veces
 e. 𝑓(𝑥) = 𝑥 ∸ 1          f. 𝑓(𝑥, 𝑦) = 𝑥 ∸ 𝑦       g. 𝑓(𝑥, 𝑦) = máx(𝑥, 𝑦)          h. 𝑓(𝑥, 𝑦) = mín(𝑥, 𝑦)
Aclaraciones:
 • En el inciso d, 𝑓(𝑥, 0) = 1.
 • 𝑥 ∸ 𝑦 = {𝑥 − 𝑦 si 𝑥 ≥ 𝑦,
              0      si 𝑥 < 𝑦.

Ejercicio 3. Sea 𝑓 : ℕ𝑛+1 → ℕ una función primitiva recursiva. Demostrar que son primitivas
recursivas las siguientes funciones:
 a. 𝑔(𝑦, 𝑥1 , …, 𝑥𝑛 ) = ∑𝑦𝑡=0 𝑓(𝑡, 𝑥1 , …, 𝑥𝑛 )        b. ℎ(𝑦, 𝑥1 , …, 𝑥𝑛 ) = ∏𝑦𝑡=0 𝑓(𝑡, 𝑥1 , …, 𝑥𝑛 )

Ejercicio 4. Llamamos predicado a cualquier función 𝑝 : ℕ𝑛 → {0, 1}. Si 𝑝 es un predica
do y 𝑝(𝑎1 , …, 𝑎𝑛 ) = 1, escribimos simplemente 𝑝(𝑎1 , …, 𝑎𝑛 ) y decimos informalmente que
“𝑝(𝑎1 , …, 𝑎𝑛 ) es verdadero”. Mostrar que los predicados binarios ≤, ≥, =, ≠, < y > son
primitivos recursivos.

Ejercicio 5. Sean 𝑝, 𝑞 : ℕ𝑛 → {0, 1} predicados primitivos recursivos. Mostrar que son primi
tivos recursivos los siguientes predicados:
 a. ¬𝑝                               b. 𝑝 ∧ 𝑞                            c. 𝑝 ∨ 𝑞

Ejercicio 6. Sean 𝑓1 , …, 𝑓𝑘 , 𝑔 : ℕ𝑛 → ℕ funciones primitivas recursivas y sean 𝑝1 , …, 𝑝𝑘 :
ℕ𝑛 → {0, 1} predicados primitivos recursivos disjuntos (es decir, tales que para todo 𝑖 ≠ 𝑗
y (𝑎1 , …, 𝑎𝑛 ) ∈ ℕ𝑛 , no sucede que 𝑝𝑖 (𝑎1 , …, 𝑎𝑛 ) = 𝑝𝑗 (𝑎1 , …, 𝑎𝑛 ) = 1). Mostrar que también es
primitiva recursiva cualquier función ℎ que cumpla:
                                          {𝑓1 (𝑥1 , …, 𝑥𝑛 ) si 𝑝1 (𝑥1 , …, 𝑥𝑛 ),
                                          {
                                          {⋮
                         ℎ(𝑥1 , …, 𝑥𝑛 ) = {
                                            𝑓 (𝑥 , …, 𝑥𝑛 ) si 𝑝𝑘 (𝑥1 , …, 𝑥𝑛 ),
                                          { 𝑘 1
                                          {𝑔(𝑥1 , …, 𝑥𝑛 ) en otro caso.
                                          {
Observar que ℎ queda completamente determinada por este esquema.




                                                   1
~~~~

## Página 2

[Ver página en el PDF](lf-g07.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad Práctica 7: Funciones primitivas recursivas

Ejercicio 7.
 a. Demostrar que el predicado
                                                          1 si 𝑥 es par
                                             par(𝑥) = {
                                                          0 si no

    es primitivo recursivo.
 b. Demostrar que la función 𝑓(𝑥) = ⌊ 𝑥2 ⌋ es primitiva recursiva.
 c. Sean 𝑓 : ℕ𝑛 → ℕ, 𝑔1 , 𝑔2 : ℕ𝑛+2 → ℕ funciones primitivas recursivas. Mostrar que también
    es primitiva recursiva cualquier función ℎ que cumpla:
                                    {𝑓(𝑥1 , …, 𝑥𝑛 )                               si 𝑡 = 0
                                    {
                ℎ(𝑥1 , …, 𝑥𝑛 , 𝑡) = {𝑔1 (𝑥1 , …, 𝑥𝑛 , 𝑘, ℎ(𝑥1 , …, 𝑥𝑛 , 𝑡 − 1))   si 𝑡 = 2𝑘 + 1
                                    {𝑔2 (𝑥1 , …, 𝑥𝑛 , 𝑘, ℎ(𝑥1 , …, 𝑥𝑛 , 𝑡 − 1))   si 𝑡 = 2𝑘 + 2
                                    {
    Observar que ℎ queda completamente determinada por este esquema.

Ejercicio 8. Sea 𝑝 : ℕ𝑛+1 → {0, 1} un predicado primitivo recursivo. Mostrar que también
son primitivas recursivas las siguientes funciones:
 a. cantidad𝑝 (𝑥1 , …, 𝑥𝑛 , 𝑦, 𝑧) = |{𝑡 | 𝑦 ≤ 𝑡 ≤ 𝑧 ∧ 𝑝(𝑥1 , …, 𝑥𝑛 , 𝑡)}|
                                     1   si ∀𝑡 tal que 𝑦 ≤ 𝑡 ≤ 𝑧 ∧ 𝑝(𝑥1 , …, 𝑥𝑛 , 𝑡)
 b. todos𝑝 (𝑥1 , …, 𝑥𝑛 , 𝑦, 𝑧) = {
                                     0   si no
                                   1       si ∃𝑡 tal que 𝑦 ≤ 𝑡 ≤ 𝑧 ∧ 𝑝(𝑥1 , …, 𝑥𝑛 , 𝑡)
 c. alguno𝑝 (𝑥1 , …, 𝑥𝑛 , 𝑦, 𝑧) = {
                                   0       si no
                                   mín{𝑡 | 𝑦 ≤ 𝑡 ≤ 𝑧 ∧ 𝑝(𝑥1 , …, 𝑥𝑛 , 𝑡)} si existe tal 𝑡
 d. mínimo𝑝 (𝑥1 , …, 𝑥𝑛 , 𝑦, 𝑧) = {
                                   0                                      si no
                                         máx{𝑡 | 𝑦 ≤ 𝑡 ≤ 𝑧 ∧ 𝑝(𝑥1 , …, 𝑥𝑛 , 𝑡)} si existe tal 𝑡
 e. máximo𝑝 (𝑥1 , …, 𝑥𝑛 , 𝑦, 𝑧) = {
                                         0                                      si no
                                  𝑢     si {𝑢} = {𝑡 | 𝑦 ≤ 𝑡 ≤ 𝑧 ∧ 𝑝(𝑥1 , …, 𝑥𝑛 , 𝑡)}
 f. único𝑝 (𝑥1 , …, 𝑥𝑛 , 𝑦, 𝑧) = {
                                  𝑧 + 1 si no

Ejercicio 9. Mostrar que las siguientes funciones son primitivas recursivas:
 a. cociente(𝑥, 𝑦) = ⌊ 𝑥𝑦 ⌋

 b. resto(𝑥, 𝑦) = 𝑥 mód 𝑦
                       1 si 𝑥 es divisor de 𝑦
 c. divide(𝑥, 𝑦) = {
                       0 si no
                  1 si 𝑥 es un número primo
 d. primo(𝑥) = {
                  0 si no
                     √
                   ⌊ 𝑥 𝑦⌋ si 𝑥 ≠ 0
 e. raíz(𝑥, 𝑦) = {
                   0      si 𝑥 = 0

 f. nprimo(𝑥) = 𝑘 donde 𝑘 es primo y hay solo 𝑥 − 1 primos positivos menores que 𝑘
Aclaración: Se asume que cociente(𝑥, 0) = 0 y resto(𝑥, 0) = 𝑥.

Ejercicio 10. Considerar la codificación de pares de naturales dada por ⟨𝑥, 𝑦⟩ = 2𝑥 (2𝑦 + 1) ∸
1. Mostrar que las funciones observadoras 𝑙, 𝑟 : ℕ → ℕ tales que 𝑙(⟨𝑥, 𝑦⟩) = 𝑥 y 𝑟(⟨𝑥, 𝑦⟩) = 𝑦
son primitivas recursivas.



                                                      2
~~~~

## Página 3

[Ver página en el PDF](lf-g07.pdf#page=3)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad Práctica 7: Funciones primitivas recursivas

Ejercicio 11. Mostrar que fib : ℕ → ℕ, la función de Fibonacci, es primitiva recursiva, donde:
                                      fib(0) = 0
                                      fib(1) = 1
                                  fib(𝑛 + 2) = fib(𝑛 + 1) + fib(𝑛)

Ejercicio 12. Considerar la codificación de secuencias finitas de números naturales dada por
[𝑎1 , …, 𝑎𝑛 ] = ∏𝑛𝑖=1 nprimo(𝑖)𝑎𝑖 , donde nprimo es la función definida en el ejercicio 9.
 a. Mostrar que la codificación dada forma una biyección entre el conjunto de secuencias
    finitas que no terminan en cero y los números naturales mayores que cero.
 b. Determinar qué valor codifica la secuencia vacía y mostrar que las siguientes funciones
    son primitivas recursivas:
        i. Longitud: |•| : ℕ → ℕ tal que |[𝑎1 , …, 𝑎𝑛 ]| = 𝑛.
       ii. Observador: • [𝑖] : ℕ → ℕ tal que [𝑎 , …, 𝑎 ][𝑖] = {𝑎𝑖 si 1 ≤ 𝑖 ≤ 𝑛
                                               1      𝑛
                                                               0 si no.
      iii. Creación: [•] : ℕ → ℕ tal que [𝑥] es la secuencia cuyo único elemento es 𝑥.
      iv. Concatenación: ∘ : ℕ2 → ℕ tal que [𝑎1 , …, 𝑎𝑛 ] ∘ [𝑏1 , …, 𝑏𝑚 ] = [𝑎1 , …, 𝑎𝑛 , 𝑏1 , …, 𝑏𝑚 ].
       v. Subsecuencia: sub : ℕ3 → ℕ tal que sub([𝑎1 , …, 𝑎𝑛 ], 𝑖, 𝑗) = [𝑎𝑖 , …, 𝑎𝑗 ].
 c. Proponer una codificación de secuencias 𝜌 : ℕ∗ → ℕ que forme una biyección entre los
    números naturales (incluyendo el cero) y el conjunto de todas las secuencias finitas de
    naturales, de forma tal que todas las funciones del ítem anterior sean primitivas recursivas.

Ejercicio 13. Sea Σ un alfabeto cualquiera, y sea #Σ : Σ → {1, 2, …, |Σ|} una enumeración
de los símbolos de Σ (es decir, una función biyectiva que asigna a cada símbolo un número
natural entre 1 y |Σ|).
 a. Proponer una codificación 𝜌Σ : Σ∗ → ℕ que forme una biyección entre las cadenas defi
    nidas sobre el alfabeto Σ y los números naturales, de forma que tal que las siguientes
    funciones sean primitivas recursivas:
        i. Cabeza: cabΣ : ℕ → ℕ tal que cabΣ (𝜌Σ (𝑥.𝜔)) = #Σ (𝑥) y cabΣ (𝜌Σ (𝜆)) = 0.
       ii. Cola: colaΣ : ℕ → ℕ tal que colaΣ (𝜌Σ (𝑥.𝜔)) = 𝜌Σ (𝜔) y colaΣ (𝜌Σ (𝜆)) = 0.
      iii. Longitud: |•|Σ : ℕ → ℕ tal que |𝜌Σ (𝜔)|Σ = |𝜔|.
      iv. Concatenación: concatΣ : ℕ2 → ℕ tal que concatΣ (𝜌Σ (𝜔1 ), 𝜌Σ (𝜔2 )) = 𝜌Σ (𝜔1 .𝜔2 ).
       v. Reversa: revΣ : ℕ → ℕ tal que revΣ (𝜌Σ (𝜔)) = 𝜌Σ (𝜔r ).
 b. Un lenguaje ℒ ⊆ Σ∗ se dice primitivo recursivo si el predicado 𝑝ℒ : Σ∗ → {0, 1} tal que:
                                  1   si la cadena codificada por 𝑥 pertenece a ℒ
                     𝑝ℒ (𝑥) = {
                                  0   si no

    es primitivo recursivo.
    Mostrar que ℒ = {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 es par} es un lenguaje primitivo recursivo.




                                                   3
~~~~

## Página 4

[Ver página en el PDF](lf-g07.pdf#page=4)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad Práctica 7: Funciones primitivas recursivas

Ejercicio 14.
 a. Sea 𝑀 = ⟨𝑄, Σ, 𝛿, 𝑞0 , 𝐹 ⟩ un autómata finito determinístico. Mostrar que, si se define una
    enumeración #𝑄 : 𝑄 → {1, 2, …, |𝑄|} de los estados de 𝑀 , entonces la función 𝛿̃ : ℕ2 →
    ℕ tal que:

          ̃ 𝑦) = {𝛿(𝑞, 𝑠)
          𝛿(𝑥,
                              si existen 𝑞 ∈ 𝑄, 𝑠 ∈ Σ tales que 𝑥 = #𝑄 (𝑞) ∧ 𝑦 = #Σ (𝑠)
                  0           si no

    es primitiva recursiva.
 b. Demostrar que todo lenguaje regular es primitivo recursivo.

Ejercicio 15. Sea 𝐺 = ⟨𝑉𝑁 , 𝑉𝑇 , 𝑃 , 𝑆⟩ una gramática independiente del contexto, y sea 𝑉 =
𝑉𝑁 ∪ 𝑉𝑇 .
 a. Mostrar que es primitiva recursiva la función step𝐺 : ℕ → ℕ tal que, si 𝜔 ∈ 𝑉 ∗ ,
                              step𝐺 (𝜌𝑉 (𝜔)) = [𝜌𝑉 (𝛼1 ), …, 𝜌𝑉 (𝛼𝑛 )],
    donde 𝛼1 , …, 𝛼𝑛 son todas las cadenas de 𝑉 ∗ tales que 𝜔 ⇒ 𝛼𝑖 , es decir, que pueden
                                                                        𝐿
    obtenerse a partir de 𝜔 reescribiendo el primer no terminal desde la izquierda (si 𝜔 no
    tiene ningún no terminal, entonces step𝐺 (𝜌𝑉 (𝜔)) = [ ]).
 b. Mostrar que es primitiva recursiva la función sent𝐺 : ℕ → ℕ tal que, si 𝜔 ∈ 𝑉 ∗ ,
                                 sent𝐺 (𝑡) = [𝜌𝑉 (𝛼1 ), …, 𝜌𝑉 (𝛼𝑛 )],
                                                                        𝑡
    donde 𝛼1 , …, 𝛼𝑛 son todas las cadenas de 𝑉 ∗ tales que 𝑆 ⇒ 𝛼𝑖 , es decir, que pueden
                                                                        𝐿
    obtenerse a partir de 𝑆 tras 𝑡 pasos de una derivación más a la izquierda.
 c. Demostrar que si 𝐺 no es recursiva a izquierda, entonces ℒ(𝐺) es un lenguaje primitivo
    recursivo.
    Sugerencia: Tener en cuenta que si 𝐺 no es recursiva a izquierda y una cadena 𝜔 ∈ 𝑉 ∗
    se obtiene desde 𝑆 tras 𝑘|𝑉𝑁 | pasos de derivación (para 𝑘 = 1, 2, …), necesariamente sus
    primeros 𝑘 símbolos son terminales.




                                               4
~~~~
