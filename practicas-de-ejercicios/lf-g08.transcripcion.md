# Funciones computables — transcripción

[PDF original](lf-g08.pdf) · [Resumen](lf-g08.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g08.pdf#page=1)

~~~~text
                  Lenguajes Formales, Autómatas y Computabilidad

                       Práctica 8: Funciones computables
                                Versión del 19 de noviembre de 2024



Ejercicio 1. Definir macros en el lenguaje 𝒮++ para las siguientes pseudo-instrucciones:
 a. 𝑉 = 0                      Asigna el valor 0 a la variable 𝑉
 b. 𝑉 = 𝑉 + 𝑘                  Suma 𝑘 al valor de la variable 𝑉
 c. 𝑉 = 𝑘                      Asigna el valor 𝑘 (constante) a la variable 𝑉
 d. 𝑉1 = 𝑉2                    Asigna el valor de la variable 𝑉2 a la variable 𝑉1
 e. 𝑉1 = 𝑉1 + 𝑉2               Suma el valor de la variable 𝑉2 al valor de la variable 𝑉1
  f. if 𝑉 ≠ 0 then {           Si la variable 𝑉 es distinta de 0, ejecuta el programa 𝑃
         𝑃
     }
 g. if 𝑉 ≠ 0 then {            Si la variable 𝑉 es distinta de 0, ejecuta el programa 𝑃1 , y en
        𝑃1                     caso contrario ejecuta el programa 𝑃2
    } else {
        𝑃2
    }
 h. loop                       Entra en un ciclo infinito
            (𝑛)
  i. 𝑉 = Ψ𝑃 (𝑉1 , …, 𝑉𝑛 )      Si el programa 𝑃 termina al tomar como entrada los valores de
                               𝑉1 , …, 𝑉𝑛 , asigna el resultado de su ejecución a la variable 𝑉 ; en
                               caso contrario, se cuelga

Ejercicio 2.
 a. Dar un pseudo-programa en el lenguaje 𝒮++ que compute la función de dos variables
    𝑓(𝑥1 , 𝑥2 ) = 𝑥1 + 𝑥2 . Se pueden usar las macros definidas en el ejercicio anterior (o definir
    nuevas).
 b. Dar el programa que resulta de expandir todas las macros utilizadas en el inciso anterior.
    Prestar especial atención a la instanciación de variables frescas.
 c. Sea 𝑃 el programa obtenido en el ejercicio anterior. Determinar cuáles son las siguientes
    tres funciones computadas por 𝑃 según la cantidad de argumentos que recibe:
                        (1)                   (2)                      (3)
                       Ψ𝑃 : ℕ → ℕ,          Ψ𝑃 : ℕ2 → ℕ,              Ψ𝑃 : ℕ3 → ℕ

Ejercicio 3.
 a. Considerar la clase de funciones computables (por un programa de 𝒮++):
                                (𝑛)
                              {Ψ𝑃 | 𝑃 es un programa de 𝒮++, 𝑛 ≥ 1}.

    Mostrar que todas las funciones primitivas recursivas son computables.
 b. Sin dar un programa en 𝒮++, mostrar que la función 𝑓(𝑥, 𝑦) = 𝑥𝑦 es una función
    computable.

                                                    1
~~~~

## Página 2

[Ver página en el PDF](lf-g08.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                              Práctica 8: Funciones computables

Ejercicio 4. Sea 𝑟 : ℕ𝑛 → {0, 1} un predicado primitivo recursivo. Definir macros en el
lenguaje 𝒮++ para las siguientes pseudo-instrucciones:
 a. while 𝑟(𝑥1 , …, 𝑥𝑛 ) do {                                b. if 𝑟(𝑥1 , …, 𝑥𝑛 ) then {
       𝑃                                                            𝑃1
    }                                                           } else {
                                                                    𝑃2
                                                                }

Ejercicio 5. Demostrar en cada caso que el lenguaje ℒ es computable. Es decir, usando la
codificación de cadenas y las funciones definidas en el ejercicio 11 de la práctica 7, dar para
cada lenguaje ℒ un (pseudo-)programa 𝑃 tal que
                           (1)         1       si la cadena codificada por 𝑥 ∈ ℒ
                         Ψ𝑃 (𝑥) = {
                                       0       si no.

 a. ℒ = {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 = |𝜔|𝑏 }.                        b. ℒ = {𝑎𝑛 𝑏𝑚 | 1 ≤ 𝑛 ≤ 𝑚}.
 c. ℒ = {𝑎𝑛 𝑏𝑛 𝑐𝑛 | 𝑛 ≥ 1}.                                  d. ℒ = {𝜔 ∈ {𝑎, 𝑏}∗ | 𝜔 = 𝜔r }.
 e. ℒ = {𝜔𝜔 | 𝜔 ∈ {𝑎, 𝑏}∗ }.                                 f. ℒ = {𝑎𝑛 | 𝑛 es primo}.

Ejercicio 6. Dadas las funciones parciales 𝑓, 𝑔 : ℕ → ℕ dadas por:
                                           1    si 𝑥 = 3
                                 𝑓(𝑥) = {                            𝑔(𝑥) = 2𝑥
                                           ↑    si no

Demostrar que la siguiente función es parcialmente computable:
                                                 𝑓(𝑥)   si 𝑥 ≥ 5 ∨ 𝑥 = 3
                                    ℎ(𝑥) = {
                                                 𝑔(𝑥)   si no

Ejercicio 7.
 a. Sea 𝑟 : ℕ𝑛+1 → {0, 1} un predicado computable. Mostrar que la siguiente función es
    parcialmente computable:
                                            mín{𝑡 | 𝑡 ≥ 𝑦 ∧ 𝑟(𝑥1 , …, 𝑥𝑛 , 𝑡)}      si existe tal 𝑡
                𝜇𝑟 (𝑥1 , …, 𝑥𝑛 , 𝑦) = {
                                            ↑                                       si no

 b. Usando el resultado anterior, demostrar que si una función 𝑓 : ℕ → ℕ es biyectiva y
    computable, su inversa 𝑓 −1 también es computable.

Ejercicio 8. Decimos que un programa de 𝒮++ es aburrido si en todas sus instrucciones del
tipo while 𝑉 ≠ 0 do { 𝑃 }, la variable usada en la condición es una variable temporal (es
decir, del tipo 𝑍𝑖 ).
Demostrar que el siguiente predicado es primitivo recursivo:
                            1       si el programa cuyo número es 𝑥 es aburrido
                    𝑟(𝑥) = {
                            0       si no

Ejercicio 9. Usando las funciones primitivas recursivas Step(𝑛) y Snap(𝑛) : ℕ𝑛+2 → ℕ vistas
en clase, demostrar que las siguientes funciones son parcialmente computables:
                    1   si 𝑦 ∈ Dom Φ(1)
                                    𝑥                                     1    si Dom Φ(1)
                                                                                       𝑥 ≠⌀
 a. 𝑓1 (𝑥, 𝑦) = {                                           b. 𝑓2 (𝑥) = {
                    ↑   si no                                             ↑    si no
                    1   si 𝑦 ∈ Im Φ(1)
                                   𝑥                                           1   si Dom Φ(1)     (1)
                                                                                           𝑥 ∩ Im Φ𝑦 ≠ ⌀
 c. 𝑓3 (𝑥, 𝑦) = {                                           d. 𝑓4 (𝑥, 𝑦) = {
                    ↑   si no                                                  ↑   si no


                                                        2
~~~~

## Página 3

[Ver página en el PDF](lf-g08.pdf#page=3)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad              Práctica 8: Funciones computables

Ejercicio 10. Sea 𝑓 : ℕ → ℕ una función parcialmente computable en tiempo polinomial; i.e.,
                            (1)
existe un programa 𝑃 con Ψ𝑃 (𝑥) = 𝑓(𝑥) tal que, para algún polinomio 𝑄, 𝑃 no requiere más
de 𝑄(⌈log2 (𝑥)⌉) pasos para terminar.
 a. Mostrar que 𝑓 es primitiva recursiva.
 b. ¿Sucede lo mismo si la cota es exponencial, doblemente exponencial, etc.?
 c. ¿Qué podemos decir, en general, sobre la complejidad temporal de una función compu-
    table que no sea primitiva recursiva?




                                            3
~~~~
