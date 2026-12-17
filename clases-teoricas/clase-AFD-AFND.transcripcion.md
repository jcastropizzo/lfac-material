# Autómatas finitos y gramáticas regulares — transcripción

[PDF original](clase-AFD-AFND.pdf) · [Resumen](clase-AFD-AFND.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase-AFD-AFND.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

                              Clase Teórica
                 Autómatas Finitos y Gramáticas Regulares



                          Segundo cuatrimestre 2024



Bibliografía
Capítulo 2, Introduction to Automata Theory, Languages and Computation,
J. Hopcroft, R. Motwani, J. Ullman, Second Edition, Addison Wesley, 2001.




                                       1 / 21
~~~~

## Página 2

[Ver página en el PDF](clase-AFD-AFND.pdf#page=2)

~~~~text
En esta clase



    I   Definición de autómata finito determinístico (AFD)
    I   Definición de autómata finito no-determinístico (AFND)
    I Teorema: Para todo AFND hay un AFD que reconoce el mismo
      lenguaje.
    I Teorema: Para cada gramática regular hay un AFND que acepta el
      lenguaje generado por la gramática,
    I   Teorema: Para cada AFD hay una gramática que genera el mismo
        lenguaje que el acpetado por el AFD.




                                     2 / 21
~~~~

## Página 3

[Ver página en el PDF](clase-AFD-AFND.pdf#page=3)

~~~~text
Definición (autómata finito determinístico (AFD))
Es una 5-upla hQ, Σ, δ, q0 , F i donde
  I   Q es un conjunto finito de estados
  I   Σ el alfabeto de entrada
  I   δ : Q × Σ → Q es la función de transición
  I   q0 ∈ Q es el estado inicial
  I   F ⊆ Q es el conjunto de estados finales




                                    3 / 21
~~~~

## Página 4

[Ver página en el PDF](clase-AFD-AFND.pdf#page=4)

~~~~text
Definición (función de transición generalizada δb)
Definimos δb : Q × Σ∗ → Q,
 I δ b (q, λ) = q
                               
 I δ b (q, xa) = δ δb (q, x) , a , con x ∈ Σ∗ y a ∈ Σ.
                                    
Notar que δb (q, a) = δ δb (q, λ) , a = δ (q, a).
Muchas veces usaremos símbolo δ para ambas funciones.

Definición (lenguaje aceptado por un AFD)
El lenguaje aceptado por un AFD M = hQ, Σ, δ, q0 , F i, al que denotamos
L (M ), es el conjunto de cadenas de Σ∗ aceptadas por M ,
                            n                       o
                   L (M ) = x ∈ Σ∗ : δb (q0 , x) ∈ F .


Veremos a los autómatas finitos como funciones tales que para cada
cadena dan un valor booleano: aceptación o no aceptación,

                             M : Σ∗ → {0, 1}
                                    4 / 21
~~~~

## Página 5

[Ver página en el PDF](clase-AFD-AFND.pdf#page=5)

~~~~text
Autómata finito no determinístico

   Definición (autómata finito no determinístico (AFND))
   Es una 5-upla hQ, Σ, δ, q0 , F i donde
     I   Q es un conjunto finito de estados
     I   Σ el alfabeto de entrada
     I   δ : Q × Σ → P (Q)
     I   q0 ∈ Q es el estado inicial
     I   F ⊆ Q es el conjunto de estados finales

   Definición (función de transición generalizada δb)
   Definimos δb : Q × Σ∗ → P (Q),
     I δb (q, λ) = {q}
                    n                                    o
     I δb (q, xa) = p ∈ Q : ∃r ∈ δb (q, x) y p ∈ δ (r, a) ,
       con x ∈ Σ∗ y a ∈ Σ.

                                       5 / 21
~~~~

## Página 6

[Ver página en el PDF](clase-AFD-AFND.pdf#page=6)

~~~~text
Notar que
                        n                                     o
            δb (q, λa) = p ∈ Q : ∃r ∈ δb (q, λ) y p ∈ δ (r, a)
                     = {p ∈ Q : ∃r ∈ {q} y p ∈ δ (r, a)}
                     = {p ∈ Q : p ∈ δ (q, a)}
                     = δ (q, a) .

Muchas veces utilizaremos el símbolo δ para ambas funciones.

Definición (lenguaje aceptado por un AFND)
El lenguaje aceptado por AFND M = hQ, Σ, δ, q0 , F i, al que denotamos
L (M ), es el conjunto de cadenas de Σ∗ aceptadas por M ,
                           n                           o
                 L (M ) = x ∈ Σ∗ : δb (q0 , x) ∩ F 6= φ .




                                    6 / 21
~~~~

## Página 7

[Ver página en el PDF](clase-AFD-AFND.pdf#page=7)

~~~~text
Podemos extender la función de transición aún más, haciendo que mapee
conjuntos de estados y cadenas en conjuntos de estados.

Definición (función de transición de conjuntos de estados)
Función de transición δ : P (Q) × Σ∗ → P (Q) dada por
                                     [
                          δ (P, x) =   δ (q, x) .
                                    q∈P


Es trivial ver que, para todo AFD existe un AFND equivalente.
Lo que no es tan obvio es que lo recíproco también es cierto:
para cada AFND existe un AFD equivalente.




                                   7 / 21
~~~~

## Página 8

[Ver página en el PDF](clase-AFD-AFND.pdf#page=8)

~~~~text
Teorema (Equivalencia entre AFND y AFD (Rabin & Scott, 1959))
Dado un AFND M = hQ, Σ, δ, q0 , F i, existe un AFD
M 0 = hQ0 , Σ, δ 0 , q00 , F 0 i tal que L (M ) = L (M 0 ).




                                       8 / 21
~~~~

## Página 9

[Ver página en el PDF](clase-AFD-AFND.pdf#page=9)

~~~~text
Demostración del teorema




   Construimos un AFD M 0 = hQ0 , Σ, δ 0 , q00 , F 0 i
   Q0 = {[q1 , . . . , qi ] , q1 , . . . , qi ∈ Q} (son los elementos de P (Q))
   F 0 = {[q1 , . . . , qi ] ∈ Q0 : {q1 , . . . , qi } ∩ F 6= φ}
   q00 = [q0 ]

   δ 0 ([q1 , . . . , qj ] , a) = [p1 , . . . , pi ] si y solo si δ ({q1 , . . . , qj } , a) = {p1 , . . . , pi } .




                                                    9 / 21
~~~~

## Página 10

[Ver página en el PDF](clase-AFD-AFND.pdf#page=10)

~~~~text
Demostremos que para toda cadena x ∈ Σ∗ ,
δ 0 (q00 , x) = [q1 , . . . , qi ] si y solo si δ (q0 , x) = {q1 , . . . , qi } .
Demostración por inducción en la longitud de la cadena.
Escribimos |x| para la longitud de la cadena x.
Caso Base: |x| = 0, o sea x = λ.
Por definición de δ,
                  b

                         δ 0 (q00 , λ) = [q0 ] y δ (q0 , λ) = {q0 } ,

por lo que δ 0 (q00 , λ) = [q0 ] si y solo si δ (q0 , λ) = {q0 }.




                                               10 / 21
~~~~

## Página 11

[Ver página en el PDF](clase-AFD-AFND.pdf#page=11)

~~~~text
Caso inductivo: suponemos que vale para x tal que |x| = n, es decir
suponemos δ 0 (q00 , x) = [p1 , . . . , pk ] si y solo si δ (q0 , x) = {p1 , . . . , pk }.
Veamos que vale para xa, con a ∈ Σ.

                 δ 0 (q00 , xa) = δ 0 (δ 0 (q00 , x) , a) = [r1 , . . . , ri ]
  si y solo si
                 ( por definición de δ 0 en AFD M 0 )
                 ∃ [p1 , . . . , pk ] ,
                 δ 0 (q00 , x) = [p1 , . . . , pk ] y δ 0 ([p1 , . . . , pk ] , a) = [r1 , . . . , ri ]
  si y solo si
                 (por HI y y por definición de δ en AFND M )
                 ∃ {p1 , . . . , pk } ,
                 δ (q0 , x) = {p1 , . . . , pk } ∧ δ ({p1 , . . . , pk } , a) = {r1 , . . . , ri }
  si y solo si
                 por def δ en AFND M ,
                 δ(q0 , xa) = δ(δ(q0 , x), a) = {r1 , . . . , ri }

Concluimos,
δ 0 (q00 , xa) = [r1 , . . . , ri ] si y solo si δ (q0 , xa) = {r1 , . . . , ri } .
                                                 11 / 21
~~~~

## Página 12

[Ver página en el PDF](clase-AFD-AFND.pdf#page=12)

~~~~text
Nos queda probar que L (M ) = L (M 0 ) .


                       x ∈ L (M )
        si y solo si
                       δ (q0 , x) = {q1 , . . . , qi } ∧ {q1 , . . . , qi } ∩ F 6= φ
        si y solo si
                       δ 0 (q00 , x) = [q1 , . . . , qi ] ∧ [q1 , . . . , qi ] ∈ F 0
        si y solo si
                       x ∈ L (M 0 ) .

2




                                             12 / 21
~~~~

## Página 13

[Ver página en el PDF](clase-AFD-AFND.pdf#page=13)

~~~~text
Recordemos que una gramática G = hVN , VT , P, Si es regular si todas las
producciones son de la forma A → λ , o A → a o A → aB

Teorema
Dada una gramática regular G = hVN , VT , P, Si existe un AFND
M = hQ, Σ, δ, q0 , F i tal que L(G) = L(M ).




                                  13 / 21
~~~~

## Página 14

[Ver página en el PDF](clase-AFD-AFND.pdf#page=14)

~~~~text
Demostración del teorema



   Definamos M de la siguiente manera:
    I   Q = VN ∪ {qf }, para mayor claridad, llamaremos qA al estado
        correspondiente al no terminal A
    I   Σ = VT
    I   q0 = qS
    I   qB ∈ δ (qA , a) ⇔ A → aB ∈ P
    I   qf ∈ δ (qA , a) ⇔ A → a ∈ P
    I   qA ∈ F ⇔ A → λ ∈ P
    I   qf ∈ F .




                                      14 / 21
~~~~

## Página 15

[Ver página en el PDF](clase-AFD-AFND.pdf#page=15)

~~~~text
Lema
                         ∗
Para todo w ∈ VT∗ , Si A ⇒ wB entonces qB ∈ δ (qA , w).

Demostración del Lema.
Por inducción en la longitud de w.
                                          ∗
Caso base |w| = 0, es decir w = λ. Como A ⇒ A y qA ∈ δ (qA , λ),
                             ∗
                       A ⇒ A ⇔ qA ∈ δ (qA , λ) .

Caso |w| = n + 1, n ≥ 0, es decir, w = αa con α = n. Asumamos h.i.
para longitud n, es decir, vale para α.

   ∗                               ∗
A ⇒ αaB           ⇔ ∃C ∈ VN , A ⇒ αC ∧ C → aB ∈ P
                  ⇔ ∃qC ∈ Q, qC ∈ δ (qA , α) ∧ qB ∈ δ (qC , a) por h.i.
                  ⇔ qB ∈ δ (δ (qA , α) , a)
                  ⇔ qB ∈ δ (qA , αa)



                                  15 / 21
~~~~

## Página 16

[Ver página en el PDF](clase-AFD-AFND.pdf#page=16)

~~~~text
Continuación de la demostración del Teorema

                  ∗
   wa ∈ L (G) ⇔S ⇒ wa
                                            
                             ∗
              ⇔ ∃A ∈ VN , S ⇒ wA ∧ A → a ∈ P ∨
                                              
                             ∗
                 ∃B ∈ VN , S ⇒ waB ∧ B → λ ∈ P (únicas dos formas)
             ⇔ (∃qA ∈ Q, qA ∈ δ (qS , w) ∧ qf ∈ δ (qA , a)) ∨
               (∃qB ∈ Q, qB ∈ δ (qS , wa) ∧ qB ∈ F ) (por el Lema)
             ⇔ qf ∈ δ (qS , wa) ∨ (∃qB ∈ Q, qB ∈ δ (qS , wa) ∧ qB ∈ F )
             ⇔ wa ∈ L (M ) .
                  ∗
    λ ∈ L (G) ⇔S ⇒ λ
             ⇔S → λ ∈ P
             ⇔qS ∈ F
             ⇔λ ∈ L (M ) .

   2
                                   16 / 21
~~~~

## Página 17

[Ver página en el PDF](clase-AFD-AFND.pdf#page=17)

~~~~text
Teorema
Dado un AFD M = hQ, Σ, δ, q0 , F i existe una gramática regular
G = hVn , VT , P, Si tal que L(G) = L(M ).




                                 17 / 21
~~~~

## Página 18

[Ver página en el PDF](clase-AFD-AFND.pdf#page=18)

~~~~text
Demostración del Teorema




   Definimos gramática G = (VN , VT , P, S), donde VN = Q y llamaremos Ap al
   no terminal correspondiente a p ∈ Q; S = Aq0 ; VT = Σ y el conjunto P es:

                       Ap → aAq ∈ P ⇔ δ (p, a) = q
                          Ap → a ∈ P ⇔ δ (p, a) = q ∈ F
                           S → λ ∈ P ⇔ q0 ∈ F




                                      18 / 21
~~~~

## Página 19

[Ver página en el PDF](clase-AFD-AFND.pdf#page=19)

~~~~text
Lema
                            ∗
δ (p, w) = q si y solo si Ap ⇒ wAq .

Demostración del Lema.
Por inducción en la longitud de w.
                                                ∗
Para w = λ, es cierto que δ (p, λ) = p y que Ap ⇒ Ap , por lo tanto
                   ∗
δ (p, λ) = p ⇔ Ap ⇒ Ap .
Asumamos h.i. vale para α de longitud n, con n ≥ 0, y veamos que vale
para para w = αa.

       δ (p, αa) = q ⇔ ∃r ∈ Q, δ (p, α) = r ∧ δ (r, a) = q
                                 ∗
                    ⇔ ∃Ar , Ap ⇒ αAr ∧ Ar → aAq ∈ P por h.i.
                            ∗
                    ⇔ Ap ⇒ αaAq .




                                     19 / 21
~~~~

## Página 20

[Ver página en el PDF](clase-AFD-AFND.pdf#page=20)

~~~~text
Continuación de la demostración del Teorema

                                                ∗
   Asumamos Lema: δ (p, w) = q si y solo si Ap ⇒ wAq .

             wa ∈ L (M ) ⇔δ (q0 , wa) ∈ F
                         ⇔∃p ∈ Q, δ (q0 , w) = p ∧ δ (p, a) ∈ F
                                          ∗
                         ⇔∃Ap , Aq0 ⇒ wAp ∧ Ap → a ∈ P
                                  ∗
                         ⇔Aq0 ⇒ wa
                         ⇔wa ∈ L (G)
               λ ∈ L (M ) ⇔ q0 ∈ F
                         ⇔S → λ ∈ P
                              ∗
                         ⇔S ⇒ λ
                         ⇔λ ∈ L (G) .

   2


                                      20 / 21
~~~~

## Página 21

[Ver página en el PDF](clase-AFD-AFND.pdf#page=21)

~~~~text
Ejercicios



 1. Dado un AFD M = hQ, Σ, δ, q0 , F i, y sea a in símbolo de Σ. Construir otro
     AFD M 0 que acepte el lenguaje L = {ax ∈ Σ∗ : x ∈ L(M )}.
 2. Indicar Verdadero o Falso y justificar
     Si M = hQ, Σ, δ, q0 , F i es un AFD entonces reconoce al menos |Q| palabras
     distintas, es decir #L(M ) ≥ |Q|.
    Si M = hQ, Σ, δ, q0 , F i es AFND entonces todas las palabras de L(M ) tienen
    longitud menor or igual que |Q|2 .
 3. ¿Cuántos AFD hay con |Q| = 2 y |Σ| = 3?
 4. ¿qué pasa si revierto todas las flechas de un AFD ?
 5. ¿qué pasa si invierto estados finales con no finales de un AFND?
~~~~
