# Alfabetos, relaciones y jerarquía de gramáticas — transcripción

[PDF original](clase-Gramaticas.pdf) · [Resumen](clase-Gramaticas.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase-Gramaticas.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

                                 Clase Teórica
                                   Gramáticas



                          Segundo Cuatrimestre 2024



Bibliografía
Capítulo 1, Formal Languages and theor relation to automata J. Hopcroft, J. Ullman,
Addison Wesley, 1969

Introduction to Automata Theory, Languages and Computation, J. Hopcroft, R.
Motwani, J. Ullman, Second Edition, Addison Wesley, 2001.


                                       1 / 41
~~~~

## Página 2

[Ver página en el PDF](clase-Gramaticas.pdf#page=2)

~~~~text
En esta clase




    I   Gramáticas
    I   Lenguaje generado por gramáticas
    I   jerarquía de Chomsky
    I   Cotas en el árbol de derivación




                                      2 / 41
~~~~

## Página 3

[Ver página en el PDF](clase-Gramaticas.pdf#page=3)

~~~~text
Alfabetos y Lenguaje



   Un alfabeto es un conjunto finito, no vacío, de símbolos.
   Consideramos la concatenación de símbolos.
   Una palabra sobre el alfabeto Σ es una secuencia finita de elementos
   (cero o más) de un alfabeto. Tamién las llamamos palabras o strings.
   palabra nula λ. No tiene símbolos.
   Ejemplos: Estas son algunas palabras sobre Σ = {a, j, r},
   a, j, aa, aj, ar, ja, jj, aaj, rja, raja, jarra, etc.




                                        3 / 41
~~~~

## Página 4

[Ver página en el PDF](clase-Gramaticas.pdf#page=4)

~~~~text
El conjunto de todas las plabras sobre un alfabeto




   Dado alfabeto Σ, la clausura de Kleene del alfabeto Σ, que denotamos
   Σ∗ se define así:
   Σ0 = {λ}
   Σ1 = Σ = {a : a ∈ Σ}
   Σ2 = ΣΣ = {ab : a ∈ Σ, b ∈ Σ}
   ... [
   Σ∗ =     Σi
        i≥0




                                    4 / 41
~~~~

## Página 5

[Ver página en el PDF](clase-Gramaticas.pdf#page=5)

~~~~text
El conjunto de todas las plabras sobre un alfabeto




   ¿Cuál es la cardinalidad del conjunto Σi ?
   El conjunto Σ tiene |Σ| elementos.
   Para cada i ≥ 0, Σi tiene |Σ|i palabras.
   El conjunto Σ∗ tiene una cantidad infinita numerable de palabras.




                                      5 / 41
~~~~

## Página 6

[Ver página en el PDF](clase-Gramaticas.pdf#page=6)

~~~~text
Clausura positiva




          [
   Σ+ =         Σi
          i≥1




                     6 / 41
~~~~

## Página 7

[Ver página en el PDF](clase-Gramaticas.pdf#page=7)

~~~~text
Hay tantas palabras como números naturales

   Teorema
   |Σ∗ | es igual al la cardinalidad de N.
   Un orden entre pares de elementos es una relación antisimétrica y
   transitiva.
   Definición (Orden longitud-lexicográfico en Σ∗ )
   Definimos el orden ≺⊂ Σ∗ × Σ∗ :
   Asumimos un orden lexicográfico entre los elementos del alfabeto.
   Lo extendemos a un lexicografico entre todas las palabras de la misma
   longitud.
   Las palabras de menor longitud son menores que las de mayor longitud.
   Por ejemplo para Σ = {a, b, c},
   λ ≺ a ≺ b ≺ c ≺ aa ≺ ab ≺ ac ≺ ba ≺ bb ≺ bc ldots.
   Demostración del Teorema.
   Definimos una biyección f : N → Σ∗ , f (i) = la i-ésima palabra en el
   orden ≺ longitud lexicografico sobre Σ∗ .
                                        7 / 41
~~~~

## Página 8

[Ver página en el PDF](clase-Gramaticas.pdf#page=8)

~~~~text
Lenguaje sobre un alfabeto




   Un lenguaje L sobre un alfabeto Σ es un conjunto de palabras sobre Σ.
   Es decir, L ⊆ Σ∗ .
   Ejemplos:
   ∅
   {λ} (notar que es distinto de ∅)
   {0, 01, 011, 0111, 01111, . . . . . .}, es un lenguaje sobre Σ = {0, 1}.




                                         8 / 41
~~~~

## Página 9

[Ver página en el PDF](clase-Gramaticas.pdf#page=9)

~~~~text
¿Cuántos lenguajes hay?




   Definición
   Si A es un conjunto, P(A) es el conjunto de todos los subconjuntos
   de A, P(A) = {B ⊆ A}.
   Si A es un conjunto finito P(A) = 2|A| .
   Ejemplo: A = {a, b, c} entonces |P(A)| = 23 ,
   P(A) = {∅, {a}, {b}, {c}, {a, b}, {a, c}, {b, c}, {a, b, c}}.
   Ejemplo: Σ∗ es el conjunto de todas las palabras sobre Σ, entonces
   |P(Σ∗ )| = 2N .




                                         9 / 41
~~~~

## Página 10

[Ver página en el PDF](clase-Gramaticas.pdf#page=10)

~~~~text
La cantidad de lenguajes es no numerable
   El conjunto de todos los lenguajes sobre alfabeto Σ es .
                               P(Σ∗ ) = {L ⊆ Σ∗ }

   Teorema
   |Σ∗ | < |P(Σ∗ )|.

   Demostración.
   Supongamos que P(Σ∗ ) es numerable y supongamos el orden longitud y
    lexicográfico en cada Li ,
    L1 : w1,1 , w1,2 , w1,3 , w1,4 , w1,5 . . .
    L2 : w2,1 , w2,2 , w2,3 , . . .
   L3 : w3,1 , w3,2 , w3,3 , . . .
   ..
    .
  Definamos L = {u1 , u2 , . . .} donde u1 < u2 < . . . y para todo i, wi,i < ui .
  Entonces L no es ninguno de los Li , para todo i, porque la i-ésima
  palabra en L en el orden < es ui , que es distinta a wi,i .
  Entonces |Σ∗ | < |P(Σ∗ )|.

                                       10 / 41
~~~~

## Página 11

[Ver página en el PDF](clase-Gramaticas.pdf#page=11)

~~~~text
Lenguaje formales y su tratamiento computacional




   ¿Todos los lenguajes se pueden reconocer/generar computacionalmente?

   ¿Cuál es la dificultad computacional ?




                                     11 / 41
~~~~

## Página 12

[Ver página en el PDF](clase-Gramaticas.pdf#page=12)

~~~~text
¿Qué es una computadora?

   Un autómata es un dispositivo que realiza pasos mecánicamente o
   electrónicamente, de manera autómatica.
   Vistos como modelos de cómputo, hay autómatas con distintas
   capacidades.
   autómatas finitos
   autómatas de pila
   máquinas de Turing
   maquinas probabilsíticas
   máquinas cuánticas
   y hay más
   A lo largo del curso definiremos los 3 primeros de la lista y mostraremos
   su capacidades.
   ¿Cuántos autómatas hay?
   Tan solo una cantidad numerable, ya que son definidos finitariamente.
   Se los puede ver a todos como programas


                                     12 / 41
~~~~

## Página 13

[Ver página en el PDF](clase-Gramaticas.pdf#page=13)

~~~~text
¿Todos los lenguajes se tratan computacionalmente?




   No todos. Solamente una cantidad numerable.
   Hay una cantidad no numerable de lenguajes (|P(Σ∗ |) y hay tan solo una
   cantidad numerable de procedimientos computacionales.
   Los estudaremos según la jerarquía de Chomsky, que se corresponde con
   una jerarquía de los autómatas capaces de reconocerlos.




                                    13 / 41
~~~~

## Página 14

[Ver página en el PDF](clase-Gramaticas.pdf#page=14)

~~~~text
Relaciones
   Dados los conjuntos A y B, se llama relación de A en B a cualquier
   subconjunto de A × B.
   Una relación R ⊆ A × A es reflexiva cuando

                               ∀a ∈ A, (a, a) ∈ R.

   Ejemplo: "≤"sobre N.
   Una relación R ⊆ A × A es simétrica cuando
                                                           
                ∀a, b ∈ A, Si (a, b) ∈ R entonces (b, a) ∈ R .

   Ejemplo: "6="sobre N.
   Una relación R ⊆ A × A es transitiva cuando
                                                                  
       ∀a, b, c ∈ A, Si (a, b) ∈ R ∧ (b, c) ∈ R entonces (a, c) ∈ R .

   Ejemplo: "a paralela a b", en el conjunto de rectas del plano.
   Una relación es de equivalencia, cuando es reflexiva, simétrica y transitiva.
                                       14 / 41
~~~~

## Página 15

[Ver página en el PDF](clase-Gramaticas.pdf#page=15)

~~~~text
Composición de relaciones


   Sean A, B y C tres conjuntos, y sean R y G dos relaciones tales que
   R ⊆ A × B y G ⊆ B × C.
   La relación de composición: G ◦ R ⊆ A × C se define como

         G ◦ R = {(a, c) , a ∈ A, c ∈ C : ∃b ∈ B tal que aRb ∧ bGc} .

   Una relación R definida sobre A es de identidad (idA ) si se cumple que

                     ∀a, b ∈ A, a idA b si y solo si a = b.

   La relación de identidad es el elemento neutro de la composición. Dada
   una relación R ⊆ A × B es cierto que

                              idB ◦ R = idA ◦ R




                                     15 / 41
~~~~

## Página 16

[Ver página en el PDF](clase-Gramaticas.pdf#page=16)

~~~~text
Relación potencia




   Dada una relación R ⊆ A × A, y dado n se define la potencia
   Rn ⊆ A × A como
                            
                              idA         si n = 0
                       Rn =
                              R ◦ Rn−1 si no

   con R = R1 .
   Notar que Rn es un conjunto de pares, cualquiera sea el valor de n.




                                     16 / 41
~~~~

## Página 17

[Ver página en el PDF](clase-Gramaticas.pdf#page=17)

~~~~text
Clausura transitiva


   Dada una relación R ⊆ A × A se define clausura transitiva R+ ,
                                       ∞
                                       [
                                R+ =          Rk .
                                       k=1



   Proposición
    1. R ⊆ R+
    2. R+ es transitiva
    3. Si S ⊆ A × A, R ⊆ S y S es transitiva entonces R+ ⊆ S.

   Entonces, R+ es la relación transitiva más pequeña que contiene a R.




                                    17 / 41
~~~~

## Página 18

[Ver página en el PDF](clase-Gramaticas.pdf#page=18)

~~~~text
Demostración de la proposición


   Queremos ver que si aR+ b y bR+ c enonces aR+ c.
   Si aR+ b, entonces existe una secuencia de elementos d1 , . . . , dn tal que
   d1 Rd2 , . . . , dn−1 Rdn , donde d1 = a y dn = b. Por lo tanto, aRn b.
   Análogamente, como bR+ c entonces existe una secuencia de elementos
   e1 , . . . , em tal que e1 Re2 , . . . , em−1 Rem , donde e1 = b y em = c.
   Por lo tanto bRm c. Concluimos que aRn+m c y esto implica aR+ c.
   Ahora demostremos que si R ⊆ S y S es transitiva entonces R+ ⊆ S.
   Supongamos aR+ b. Entonces, existe una secuencia de elementos
   c1 , . . . , cn tal que c1 Rc2 , . . . , cn−1 Rcn , donde c1 = a y cn = b.
   Como R ⊆ S tenemos que c1 Sc2 , . . . , cn−1 Scn , y como S es transitiva
   entonces, la aplicación repetida de la transitividad nos lleva a que c1 Scn ,
   o sea aSb.
   2



                                       18 / 41
~~~~

## Página 19

[Ver página en el PDF](clase-Gramaticas.pdf#page=19)

~~~~text
Clausura transitiva reflexiva: R∗




                                       ∞
                                       [
                      R∗ = R+ ∪ id=          Ri .
                                       i=0




                             19 / 41
~~~~

## Página 20

[Ver página en el PDF](clase-Gramaticas.pdf#page=20)

~~~~text
La jerarquía de Chomsky (Noam Chomsky en 1956).




   Es una clasificación jerárquica de tipos de gramáticas formales que
   generan lenguajes formales.




                                     20 / 41
~~~~

## Página 21

[Ver página en el PDF](clase-Gramaticas.pdf#page=21)

~~~~text
Noam Chomsky




               21 / 41
~~~~

## Página 22

[Ver página en el PDF](clase-Gramaticas.pdf#page=22)

~~~~text
22 / 41
~~~~

## Página 23

[Ver página en el PDF](clase-Gramaticas.pdf#page=23)

~~~~text
La jerarquía de Chomsky

               0 Recursivamente enumerable


                1 Sensitivo contexto

                2 Libre de contexto


                3 Regular




                                23 / 41
~~~~

## Página 24

[Ver página en el PDF](clase-Gramaticas.pdf#page=24)

~~~~text
Gramáticas


   Definición
   Una gramática es una 4-upla G = hVN , VT , P, Si donde
     I   VN es un conjunto de símbolos llamados no-terminales
     I   VT es un conjunto de símbolos terminales
         (tal como lo era Σ en los ejemplos anteriores)
     I   P es el conjunto de ”producciones”, que es un conjunto finito de
                                ∗               ∗             ∗
                     (VN ∪ VT ) VN (VN ∪ VT ) × (VN ∪ VT ) ,

         estas producciones son entonces pares ordenados (α, β), que
         usualmente son notados como α → β.
     I   S ∈ VN es el símbolo distinguido de VN .




                                      24 / 41
~~~~

## Página 25

[Ver página en el PDF](clase-Gramaticas.pdf#page=25)

~~~~text
Ejemplo




   Sea G = hVN , VT , P, Si la gramática libre de contexto tal que
   VN = {S}, VT = {+, ∗, a, (, )}, y P tiene las producciones
                       S → S + S,
                       S → S ∗ S,
                       S → (S) ,
                       S→a




                                      25 / 41
~~~~

## Página 26

[Ver página en el PDF](clase-Gramaticas.pdf#page=26)

~~~~text
Lenguaje generado por una gramática




   Definición (Lenguaje generado de una gramática G)
   Dada una gramática G = (VN , VT , P, S),
                                                +
                          L(G) = {w ∈ VT∗ : S ⇒ w}
                                                G

          +
   donde ⇒ es derivación en uno o más pasos, que se obtiene de la clausura
          G
   transitiva de la derivación directa ⇒. Damos a continuación la definición.
                                     G




                                     26 / 41
~~~~

## Página 27

[Ver página en el PDF](clase-Gramaticas.pdf#page=27)

~~~~text
Ejemplo

   Sea G = hVN , VT , P, Si la gramática libre de contexto tal que
   VN = {S},
   VT = {+, ∗, a, (, )}, y
   P tiene las producciones
                         S → S + S,
                         S → S ∗ S,
                         S → (S) ,
                         S→a
     +
   S ⇒ (a), porque S ⇒ (S) ⇒ (a)

   Si elegimos el no-terminal más a la izquierda,
      +
   S ⇒ (a + a) porque
   S ⇒ (S) ⇒ (S + S) ⇒ (a + S) ⇒ (a + a).
     +
   S ⇒ (a + a) también si elegimos el no terminal más a la derecha,
   S ⇒ (S) ⇒ (S + S) ⇒ (S + a) ⇒ (a + a).

                                      27 / 41
~~~~

## Página 28

[Ver página en el PDF](clase-Gramaticas.pdf#page=28)

~~~~text
Definición (Forma sentencial de una gramática)
Sea G = hVN , VT , P, Si.
  I   S es una forma sentencial de G.
  I   Si αβγ es una forma sentencial de G, y (β → δ) ∈ P ,
      entonces αδγ es también una forma sentencial de G.
Las formas sentenciales están pertenecen a (VN ∪ VT )∗ .

Definición (Derivación directa ⇒)
                                     G
                     ∗
Si αβγ ∈ (VN ∪ VT ) y (β → δ) ∈ P entonces αβγ deriva directamente
en G αδγ. Lo escribimos así:

                              αβγ ⇒ αδγ.
                                     G

                                             ∗
Entonces, ⇒ es una relación sobre (VN ∪ VT ) , es decir,
           G

                                     ∗            ∗
                     ⇒⊆ (VN ∪ VT ) × (VN ∪ VT ) .
                     G


Podemos componer la relación ⇒ consigo misma, 0 o más veces...
                               G
                                   28 / 41
~~~~

## Página 29

[Ver página en el PDF](clase-Gramaticas.pdf#page=29)

~~~~text
Clausura de Kleene de la relación de derivación ⇒
                                                                    G




                            0
                         ⇒  = id(VN ∪VT )∗
                         G
                         k      k−1
              Si k > 0, ⇒   = ⇒          ◦⇒
                         G             G                G
                            +       ∞
                                      [           k
                         ⇒        =           ⇒
                         G                    G
                                      k=1
                            ∗              +
                         ⇒        =       ⇒        ∪ id(VN ∪VT )∗
                         G                G




                                  29 / 41
~~~~

## Página 30

[Ver página en el PDF](clase-Gramaticas.pdf#page=30)

~~~~text
Según como se elige el símbolo no terminal a tratar,
Derivación más a la izquierda ⇒
                              L
Derivación más a la derecha ⇒
                             R
                                                                   i    i
Paar hacer i pasos de una derivación escribimos, respectivamente, ⇒, ⇒.
                                                                  L     R
                                                          +   +
Y por último tenemos las respectivas clausuras transitivas ⇒, ⇒ y las
                                                          L   R
                                  ∗      ∗
respectivas clausutras de Kleene ⇒, ⇒
                                  L      R




                                      30 / 41
~~~~

## Página 31

[Ver página en el PDF](clase-Gramaticas.pdf#page=31)

~~~~text
La jerarquía de Chomsky

   Gramáticas de tipo 0 (gramáticas sin restricciones)
   α → β,
   Gramáticas de tipo 1 (gramáticas sensibles al contexto)
   α → β, con |α| ≤ |β|
   Gramáticas de tipo 2 (gramáticas libres de contexto)
   A → γ con A ∈ VN .
   Gramáticas de tipo 3 (gramáticas regulares).
   A → a, A → aB , A → λ con A, B ∈ VN , a ∈ VT .

   La jerarquía de gramáticas da origen a la jerarquía de los lenguajes:
                       recursivamente enumerables,
                       sensitivos al contexto,
                       libres de contexto y
                       regulares.


                                      31 / 41
~~~~

## Página 32

[Ver página en el PDF](clase-Gramaticas.pdf#page=32)

~~~~text
Árbol de derivación gramáticas libres de contexto (y regulares)



    Asumamos una gramática G = (VN , VT , P, S).

    Definición (Árbol de derivación)
    Un árbol de derivación es una representación gráfica de una derivación.
    Las etiquetas de las hojas están en VT ∪ {λ}.
    Las etiquetas de los nodos internos están en VN . Las etiquetas de sus
    hijos son los símbolos del cuerpo de una producción (lado derecho).
    Un nodo tiene etiqueta A y tiene n descendientes etiquetados X1 , X2 ,
    . . . Xn , exactamente cuando hay una derivación que usa una producción
    A → X1 X2 . . . Xn .




                                      32 / 41
~~~~

## Página 33

[Ver página en el PDF](clase-Gramaticas.pdf#page=33)

~~~~text
Ejemplo árbol de derivación y derivación más a la izquierda


                                                  S



             S                           (        S        )



     (       S      )                    S        +       S



             a                           a                 a
    S ⇒ (S) ⇒ (a)       S ⇒ (S) ⇒ (S + S) ⇒ (a + S) ⇒ (a + a)
         L   L            L       L          L        L




                              33 / 41
~~~~

## Página 34

[Ver página en el PDF](clase-Gramaticas.pdf#page=34)

~~~~text
C → CP |P
P → (C)|()
S → aSb|λ
S→A
A → aAa
A → bAb
A→c
S → aS|bS|λ
S → λ|aA
A → a|aB
B → aA
S → λ|Ca
C → a|Da
D → Ca



              34 / 41
~~~~

## Página 35

[Ver página en el PDF](clase-Gramaticas.pdf#page=35)

~~~~text
Lema crucial




   Considlares las gramáticas regulares en su forma lineal a derecha,
   A → aB|a|λ.

   Lema (Lema 4.1 Aho-Ullman vol. 1)
                                                                 i
   Sea G = (N, T, P, S) regular, no recursiva a izquierda. Si A ⇒ wB
                                                                L
   entonces i = |w|.




                                     35 / 41
~~~~

## Página 36

[Ver página en el PDF](clase-Gramaticas.pdf#page=36)

~~~~text
Demostración del Lema
   Consideremos el arbol de derivación de w = a1 . . . an
   Si cortamos el arbol en altura i, para i ≥ 1 obtenemos un subarbol con i hojas,
   a1 . . . ai , y el único nodo que no es una hoja tiene como etiqueta un símbolo de
   VN . Por la forma de las producciones, cada derivación pone un símbolo
   terminal. En n derivaciones se producen los n símbolos termninales y el no
   terminal a la derecha. 2
   S → λ|aA        A → a|aB,         B → aA
                                      S


                                 a         A


                                      a             B


                                           a            A


                                                        a
                                          36 / 41
~~~~

## Página 37

[Ver página en el PDF](clase-Gramaticas.pdf#page=37)

~~~~text
Lema crucial




   Una gramática libre de contexto no es recursiva a izquierda si no tiene
                  +
   derivaciones A ⇒ Aα, para α ∈ (VN ∪ VT )∗ .
                  L

   Lema (Lema 4.1 Aho-Ullman vol. 1)
   Sea G = (N, T, P, S) libre de contexto, no recursiva a izquierda. Existe
                                 i
   una constante c tal que si A ⇒ wBα entonces i ≤ c|w|+2 .
                                L




                                     37 / 41
~~~~

## Página 38

[Ver página en el PDF](clase-Gramaticas.pdf#page=38)

~~~~text
Demostración del Lema
   Llamemos k = |VN |. Consideremos el ábol de la derivación más a la izquierda
          i
   para A ⇒ wBα.
           L




                                                          i
   Sea n0 el nodo con etiqueta B en la derivación A ⇒ wBα. Por ser la derivación
                                                          L
   más a la izquierda, todos los caminos a la derecha del camino desde la raíz a
   n0 son más cortos, o del mismo largo. Sea A = X0 _ X1 _ X(n+2)k = B. el
   camino desde la raíz a n0 , Separemoslos en (n + 2) segmentos de k + 1 nodos,

   A = X0 _ . . . _ Xk ,     Xk _ . . . _ X2k , . . . ,   X(n+1)k _ . . . _ X(n+2)k = B.

   notar que se repite el final de uno con el principio del siguiente.

                                           38 / 41
~~~~

## Página 39

[Ver página en el PDF](clase-Gramaticas.pdf#page=39)

~~~~text
Cosideremos los (n + 2) subarboles de derivación (con β apropiados)
        k               k                        k
A = X0 ⇒β1 Xk , Xk ⇒β2 X2k ,       . . . , X(n+1)k ⇒β(n+2)k X(n+2)k .
        L               L                        L

Es imposible que cada uno produzca uno o más símbolos de wB, porque
|wB| = n + 1. Al menos uno no produce ningun símbolo de wB,
               Xjk ⇒βjk+1 Xjk+1 ⇒ . . . ⇒β(j+1)k X(j+1)k
                    L              L         L
y deriva solamente λ. Cada uno de Xjk , βjk+1 Xjk+1 , .., β(j+1)k X(j+1)k
empiezan con un símbolo de VN , son en total k + 1, Necesariamente hay
dos que empiezan con el mismo símbolo. Pero esto contradice que la
gramática no es recursiva a izquierda. Entonces nuestra suposición de
que el camino de la raíz a n0 tiene (n + 2) segmentos de (k + 1) nodos
es imposible. Concluimos que su longitud es menor que (n + 2)k.
Sea ` el máximo número de símbolos en la parte derecha de una
producción de la gramática. La cantidad de nodos del árbol de derivación
                                       i
es a lo sumo `k(n+2) . Por lo tanto, A ⇒ wBα con i ≤ `k(n+2) .
                                         L
Para finalizar la demostración basta tomar c = `k .



                                   39 / 41
~~~~

## Página 40

[Ver página en el PDF](clase-Gramaticas.pdf#page=40)

~~~~text
Lenguajes formales y complejidad computacional
   Hay lenguajes que se aceptan/generan en tiempo lineal en el tamaño de
   la entrada (esta es la mínima complejidad posible cuando hay que leer la
   entrada). Estos son los lenguajes regulares y algunos lenguajes libres de
   contexto.
   El la aceptación/generación de los demás lenguajes libres de contexto usa
   tiempo polinomial en el tamaño de la entrada.
   Y para lenguajes arbitrarios no hay cota en la complejidad computacional
   de analizarlos.
   Recordemos las inclusiones conocidas de teoría de complejidad.
   L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE = NPSPACE ⊆ EXPTIME ⊆ EXPSPACE
    L:          espacio logaritimico en máquina Turing determinística
    NL:         espacio logaritmico en máquina Turing no determinística
    P:          tiempo polinomial en máquina Turing determinística
    NP:         tiempo polinomial en una máquina Turing no determinística
    PSPACE:     espacio polinomial en máquina Turing determinística

   Teorema de Savitch’s muestra que PSPACE = NPSPACE
                                     40 / 41
~~~~

## Página 41

[Ver página en el PDF](clase-Gramaticas.pdf#page=41)

~~~~text
Jeraquía de Lenguajes Formales y su complejidad de aceptación/generación

                                                          Complejdad
                       Máquina Turing                     Verde: lineal
                 (Recursivamente enumerable)
                 Autómata linealmente acotado
                                                          Amarillo: cúbica
                     (Sensitivo contexto)                 Naranja: PSPACE
                      Autómata de Pila                    Rojo: PSPACE
                     (Libre de contexto)
                Automata de Pila deterministico
                            (LR)


                       Automata Finito
                          (Regular)




                                         41 / 41
~~~~
