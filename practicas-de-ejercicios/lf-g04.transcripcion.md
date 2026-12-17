# Expresiones regulares — transcripción

[PDF original](lf-g04.pdf) · [Resumen](lf-g04.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g04.pdf#page=1)

~~~~text
                    Lenguajes Formales, Autómatas y Computabilidad

                           Práctica 4: Expresiones regulares
                                   Versión del 22 de septiembre de 2024



Ejercicio 1. Dar expresiones regulares para los lenguajes de los ejercicios 1 a 3 de la práctica
2, a excepción de los incisos d y e del ejercicio 1.

Ejercicio 2. Calcular las siguientes derivadas:
 a. 𝜕1 (10∗ 1)                                          b. 𝜕0 (10∗ 1)
 c. 𝜕𝑎 (𝑎𝑏∗ |𝑎𝑐|𝑐+ )                                    d. 𝜕𝑎 (𝑎+ 𝑏𝑎)
 e. 𝜕𝑎 (𝑎∗ 𝑏𝑎)                                          f. 𝜕1 (𝜕0 (0(1|𝜆)|1+ ))

Ejercicio 3. Pasar las siguientes expresiones regulares a autómatas ﬁnitos (mediante el mé-
todo de las derivadas):
 a. (0|1)∗ 01                                           b. (𝑎(𝑏|𝜆)|𝑏+ )

Ejercicio 4. Pasar del autómata ﬁnito a la expresión regular los siguientes autómatas (me-
diante el método de las ecuaciones):
 a. 𝑀1 = ⟨𝑄1 , Σ1 , 𝛿1 , 𝑞1 , 𝐹1 ⟩, donde:

                                                                                         𝑎 𝑏
             𝑄1 = {0, 1},        Σ1 = {𝑎, 𝑏},      𝑞1 = 0,       𝐹1 = {1},        𝛿1 = 0 1 1
                                                                                       1 1 0

  b. 𝑀2 = ⟨𝑄2 , Σ2 , 𝛿2 , 𝑞2 , 𝐹2 ⟩, donde:

                                                                                         𝑎   𝑏
                                                                                       1 2   3
            𝑄2 = {1, 2, 3},       Σ2 = {𝑎, 𝑏},      𝑞2 = 1,       𝐹2 = {2},       𝛿2 =
                                                                                       2 1   2
                                                                                       3 2   2

  c. El autómata no determinístico 𝑀3 = ⟨𝑄3 , Σ3 , 𝛿3 , 𝑞3 , 𝐹3 ⟩, donde:

                                                                                         𝑎     𝑏
                                                                                   0    {1}    ⌀
      𝑄3 = {0, 1, 2, 3},      Σ3 = {𝑎, 𝑏},       𝑞3 = 0,      𝐹3 = {2},       𝛿3 = 1   {1, 2}  ⌀
                                                                                   2    {3}   {2}
                                                                                   3    {3} {3, 0}




                                                    1
~~~~

## Página 2

[Ver página en el PDF](lf-g04.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                            Práctica 4: Expresiones regulares


Ejercicio 5. Demostrar que valen las siguientes identidades, es decir, que los lenguajes de-
notados en cada caso por las dos expresiones regulares son iguales. 𝑅 y 𝑆 son expresiones
regulares.
 a. (𝑅∗ |𝑅) = 𝑅∗                                           b. 𝑅.𝑅∗ = 𝑅∗ .𝑅
 c. 𝑅.𝑅∗ .𝑅 = 𝑅.𝑅.𝑅∗                                       d. (𝑅∗ )∗ = 𝑅∗
 e. 𝑅(𝑆.𝑅)∗ = (𝑅.𝑆)∗ .𝑅

Ejercicio 6. Dar ejemplos de expresiones regulares 𝑅, 𝑆 y 𝑇 que demuestren las siguientes
desigualdades (es decir, que no valen las igualdades en general):
 a. 𝑅|𝜆 ≠ 𝑅                                                b. 𝑅.𝑆 ≠ 𝑆.𝑅
 c. 𝑅.𝑅 ≠ 𝑅                                                d. 𝑅|(𝑆.𝑇 ) ≠ (𝑅|𝑆).(𝑅|𝑇 )

Ejercicio 7. Dado el AFD 𝑀 = ⟨{0, 1, 2, 3}, {𝑎, 𝑏, 𝑐}, 𝛿, 0, {2, 3}⟩, donde:

                                               𝑎       𝑏    𝑐
                                           0   1       3    –
                                           1   –       –    2
                                           2   –       1    –
                                           3   3       –    1

Dar una expresión regular que denote el lenguaje (Ini(ℒ(𝑀 )))∗ .

Ejercicio 8. Sea ℒ = ℒ((12|2)∗ (𝜆|1)). Dar una expresión regular que denote ℒc , tomando el
complemento con respecto al alfabeto {1, 2}.

Ejercicio 9. Dar una expresión regular que denote el siguiente lenguaje:
                        ℒ = {𝜔 ∈ {𝑎, 𝑏}∗ | 𝑏𝑎𝑏 no es subcadena de 𝜔}.

Ejercicio 10.

 a. Dar un método que, dada una expresión regular 𝐸, permita obtener una expresión regular
    para las cadenas iniciales de ℒ(𝐸). Es decir, obtener 𝐸 ′ tal que
                         ℒ(𝐸 ′ ) = Ini(ℒ(𝐸)) = {𝛼 | ∃𝛽 tal que 𝛼𝛽 ∈ ℒ(𝐸)}.
     El método se puede deﬁnir por inducción sobre la estructura de 𝐸.
  b. Aplicar el método propuesto para obtener una expresión regular para Ini(ℒ((𝑎𝑎|𝑏𝑏)∗ )).




                                                   2
~~~~
