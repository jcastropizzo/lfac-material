# Autómatas finitos con transiciones λ — transcripción

[PDF original](clase-AFNDlambda.pdf) · [Resumen](clase-AFNDlambda.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase-AFNDlambda.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

  Autómatas finitos no determinísticos con transiciones instantáneas y
                        Expresiones Regulares



                         Segundo Cuatrimestre 2024



Bibliografía
Capítulo 3, Introduction to Automata Theory, Languages and Computation, J.
Hopcroft, R. Motwani, J. Ullman, Second Edition, Addison Wesley, 2001.



                                      1 / 12
~~~~

## Página 2

[Ver página en el PDF](clase-AFNDlambda.pdf#page=2)

~~~~text
En esta clase




    I   Autómatas finitos no determinísticos con transiciones instantáneas.
    I   Teorema: Equivalencia entre AFND-λ y AFND.




                                      2 / 12
~~~~

## Página 3

[Ver página en el PDF](clase-AFNDlambda.pdf#page=3)

~~~~text
Definición (Autómata Finito No Determinístico con transiciones λ)
Un AFND-λ es una 5-upla hQ, Σ, δ, q0 , F i donde
Q es conjunto de estados
Σ es el alfabeto de entrada
q0 es estado inicial
F es conjunto de estados finales
δ : Q × (Σ ∪ {λ}) → P (Q).

Demostraremos que para todo AFND-λ hay un AFND que reconoce el
mismo lenguaje. Vamos a necesitar herramientas.




                                  3 / 12
~~~~

## Página 4

[Ver página en el PDF](clase-AFNDlambda.pdf#page=4)

~~~~text
Clausura λ

   La clausura λ de un estado q, Clλ (q), es el conjunto de estados
   alcanzable desde q, siguiendo sólo transiciones λ.
   Usamos la noción de clausura transitivo-reflexiva para definir Clλ .

   Definición (clausura λ de un estado)
   Dado un AFND-λ (Q, Σ, δ, qo , F ).
   Sea R ⊆ Q × Q tal que (q, p) ∈ R si y solo si p ∈ δ(q, λ).
   Definimos Clλ : Q → P(Q),

                            Clλ (q) = {p : (q, p) ∈ R∗ }

   Notar que q ∈ Clλ (q).

   Definición (clausura λ de un conjunto de estados P )
                                           S
                             Clλ (P ) =          Clλ (q) .
                                          q∈P



                                        4 / 12
~~~~

## Página 5

[Ver página en el PDF](clase-AFNDlambda.pdf#page=5)

~~~~text
Extendemos la definición de δ a conjuntos deSestados,
δ : P (Q) × (Σ ∪ {λ}) → P(Q), δ (P, a) =      δ (q, a).
                                              q∈P


Definición (función transición-sin-λ δb)
Dado un AFND-λ M = (Q, Σ, δ, q0 , F ) con δ : Q × (Σ ∪ {λ}) → P(Q)
definimos la función de transición -sin-λ δb : Q × Σ → P (Q)
                                
     δb (q, a) = Clλ δ Clλ (q), a

Notar que δb (q, a) puede ser distinto de δ (q, a).
Extendemos δb a conjuntos de estados,
                                   S b
δb : P (Q) × Σ → P(Q), δb (P, a) =    δ (q, a).
                                     q∈P
Extendemos δb a palabras δb : Q × Σ∗ → P (Q),
                                                     
δb (q, λ) = Clλ (q),                          b x), a .
                              δb (q, xa) = δb δ(q,




                                     5 / 12
~~~~

## Página 6

[Ver página en el PDF](clase-AFNDlambda.pdf#page=6)

~~~~text
Atención!!
Aqui se usa δb para definir aceptación en AFND-λ M = hQ, Σ, δ, q0 , F i.

Definición (lenguaje aceptado por un AFND-λ)
Sea AFND-λ M = hQ, Σ, δ, q0 , F i. El lenguaje aceptado por M , L (M ),
es el conjunto de cadenas aceptadas por M ,
                             n                       o
                    L (M ) = x : δb (q0 , x) ∩ F 6= φ .




                                   6 / 12
~~~~

## Página 7

[Ver página en el PDF](clase-AFNDlambda.pdf#page=7)

~~~~text
Teorema (equivalencia entre AFND y AFND-λ)
Dado un AFND-λ M = hQ, Σ, δ, q0 , F i hay un AFND
M 0 = hQ, Σ, δ 0 , q0 , F 0 i tal que L(M ) = L(M 0 ).




                                   7 / 12
~~~~

## Página 8

[Ver página en el PDF](clase-AFNDlambda.pdf#page=8)

~~~~text
Demostración del teorema
   Sea AFND-λ M = hQ, Σ, δ, q0 , F i donde δ : Q × Σ ∪ {λ} → P(Q).
   Usaremos las versiones extendidas de δ en ambos argumentos, conjuntos
   de estados, y palabras de Σ∗ .
   Sea δb : Q × Σ → P(Q) la función de transición-sinλ.
   Usaremos también las versiones extendidas en δb en ambos argumentos,
   conjuntos de estados, y palabras de Σ∗ .
   Definimos AFND M 0 = hQ, Σ, δ 0 , q0 , F 0 i, donde δ 0 : Q × Σ → P(Q),

                 δ 0 (q, a) = δb (q, a) , para cada a ∈ Σ y q ∈ Q

   Definimos δ 0 para conjuntos y para cadenas de la manera estandard,
   δ 0 : P(Q) × Σ → P(Q) y δ 0 : Q × Σ∗ → P(Q).

                         
                               F         , si Clλ (q0 ) ∩ F = ∅
                  F0 =
                             F ∪ {q0 }    , si no.
                         

   Observar que F 0 ⊇ F .
                                         8 / 12
~~~~

## Página 9

[Ver página en el PDF](clase-AFNDlambda.pdf#page=9)

~~~~text
   Debemos ver para toda x ∈ Σ∗ , x ∈ L (M ) si y solo si x ∈ L (M 0 ).
   Caso x = λ.

   Supongamos λ ∈ L (M ). Entonces, δ(q b 0 , λ) ∩ F 6= ∅.
   Como bδ(q0 , λ) = Clλ (q0 ) tenemos Clλ (q0 ) ∩ F 6= ∅.
   Luego F 0 = F ∪ {q0 } y por lo tanto q0 ∈ F 0 , entonces λ ∈ L(M 0 ).

   Supongamos λ ∈ L (M 0 ). Entonces, δ 0 (q0 , λ) ∩ F 0 6= ∅.
   Por definición de δ 0 tenemos δ 0 (q0 , λ) = {q0 }.
   Luego q0 ∈ F 0 y necesariamente Clλ (q0 ) ∩ F 6= ∅,
(asumir Clλ (q0 ) ∩ F = ∅ implica F = F 0 y q0 6∈ F 0 , lo que contradice q0 ∈ F 0 ).
   Dado que δ(q
              b 0 , λ) = Clλ (q0 ), tenemos δ(qb 0 , λ) ∩ F 6= ∅, y por la
   definición de palabra aceptada en AFND-λ, λ ∈ L (M ).




                                        9 / 12
~~~~

## Página 10

[Ver página en el PDF](clase-AFNDlambda.pdf#page=10)

~~~~text
Caso |x| ≥ 1. Debemos ver que x ∈ L (M ) si y solo si x ∈ L (M 0 ).
Demostremos que δ 0 (q0 , x) = δb (q0 , x), para todo x ∈ Σ+ .
Lo hacemos por inducción en la longitud de la cadena.
Caso base |x| = 1. Sea x = a. Por definición de M 0 , δ 0 (q, a) = δb (q, a).
Caso inductivo |x| > 1. Sea x = wa y asumamos que vale para w.

  δ 0 (q0 , wa) = δ 0 (δ 0 (q0 , w), a) = δ 0 (δb (q0 , w), a),
                       | {z }                  | {z }
                las expresiones tomadas por las llaves son iguales por h.i.

y para cualquier P ⊆ Q
                              [                      [
               δ 0 (P, a) =         δ 0 (q, a) =         δb (P, a) = δb (P, a)
                              q∈P                  q∈P


haciendo P = δb (q0 , w), tenemos que

        δ 0 (q0 , wa) = δ 0 (δb (q0 , w) , a) = δ(
                                                b δb (q0 , w) , a) = δ(q
                                                                     b 0 , wa).



                                           10 / 12
~~~~

## Página 11

[Ver página en el PDF](clase-AFNDlambda.pdf#page=11)

~~~~text
Seguimos con el caso |x| ≥ 1.
Supongamos x ∈ L (M ). Entonces, δb (q0 , x) ∩ F 6= ∅,
Por lo tanto, δ 0 (q0 , x) ∩ F 0 6= ∅, ya que F ⊆ F 0
Concluimos x ∈ L (M 0 ) .
Supongamos x ∈ L (M 0 ). Entonces, δ 0 (q0 , x) ∩ F 0 6= ∅.
Dado
        que F 0 = F ó F 0 
                            = F ∪ {q0 },                               
  δb (q0 , x) ∩ F 6= ∅ ó δb (q0 , x) ∩ {q0 } 6= ∅ ∧ Clλ (q0 ) ∩ F 6= ∅
                                     por def. de F 0
implica
x ∈ L (M ) ó x ∈ L (M )
luego
x ∈ L (M ) .

2




                                    11 / 12
~~~~

## Página 12

[Ver página en el PDF](clase-AFNDlambda.pdf#page=12)

~~~~text
Ejercicios


 1. Demostrar que ara cada AFND M = hQ, Σ, δ, q0 , F i existe otro AFND -λ
     M 0 = hQ0 , Σ, δ 0 , q00 , F 0 i tal que L(M ) = L(M 0 ) y F 0 tiene un único estado
     final.
 2. Indicar Verdadero o Falso y justificar
     Sea Σ un alfabeto con al menos dos símbolos, y sea a un símbolo de Σ.
     Sea AFND M = hQ, Σ, δ, q0 , F i. Considerar el AFND-λ
     M 0 = hQ, Σ \ {a}, δ 0 , q0 , F i que se obtiene de reemplazar todas las transiciones
     con el símbolo a por transiciones λ. Es decir,
     • para todo q ∈ Q, para todo x ∈ Σ tal que x 6= a, δ 0 (q, x) = δ(q, x),
     • para todo q ∈ Q, δ 0 (q, λ) = δ(q, a),
     ¿Cual es el lenguaje aceptado por M 0 ?
  3. ¿Se puede acotar superiormente cuantas transiciones requiere la aceptación de
     una palabra en un AFND-λ?




                                              12 / 12
~~~~
