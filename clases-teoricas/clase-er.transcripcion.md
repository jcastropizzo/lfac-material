# Expresiones regulares y equivalencia con AF — transcripción

[PDF original](clase-er.pdf) · [Resumen](clase-er.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase-er.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

                             Expresiones Regulares



                         Segundo Cuatrimestre 2024



Bibliografía
Capítulo 3, Introduction to Automata Theory, Languages and Computation, J.
Hopcroft, R. Motwani, J. Ullman, Second Edition, Addison Wesley, 2001.




                                      1 / 15
~~~~

## Página 2

[Ver página en el PDF](clase-er.pdf#page=2)

~~~~text
En esta clase




    I   Definición de expresión regular
    I   Teorema: Para cada AFD M hay una expresion regular r tal que
        r = L(M ).
    I   Teorema: Para cada expresion regular r hay un AFND-λ M con un
        solo estado final y sin transiciones de salida tal que r = L(M ).




                                      2 / 15
~~~~

## Página 3

[Ver página en el PDF](clase-er.pdf#page=3)

~~~~text
Definición
[Expresión regular] Dado un alfabeto Σ, una expresión regular denota un
lenguaje sobre Σ:
  I   ∅ es una expresión regular que denota el conjunto vacío ∅.
  I   λ es una expresión regular que denota el conjunto {λ}.
  I   para cada a ∈ Σ, a es es una expresión regular que denota el
      conjunto {a}.
  I   si r y s denotan los lenguajes R y S entonces
        r | s denota R ∪ S,
        rs     denota RS,
        r∗     denota R∗ , y
          +
        r      denota R+ .




                                   3 / 15
~~~~

## Página 4

[Ver página en el PDF](clase-er.pdf#page=4)

~~~~text
Ejemplo

 I   00
           ∗
 I   (0 | 1)
           ∗           ∗
 I   (0 | 1) 00 (0 | 1)
               ∗
 I (1 | 10)
                   ∗
 I (0 | λ) (1 | 10)




                           4 / 15
~~~~

## Página 5

[Ver página en el PDF](clase-er.pdf#page=5)

~~~~text
Definición (Autómata Finito No Determinístico con transiciones λ)
Un AFND-λ es una 5-upla hQ, Σ, δ, q0 , F i donde
Q es conjunto de estados
Σ es el alfabeto de entrada
q0 es estado inicial
F es conjunto de estados finales
δ : Q × (Σ ∪ {λ}) → P (Q).




                                  5 / 15
~~~~

## Página 6

[Ver página en el PDF](clase-er.pdf#page=6)

~~~~text
Teorema
Dada una expresión regular r, existe un AFND-λ M con un solo estado
final y sin transiciones a partir del mismo tal que L (M ) = r.
Demostración. Caso base: r = ∅,




Caso base: r = λ,




Caso base: r = a.




                                6 / 15
~~~~

## Página 7

[Ver página en el PDF](clase-er.pdf#page=7)

~~~~text
Caso inductivo: supongamos la expresión regular es r1 |r2 , r1 r2 , r1∗ , ó r2+ y
asumimos que vale la propiedad para r1 y para r2 .
Es decir, tanto para r1 como para r2 existen AFND-λ M1 y M2 con un
solo estado final y sin transiciones a partir del mismo, tal que
L (M1 ) = r1 y L (M2 ) = r2 .




                                      7 / 15
~~~~

## Página 8

[Ver página en el PDF](clase-er.pdf#page=8)

~~~~text
Caso r = r1 | r2 . Por h.i. existen M1 = hQ1 , Σ1 , δ1 , q1 , {f1 }i y
M2 = hQ2 , Σ2 , δ2 , q2 , {f2 }i tales que L (M1 ) = r1 L (M2 ) = r2 . Sea
M = hQ1 ∪ Q1 ∪ {q0 , f0 } , Σ1 ∪ Σ1 , δ, q0 , {f0 }i




  I δ (q0 , λ) = {q1 , q2 }
  I δ (q, a) = δ1 (q, a) para q ∈ Q1 − {f1 } y a ∈ Σ1 ∪ {λ}
  I δ (q, a) = δ2 (q, a) para q ∈ Q2 − {f2 } y a ∈ Σ2 ∪ {λ}
  I δ (f1 , λ) = δ (f2 , λ) = {f0 }.
                                     8 / 15
~~~~

## Página 9

[Ver página en el PDF](clase-er.pdf#page=9)

~~~~text
Caso r = r1 r2 .
Por h.i. existen M1 = hQ1 , Σ1 , δ1 , q1 , {f1 }i y M2 = hQ2 , Σ2 , δ2 , q2 , {f2 }i,
tales que L (M1 ) = r1 y L (M2 ) = r2 respectivamente.
Entonces podemos construir el autómata
M = hQ1 ∪ Q2 , Σ1 ∪ Σ2 , δ, q1 , {f2 }i




  I   δ (q, a) = δ1 (q, a) para q ∈ Q1 − {f1 } y a ∈ Σ1 ∪ {λ}
  I   δ (f1 , λ) = {q2 }
  I   δ (q, a) = δ2 (q, a) para q ∈ Q2 − {f2 } y a ∈ Σ2 ∪ {λ}




                                        9 / 15
~~~~

## Página 10

[Ver página en el PDF](clase-er.pdf#page=10)

~~~~text
Caso r = r1∗ .
Por h.i. existe M1 = hQ1 , Σ1 , δ1 , q1 , {f1 }i , tal que L (M1 ) = r1
Entonces podemos construir el autómata
M = hQ1 ∪ {f0 , q0 } , Σ1 , δ, q0 , {f0 }i




  I   δ (q, a) = δ1 (q, a) para q ∈ Q1 − {f1 } y a ∈ Σ1 ∪ {λ}
  I   δ (q0 , λ) = δ (f1 , λ) = {q1 , f0 }.


                                         10 / 15
~~~~

## Página 11

[Ver página en el PDF](clase-er.pdf#page=11)

~~~~text
Caso r = r1+ .
Dado que r1+ = r1 r1∗ , queda demostrado por los casos anteriores.




                                   11 / 15
~~~~

## Página 12

[Ver página en el PDF](clase-er.pdf#page=12)

~~~~text
Indicar Verdadero o Falso, justificar




   1. r|s = s|r
   2. (r∗ )∗ = r∗
   3. ∅∗ = λ
   4. (r|s)∗ = r∗ |s∗
   5. (rs|r)∗ r = r(sr|r)∗




                             12 / 15
~~~~

## Página 13

[Ver página en el PDF](clase-er.pdf#page=13)

~~~~text
Teorema
Dado un AFD M = h{q1 , . . . , qn } , Σ, δ, q1 , F i existe una expresión
regular r tal que L(M ) = r.




                                     13 / 15
~~~~

## Página 14

[Ver página en el PDF](clase-er.pdf#page=14)

~~~~text
Demostración. Denotemos con Ri,j   k
                                      el conjunto de cadenas de Σ∗ que
llevan al autómata M desde el estado qi al estado qj pasando por
                                                   k
estados cuyo índice es, a lo sumo, k. Definamos Ri,j  en forma recursiva:

            k      k−1  k−1
                                  ∗    k−1    k−1
           Ri,j = Ri,k Rkk             Rk,j ∪ Ri,j para k ≥ 1

                    
            0           {a : δ (qi , a) = qj } , a ∈ Σ           si i 6= j
           Ri,j =
                        {a : δ (qi , a) = qj } ∪ {λ} , a ∈ Σ     si i = j
                                 0            0     0
Caso base: k = 0. Debemos dar rij  , tal que rij = Rij .
 0
Ri,j es el conjunto de cadenas de un solo caracter o λ.
               0
Por lo tanto, ri,j es:
  I   a1 | . . . | ap ,con a1 , . . . , ap símbolos de Σ, si δ (qi, as ) = qj para
      s = 1, . . . , p y qi 6= qj .
  I   a1 | . . . | ap | λ ,con a1 , . . . , ap símbolos de Σ, si δ (qi, as ) = qj para
      s = 1, . . . , p y además qi = qj .
  I   ∅, si no existe ningún ai que una qi y qj y qi 6= qj .
  I   λ, si no existe ningún ai que una qi y qj y además qi = qj .
                                         14 / 15
~~~~

## Página 15

[Ver página en el PDF](clase-er.pdf#page=15)

~~~~text
Caso inductivo. Por hipótesis inductiva, tenemos:
 k−1     k−1    k−1      k−1     k−1     k−1    k−1    k−1
rik  = Rik   , rkk  = Rkk    , rkj   = Rkj   y rij  = Rij  .
           k      k−1   k−1
                             ∗  k−1   k−1
Definimos rij = rik rkk         rkj | rij y verificamos que

                                k−1 ∗ k−1
                                                 
                   k       k−1                k−1
                                    
                  rij = rik    rkk    rkj | rij
                                k−1 ∗ k−1
                                          
                           k−1                   k−1
                                                    
                      = rik    rkk    rkj    ∪ rij
                          k−1
                               k−1 ∗  k−1       k−1
                                                        
                      = rik     rkk     rkj    ∪ rij
                          k−1   k−1 ∗ k−1       k−1
                                    
                      = Rik    Rkk    Rkj ∪ Rij
                         k
                      = Rij .

Entonces, como Q = {q1 , . . . qn } y q1 es el estado inicial de M ,
                    n               n
           L(M ) = R1j 1
                         ∪ . . . ∪ R1j m
                                         , con F = {qj1 , . . . , qjm }
                     n               n
                  = r1j 1
                          ∪ . . . ∪ r1j m
                     n               n
                  = r1j 1
                          | . . . | r1j m

                    n              n
Concluimos L(M ) = r1j1
                        | . . . | r1j m
                                        .
                                        15 / 15
~~~~
