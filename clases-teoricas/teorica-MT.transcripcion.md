# Máquinas de Turing y lenguajes c.e. — transcripción

[PDF original](teorica-MT.pdf) · [Resumen](teorica-MT.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](teorica-MT.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

                            Clase Teórica
  Máquinas de Turing, funciones parcialmente computables, conjuntos
                   computablemente enumerables



                         Segundo Cuatrimestre 2024


Bibliografía
Introduction to Automata Theory, Languages and Computation, J. Hopcroft, J.
Ullman, First Edition, Addison Wesley, 1979. Capitulo 7, Turing Machines

Formal Languages and their relation to automata J. Hopcroft, J. Ullman, Addison
Wesley, 1969 Teorema 7.3 y 7.4 (paginas 111-112)


                                       1 / 59
~~~~

## Página 2

[Ver página en el PDF](teorica-MT.pdf#page=2)

~~~~text
Orígenes
  Principios 1900, preocupación por fundamentos de la matemática (Hilbert)
  Completitud de la aritmética
     I se buscaba un sistema axiomático que capturara todas las verdades
        de la aritmética
     I Gödel (1931): cualquier sistema axiomático suficientemente
        poderoso es incompleto o inconsistente
  El problema de la decisión (Entscheidungsproblem)
     I se buscaba un procedimiento efectivo para decidir si cualquier
        fórmula de primer orden era válida o no
     I Turing (1936): no existe tal procedimiento efectivo




             David Hilbert        Kurt Gödel         Alan Turing
                                    2 / 59
~~~~

## Página 3

[Ver página en el PDF](teorica-MT.pdf#page=3)

~~~~text
Definición de máquina de Turing

   Una máquina de Turing es una tupla M = (Q, Σ, δ, q0 , qf ) donde
   Q (finito) es el conjunto de estados
   Σ es conjunto finito símbolos de la cinta, finito, B ∈ Σ
   q0 ∈ Q es el estado inicial
   qf ∈ Q es el estado final
   δ ⊆ Q × Σ × Σ ∪ {L, R} × Q es la tabla de instrucciones (finita)

   Si no hay restricciones sobre δ decimos que M es una máquina de Turing
   no determinística
   Si no hay dos instrucciones en δ que empiezan con las mismas primeras
   dos coordenadas, decimos que M es una máquina de Turing
   determinística
   Por lo tanto, δ : Q × Σ → Σ ∪ {L, R} × Q


                                      3 / 59
~~~~

## Página 4

[Ver página en el PDF](teorica-MT.pdf#page=4)

~~~~text
Máquinas de Turing

   ... 0       1   1   0    0   0   0   1         0   B B ...
                       4
                       q
   Se compone de :
   una cinta
     I   dividida en celdas
     I   infinita en ambas direcciones
     I   cada celda contiene un símbolo de un alfabeto dado Σ.
           I   B ∈ Σ, representa el blanco en una celda
           I   L, R ∈/Σ
               L y R son símbolos reservados (representarán acciones que puede
               realizar la cabeza)
   una cabeza
     I   lee y escribe un símbolo a la vez
     I   se mueve una posición a la izquierda o una posición a la derecha
   una función de transición es una tabla finita de instrucciones
                                         4 / 59
~~~~

## Página 5

[Ver página en el PDF](teorica-MT.pdf#page=5)

~~~~text
Q es el conjunto finito de estados
Σ es el alfabeto. L, R ∈
                       / Σ, B ∈ Σ.
A = Σ ∪ {L, R} es el conjunto de acciones
  I   un símbolo s ∈ Σ se interpreta como “escribir s en la posición
      actual"
  I   L se interpreta como “mover la cabeza una posición hacia la
      izquierda"
  I   R se interpreta como “mover la cabeza una posición hacia la
      derecha"
Una tabla de instrucciones δ es un subconjunto (finito) de

                               Q×Σ×A×Q

La tupla (q, s, a, q 0 ) ∈ δ se interpreta como
      Si la máquina está en el estado q leyendo en la cinta el
      símbolo s, entonces realiza la acción a y pasa al estado q 0



                                      5 / 59
~~~~

## Página 6

[Ver página en el PDF](teorica-MT.pdf#page=6)

~~~~text
Definición (descripción instantánea)
M está en estado q con la cabeza en el símbolo más a la izquierda de α2 Una
descripción instantánea de M es α1 qα2 , donde α1 , α2 ∈ Σ∗ , p ∈ Q.
Notar que α1 , α2 pueden tener blancos adentro.

Definition (movimiento ` de M)
                                M
Supongamos X1 . . . Xi−1 qXi . . . Xn es una descripción instantánea.
Si (p, Y, L) ∈ δ(q, Xi ), entonces para i > 1,

           X1 . . . Xi−1 qXi . . . Xn ` X1 . . . Xi−2 pXi−1 Y Xi+1 . . . Xn
                                     M

Si (p, Y, R) ∈ δ(q, Xi ), entonces

              X1 . . . Xi−1 qXi . . . Xn ` X1 . . . Xi−1 Y pXi+1 . . . Xn
                                         M

M se detiene en una descripción instantánea cuando no hay un próximo
movimiento, porque δ no tiene una instrucción para eso.



                                         6 / 59
~~~~

## Página 7

[Ver página en el PDF](teorica-MT.pdf#page=7)

~~~~text
Definición (lenguaje aceptado por M)
El lenguaje aceptado por una máquina de Turing M = (Q, Σ, δ, q0 , qf ) es
el conjunto de palabras w ∈ (Σ \ {B})∗ que causan que M llegue a un
estado final,
                                           ∗
      L(M) = {w ∈ (Σ \ {B})∗ : q0 w ` αqf β, donde αβ ∈ Σ∗ }
                                           M




                                  7 / 59
~~~~

## Página 8

[Ver página en el PDF](teorica-MT.pdf#page=8)

~~~~text
Ejemplo de un movimiento
   Supongamos un alfabeto Σ = {0, 1}.
   Una máquina con esta tabla de instrucciones:
                            { (q1 , 0, 1, q2 ) ,       (q2 , 1, R, q1 ) }
   Si empieza en esta configuración
   ... 0       1   1   0      0    0    0    1         0   B B ...
                       4
                       q1
   pasa a
   ... 0       1   1   1      0    0    0    1         0   B B ...
                       4
                       q2
   y luego a
   ... 0       1   1   1      0    0    0    1         0   B B ...
                              4
                              q1
                                              8 / 59
~~~~

## Página 9

[Ver página en el PDF](teorica-MT.pdf#page=9)

~~~~text
Ejemplo
                                                            Visto como autómata
  Sea M = (Q, Σ, δ, q0 , qf ) con                                           a/b
  Σ = {B, a, b}                                                               q0              q1
                                                             inicio
  Q = {q0 , q1 , qf }
       q0 a           b q1                                                              b/R
       q1 b R q0                                                                               B/B
  δ=
       q0 B B qf                                                              B/B
       q1 B B qf                                                                              qf


                   B    a    a   a   a   B                    B       b   b    b    b    B
   si empieza en                                termina en
                        q0                                                               qf

                   B    a    a   b   a   B                    B       b   b     b   a     B
   si empieza en                                termina en
                        q0                                                     q0

                   B    a    a   b   a   B                   B        a   a    b    a    B
   si empieza en                               termina en
                   q0                                        qf
                                     L(M) = a∗
                                             9 / 59
~~~~

## Página 10

[Ver página en el PDF](teorica-MT.pdf#page=10)

~~~~text
Otros lenguajes aceptados por máquinas de Turing:
{wwR : w ∈ {0, 1}∗
{an bn cn : n ≥ 0}
Describir el cómputo en cada caso.




                                 10 / 59
~~~~

## Página 11

[Ver página en el PDF](teorica-MT.pdf#page=11)

~~~~text
Recordemos, si MT M = (Q, Σ, δ, q0 , qf )
                                            ∗
      L(M) = {w ∈ (Σ \ {B})∗ : q0 w ` αqf β, donde αβ ∈ Σ∗ }
                                            M



Definición
Un lenguaje L ⊆ (Σ \ {B})∗ es computablemente enumerable, que
abreviamos c.e., si hay una MT M tal que L(M ) = L.




                                  11 / 59
~~~~

## Página 12

[Ver página en el PDF](teorica-MT.pdf#page=12)

~~~~text
Teorema
Para toda MT M1 multicinta hay una MT M2 de una sola cinta tal que
L(M1 ) = L(M2 ).

Demostración.
Requiere que las funciones aritméticas sean computables
Sea M1 de k cintas y sea L aceptado porM1 Construiremos M2 de una
sola cinta, donde codificaremos las k cintas c0 , . . . ck−1 de M1 y las k
cabezas.
En la cinta de M2 indentificaré una posición 0 y usar la cinta a derecha.
Si la cabeza de la cinta de M2 está posición t,
Si (t mód 2k) < k entonces el símbolo en posición t denota el símbolo
en la cinta ct mód 2k de M1 en la posición bt/2kc.
Si (t mód 2k) ≥ k y el símbolo en posición t si es distinto de B indica
que la cabeza de la cinta c(t−k) mód 2k está en la posición en la posición
b(t − k)/2kc.
Cada movimiento de M1 es simulado por M2 .
M2 acepta exactamente cuando M1 acepta.

                                   12 / 59
~~~~

## Página 13

[Ver página en el PDF](teorica-MT.pdf#page=13)

~~~~text
Teorema
Para toda MT M1 no determinística hay otra MT deterministica M2 tal que
L(M1 ) = L(M2 ).

Demostración.
Requiere que las funciones aritméticas sean computables Para cualquier estado
y símbolo de cinta de M1 hay un número finito de opciones para el siguiente
movimiento. Estas pueden numerarse 1, 2, . . . Sea r el número máximo de
opciones para cualquier par de estado-símbolo de cinta. Entonces cualquier
secuencia finita de opciones puede representarse mediante una secuencia de los
dígitos del 1 al r. No todas esas secuencias pueden representar opciones de
movimientos, ya que puede haber menos de r opciones en algunos casos. M2
tendrá tres cintas. La primera contendrá la entrada. En la segunda, M2
generará todas las secuencias de dígitos 1 al r, en orden longitud lexicográfico.

               (1), (2), . . . (r), (1, 1), (1, 2), . . . (r, r), (1, 1, 1), . . .

Para cada secuencia generada en la cinta 2, M2 copia la entrada en la cinta 3
y luego simula M1 en la cinta 3 siguiendo los movimientos indicados en la
cinta 2. Si M1 entra en un estado de aceptación, M2 también acepta.
Si hay una secuencia de opciones que conducen a la aceptación, eventualmente
se generará en la cinta 2. Cuando se simule, M2 aceptará. Pero si ninguna
secuencia de movimientos de M1 conduce a la aceptación, M2 no
aceptará.                            13 / 59
~~~~

## Página 14

[Ver página en el PDF](teorica-MT.pdf#page=14)

~~~~text
Tres formas de usar una MT
   1. Aceptadoras de subconjuntos c.e. en (Σ \ {B})∗
   Definición (lenguaje aceptado por M)
   El lenguaje aceptado por una máquina de Turing M es el conjunto de
   palabras w ∈ (Σ \ {B})∗ que causan que M llegue a un estado final,
                                         ∗
         L(M) = {w ∈ (Σ \ {B})∗ : q0 w ` αqf β, donde αβ ∈ Σ∗ }
                                         M
   2. Funciones f : N → N Turing computables
   Lo veremos a continuación
   3. Enumeradoras de conjuntos c.e. en (Σ \ {B})∗
   luego en esta msima clase
   Definición (Lenguaje c.e.)
   Un lenguaje L ⊆ (Σ \ {B})∗ es computablemente enumerable (c.e.) si es
   aceptado por alguna máquina de Turing, es decir L = L(M ).
   Equivalentemente,
   Si L ⊆ (Σ \ {B})∗ representa el dominio de f : N → N parcial
   computable, es decir hay MT M que computa f .
   Equivalentemente,
   si L ⊆ (Σ \ {B})∗ es el lenguaje generado
                                     14 / 59
                                             por una MT M, G(M ) = L.
~~~~

## Página 15

[Ver página en el PDF](teorica-MT.pdf#page=15)

~~~~text
Representación de números y tuplas
   Fijamos Σ = {B, 1}.
   Representaremos a los números naturales en unario (con palotes).
     I   el número x ∈ N se representa como

                                          x = |1 .{z
                                                   . . 1}
                                                     x+1

   Representamos a las tuplas (x1 , . . . , xn ) como lista de (representaciones
   de) los xi separados por blanco
     I   la tupla (x1 , . . . , xn ) se representa como

                                    Bx1 Bx2 B · · · ∗ xn B

   Por ejemplo,
     I   el número 0 se representa como 1
     I   el número 3 se representa como 1111
     I   la tupla (1, 2) se representa como B11B111B
     I   la tupla (0, 0, 1) se representa como B1B1B11B
                                           15 / 59
~~~~

## Página 16

[Ver página en el PDF](teorica-MT.pdf#page=16)

~~~~text
Funciones parciales

   Una función parcial f es una función que puede estar indefinida para
   algunos (tal vez ninguno; tal vez todos) sus argumentos.
   Siempre vamos a trabajar con funciones parciales f : Nn → N.

     I   notamos f (x1 , . . . , xn ) ↓ cuando f está definida para x1 , . . . , xn .
         En este caso f (x1 , . . . , xn ) es un número natural.
     I   notamos f (x1 , . . . , xn ) ↑ cuando f está indefinida para x1 , . . . , xn

   El conjunto de argumentos para los que f está definida se llama dominio
   de f , notado dom(f ).

                     dom(f ) = {(x1 , . . . , xn ) : f (x1 , . . . , xn ) ↓}


   f es total si dom(f ) = Nn .


                                             16 / 59
~~~~

## Página 17

[Ver página en el PDF](teorica-MT.pdf#page=17)

~~~~text
Funciones parciales Turing computables

   Definición
   Una función parcial f : Nn → N es Turing computable si existe una
   máquina de Turing determinística M = (Σ, Q, δ, q0 , qf ) con Σ = {B, 1}
   tal que cuando empieza en la configuración inicial
   ... B B B             x1      B      x2          B   ...   B     xn        B B B ...
                                                                              4
                                                                              q0
   (con los enteros xi representados en unario ):
     I   si f (x1 , . . . , xn ) ↓ entonces siguiendo sus instrucciones en δ llega a
         una configuración final de la forma
          . . . B f (x1 , . . . , xn ) B . . .
                                     4
                                     qf

         (quizá algo más en la cinta)
     I   si f (x1 , . . . , xn ) ↑ entonces nunca termina en el estado qf .
                                          17 / 59
~~~~

## Página 18

[Ver página en el PDF](teorica-MT.pdf#page=18)

~~~~text
Cómputo de la función f (x) = 0




                 B/R        B/1              1/R
   inicio   q0         q1               q2         qf




                              18 / 59
~~~~

## Página 19

[Ver página en el PDF](teorica-MT.pdf#page=19)

~~~~text
Cómputo de la función f (x) = x + 1




                 B/1        1/R
   inicio   q0         q1               qf




                              19 / 59
~~~~

## Página 20

[Ver página en el PDF](teorica-MT.pdf#page=20)

~~~~text
Cómputo de la función f (x) = 2x

   Idea: por cada 1 que borro de la entrada, pongo 11 bien a la derecha. Repito
   esto hasta que quede solo un 1 en la entrada. Ahí pongo un 1 más a la derecha.

   Ejemplo: entrada = 2
     B    B     B   B    B    1    1    1    B        B   B   B    B   B   B   B   B
     B    B     B   B    B    B    1    1    B        1   1   B    B   B   B   B   B
     B    B     B   B    B    B    B    1    B        1   1   1    1   B   B   B   B
     B    B     B   B    B    B    B    1    B        1   1   1    1   1   B   B   B
   Invariante: a lo largo de cada iteración, la cinta está así:
   BBB 1  | .{z
              . . 1} B 1     . . . . 1} BBB para algún n > 0, m ≥ 0, n + m − 1 = entrada
                       | . . {z
            n           2m

   Si n = 1 entonces pongo un 1 más a la derecha y termina en qf con
   BBB1B 1        . . . . 1} BBB
            | . . {z
                2m+1

   Si n > 1 transformo la cinta en BBB 1
                                       | .{z
                                           . . 1} B 1
                                                    | . . {z
                                                          . . . . 1} BBB
                                               n−1        2(m+1)
   y vuelvo al paso 1

                                            20 / 59
~~~~

## Página 21

[Ver página en el PDF](teorica-MT.pdf#page=21)

~~~~text
Cómputo de la función f (x) = 2x
                    B/L         1/L                   B/R          1/R
   inicio     q0          q1               q2               q11          q12


                                                1/1                           B/R


            B/B                1/L         q3                     1/R    q13


                                                B/R                           B/1

                                                      1/B
    1/L       q10                          q4               q5           q14


            B/1                                               B/R             1/R


              q9          q8               q7               q6           qf
                    1/R         B/1                   B/R

                                          1/R               1/R
                                      21 / 59
~~~~

## Página 22

[Ver página en el PDF](teorica-MT.pdf#page=22)

~~~~text
Cómputo de una función parcial


   Supongamos                    (
                                     x si x es par
                       f (x) =
                                     ↑ si no

                                                          1/R

                 B/L         1/L                    B/R         B/B
   inicio   q0         q1                      q2         q3          qf


                                 1/L                1/L

                                               q4




                                     22 / 59
~~~~

## Página 23

[Ver página en el PDF](teorica-MT.pdf#page=23)

~~~~text
Iniciales, composición y recursión primitiva
   Definición
   Las siguientes funciones se llaman iniciales:
   s(x) = x + 1, n(x) = 0, proyecciones: uni (x1 , . . . , xn ) = xi para
   i ∈ {1, . . . , n}

   Definición
   Sea f : Nk → N y g1 , . . . , gk : Nn → N. h : Nn → N se obtiene a partir
   de f y g1 , . . . , gk por composición si

            h(x1 , . . . , xn ) = f (g1 (x1 , . . . , xn ), . . . , gk (x1 , . . . , xn ))
   Definición
   h : Nn+1 → N se obtiene a partir de g : Nn+2 → N y f : Nn → N por
   recursión primitiva si

              h(x1 , . . . , xn , 0)    =     f (x1 , . . . , xn )
          h(x1 , . . . , xn , t + 1)    =     g(h(x1 , . . . , xn , t), x1 , . . . , xn , t)

   En este contexto, una función 0-aria es una constante k.
   Si h es 1-aria y t = 0, entonces h(t) = k = s(k) (n(t)).
                                               23 / 59
~~~~

## Página 24

[Ver página en el PDF](teorica-MT.pdf#page=24)

~~~~text
Definition (funciones recursivas primitivas)
Una función es recursiva primitiva (p.r.), f : Nk → N, si se define
mediante las funciones iniciales y un número finito de aplicaciones de
composición y recursión primitiva.




                                  24 / 59
~~~~

## Página 25

[Ver página en el PDF](teorica-MT.pdf#page=25)

~~~~text
Ejemplos de función p.r.

   La función suma(x, y) = x + y es p.r., porque


                          suma(x, 0)        =     u11 (x)
                     suma(x, y + 1)         =     g(suma(x, y), x, y)

   donde       g(x1 , x2 , x3 ) = s(u31 (x1 , x2 , x3 ))
     I   x·y
     I   x!
     I   xy   (
               x − y si x ≥ y
     I x−̇y =
               0       si no
              (
                1 si x = 0
     I α(x) =
                0 si no
     I   y muchas más.

                                             25 / 59
~~~~

## Página 26

[Ver página en el PDF](teorica-MT.pdf#page=26)

~~~~text
Clases PRC




   Una clase C de funciones totales es PRC (primitive recursive closed) si
    1. las funciones iniciales están en C
    2. si una función f se obtiene a partir de otras pertenecientes a C por
       medio de composición o recursión primitiva, entonces f también
       está en C




                                      26 / 59
~~~~

## Página 27

[Ver página en el PDF](teorica-MT.pdf#page=27)

~~~~text
Teorema
Una función es p.r. sii pertenece a toda clase PRC.
Demostración.
(⇐) La clase de funciones p.r. es una clase PRC. Luego, si f pertenece a
    toda clase PRC, en particular f es p.r.
(⇒) Sea f p.r. y sea C una clase PRC. Como f es p.r., hay una lista

     tal que                        f1 , f2 , . . . , fn
       I   f = fn
       I   fi es inicial (luego está en C) o se obtiene por composición o
           recursión primitiva a partir de funciones fj , j < i (luego también
           está en C).
     Entonces todas las funciones de la lista están en C (por inducción).
     En particular, fn ∈ C.



                                       27 / 59
~~~~

## Página 28

[Ver página en el PDF](teorica-MT.pdf#page=28)

~~~~text
clase de funciones p.r. es la clase PRC más chica


  Teorema
  La clase de funciones totales Turing computables es una clase PRC.

  Corolario
  Toda función p.r. es total y Turing computable.

  Demostración.
  Sabemos que la clase de funciones totales Turing computables es PRC.
  Por el teorema anterior, si f es p.r., entonces f pertenece a la clase de
  funciones Turing computables.

              Â¿toda función total Turing computable es p.r.?

  Veremos que no


                                     28 / 59
~~~~

## Página 29

[Ver página en el PDF](teorica-MT.pdf#page=29)

~~~~text
La función de Ackermann (1928)
                       
                       
                       
                        y+z                                    si x = 0
                       0                                       si x = 1 y z = 0
                       
                       
                       
           A(x, y, z) = 1                                       si x = 2 y z = 0
                       
                         y                                      si x > 2 y z = 0
                       
                       
                       
                       
                       
                       A(x − 1, y, A(x, y, z − 1))             si x, z > 0

     I   A0 (y, z) = A(0, y, z) = y + z = y +1 + · · · + 1
                                            |   {z       }
                                                     z veces
     I   A1 (y, z) = A(1, y, z) = y · z = y + · · · + y
                                          | {z }
                                                z veces
     I   A2 (y, z) = A(2, y, z) = y ↑ z = y z = y · · · · · y
                                                | {z }
                                                          z veces
                                                         .y
                                                    ..
     I   A3 (y, z) = A(3, y, z) = y ↑↑ z = y y
                                           | {z }
                                               z veces
     I   ...

   Para cada i, Ai : N2 → N es p.r. pero A : N3 → N no es p.r.
                                          29 / 59
~~~~

## Página 30

[Ver página en el PDF](teorica-MT.pdf#page=30)

~~~~text
Versión de Robinson & Peter (1948)
                     
                     n + 1
                                           si m = 0
            B(m, n) = B(m − 1, 1)           si m > 0 y n = 0
                     
                      B(m − 1, B(m, n − 1)) si m > 0 y n > 0
                     

     I B0 (n) = B(0, n) = n + 1
     I B1 (n) = B(1, n) = 2 + (n + 3) − 3

     I B2 (n) = B(2, n) = 2 · (n + 3) − 3

     I B3 (n) = B(3, n) = 2 ↑ (n + 3) − 3

     I B4 (n) = B(4, n) = 2 ↑↑ (n + 3) − 3

     I ...

   Para cada i, Bi : N → N es p.r. pero B : N2 → N no es p.r.
     I   B(4, 2) ≃ 2 × 1019728

   B 0 (x) = B(x, x) crece más rápido que cualquier función p.r.

                     (∀f p.r.)(∃n)(∀x > n) B 0 (x) > f (x)
                                     30 / 59
~~~~

## Página 31

[Ver página en el PDF](teorica-MT.pdf#page=31)

~~~~text
Teorema
La función de Ackermann es total Turing computable y no es recursiva
primitiva.




                                 31 / 59
~~~~

## Página 32

[Ver página en el PDF](teorica-MT.pdf#page=32)

~~~~text
Predicados primitivos recursivos




   Los predicados son simplemente funciones que toman valores en {0, 1}.
     I   1 se interpreta como verdadero
     I   0 se interpreta como falso
   Los predicados p.r. son aquellos representados por funciones p.r. en
   {0, 1}.

   Por ejemplo, el predicado x ≤ y es p.r. ya que α(x−̇y).




                                      32 / 59
~~~~

## Página 33

[Ver página en el PDF](teorica-MT.pdf#page=33)

~~~~text
Operadores lógicos
   Teorema
   Sea C una clase PRC. Si p y q son predicados en C entonces ¬p, p ∧ q y
   p ∨ q están en C.

   Demostración.
     I   ¬p se define como α(p)
     I   p ∧ q se define como p · q
     I   p ∨ q se define como ¬(¬p ∧ ¬q)


   Corolario
   Si p y q son predicados p.r., entonces también lo son los predicados ¬p,
   p∨q y p∧q

   Corolario
   Si p y q son predicados totales Turing computables entonces también lo
   son los predicados ¬p, p ∨ q y p ∧ q
                                      33 / 59
~~~~

## Página 34

[Ver página en el PDF](teorica-MT.pdf#page=34)

~~~~text
Definición por casos (2)


   Teorema
   Sea C una clase PRC. Sean h, g : Nn → N funciones en C y sea
   p : Nn → {0, 1} un predicado en C. La función
                                    (
                                      g(x1 , . . . , xn ) si p(x1 , . . . , xn )
             f (x1 , . . . , xn ) =
                                      h(x1 , . . . , xn ) si no

   está en C.

   Demostración.
   f (x1 , . . . , xn ) =
   g(x1 , . . . , xn ) · p(x1 , . . . , xn ) + h(x1 , . . . , xn ) · α(p(x1 , . . . , xn ))




                                                  34 / 59
~~~~

## Página 35

[Ver página en el PDF](teorica-MT.pdf#page=35)

~~~~text
Definición por casos (m + 1)



   Teorema
   Sea C una clase PRC. Sean g1 , . . . , gm , h : Nn → N funciones en C y sean
   p1 , . . . , pm : Nn → {0, 1} predicados mutuamente excluyentes en C. La
   función
                                        
                                        
                                        g1 (x1 , . . . , xn ) si p1 (x1 , . . . , xn )
                                                   ..
                                        
                                        
                                        
                 f (x1 , . . . , xn ) =             .
                                         gm 1 . . . , xn ) si pm (x1 , . . . , xn )
                                             (x  ,
                                        
                                        
                                        
                                        
                                         h(x1 , . . . , xn )   si no
                                        

   está en C.




                                          35 / 59
~~~~

## Página 36

[Ver página en el PDF](teorica-MT.pdf#page=36)

~~~~text
Sumatorias y productorias (desde 0)

   Teorema
   Sea C una clase PRC. Si f : Nn+1 → N está en C entonces también están
   las funciones
                                             y
                                             X
                    g(y, x1 , . . . , xn ) =   f (t, x1 , . . . , xn )
                                                   t=0
                                                   y
                                                   Y
                        h(y, x1 , . . . , xn ) =         f (t, x1 , . . . , xn )
                                                   t=0

   Demostración.
            g(0, x1 , . . . , xn )   = f (0, x1 , . . . , xn )
       g(t + 1, x1 , . . . , xn )    = g(t, x1 , . . . , xn ) + f (t + 1, x1 , . . . , xn )

   Idem para h con · en lugar de +.
   Observar que no importa la variable en la que se hace la recursión: podemos
   definir g 0 (x, t) como la clase pasada y luego
   g(t, x) = g 0 (u22 (t, x), u21 (t, x)) = g 0 (x, t).
                                               36 / 59
~~~~

## Página 37

[Ver página en el PDF](teorica-MT.pdf#page=37)

~~~~text
Sumatorias y productorias (desde 1)

   Teorema
   Sea C una clase PRC. Si f : Nn+1 → N está en C entonces también están
   las funciones
                                             y
                                             X
                    g(y, x1 , . . . , xn ) =   f (t, x1 , . . . , xn )
                                                   t=1
                                                   y
                                                   Y
                        h(y, x1 , . . . , xn ) =         f (t, x1 , . . . , xn )
                                                   t=1

   (como siempre, sumatoria vacía = 0, productoria vacía = 1)

   Demostración.
            g(0, x1 , . . . , xn )   =    0
       g(t + 1, x1 , . . . , xn )    = g(t, x1 , . . . , xn ) + f (t + 1, x1 , . . . , xn )

   Idem para h con · en lugar de + y 1 en lugar de 0 en el caso base.

                                               37 / 59
~~~~

## Página 38

[Ver página en el PDF](teorica-MT.pdf#page=38)

~~~~text
Cuantificadores acotados
   Sea p : Nn+1 → {0, 1} un predicado.

   (∀t)≤y p(t, x1 , . . . , xn ) es verdadero sii
     I   p(0, x1 , . . . , xn ) es verdadero y
                      ..
                       .
     I   p(y, x1 , . . . , xn ) es verdadero

   (∃t)≤y p(t, x1 , . . . , xn ) es verdadero sii
     I   p(0, x1 , . . . , xn ) es verdadero o
                      ..
                       .
     I   p(y, x1 , . . . , xn ) es verdadero

   Lo mismo se puede definir con < y en lugar de ≤ y.

               (∃t)<y p(t, x1 , . . . , xn )     y       (∀t)<y p(t, x1 , . . . , xn )

                                               38 / 59
~~~~

## Página 39

[Ver página en el PDF](teorica-MT.pdf#page=39)

~~~~text
Cuantificadores acotados (con ≤)
   Teorema
   Sea p : Nn+1 → {0, 1} un predicado perteneciente a una clase PRC C.
   Los siguientes predicados también están en C:

                                   (∀t)≤y p(t, x1 , . . . , xn )

                                   (∃t)≤y p(t, x1 , . . . , xn )


   Demostración.
                                       y
                                       Y
   (∀t)≤y p(t, x1 , . . . , xn ) sii         p(t, x1 , . . . , xn ) = 1
                                       t=0
                                       Xy
   (∃t)≤y p(t, x1 , . . . , xn ) sii         p(t, x1 , . . . , xn ) 6= 0
                                       t=0
     I   la sumatoria y productoria están en C
     I   la comparación por = está en C

                                                 39 / 59
~~~~

## Página 40

[Ver página en el PDF](teorica-MT.pdf#page=40)

~~~~text
Cuantificadores acotados (con <)



   Teorema
   Sea p : Nn+1 → {0, 1} un predicado perteneciente a una clase PRC C.
   Los siguientes predicados también están en C:

                                  (∀t)<y p(t, x1 , . . . , xn )

                                  (∃t)<y p(t, x1 , . . . , xn )


   Demostración.
   (∀t)<y p(t, x1 , . . . , xn ) sii (∀t)≤y (t = y ∨ p(t, x1 , . . . , xn ))
   (∃t)<y p(t, x1 , . . . , xn ) sii (∃t)≤y (t 6= y ∧ p(t, x1 , . . . , xn ))




                                              40 / 59
~~~~

## Página 41

[Ver página en el PDF](teorica-MT.pdf#page=41)

~~~~text
Más ejemplos de funciones recursivas primitivas




    I   y|x sii y divide a x. Se define como

                                   (∃t)≤x y · t = x

        Notar que con esta definición 0|0.
    I   primo(x) sii x es primo.




                                      41 / 59
~~~~

## Página 42

[Ver página en el PDF](teorica-MT.pdf#page=42)

~~~~text
Minimización acotada
   Sea p : Nn+1 → {0, 1} un predicado de una clase PRC C.
                                               y Y
                                               X u
                    g(y, x1 , . . . , xn ) =              α(p(t, x1 , . . . , xn ))
                                               u=0 t=0

   Â¿Qué hace g?
    I supongamos que existe un t ≤ y tal que p(t, x1 , . . . , xn ) es
      verdadero
           I sea t0 el mínimo tal t
           I p(t, x1 , . . . , xn ) = 0 para todo t < t0
           I p(t0 , x1 , . . . , xn ) = 1
              u
                                             (
             Y                                 1 si u < t0
           I     α(p(t, x1 , . . . , xn )) =
             t=0
                                               0 si no
                                                      y+1 veces
                                      z                 }|               {
           I g(y, x1 , . . . , xn ) = 1 + 1 + · · · + 1 +0 + 0 + · · · + 0 = t0
                                      |     {z        }
                                          t0 veces
           I   entonces g(y, x1 , . . . , xn ) es el mínimo t ≤ y tal que p(t, x1 , . . . , xn )
               es verdadero
     I   si no existe tal t, g(y, x1 , . . . , xn ) = y + 1
                                                42 / 59
~~~~

## Página 43

[Ver página en el PDF](teorica-MT.pdf#page=43)

~~~~text
Minimización acotada


   Notamos
                                 
                                     mínimo t ≤ y tal que
                                                                       si existe tal t
                                 
                                 
                                 
                                  p(t, x , . . . , x ) es verdadero
                                          1          n
   mı́n p(t, x1 , . . . , xn ) =
   t≤y                           
                                 
                                 
                                   0                                   si no
                                 


   Teorema
   Sea p : Nn+1 → {0, 1} un predicado de una clase PRC C. La función

                                  mı́n p(t, x1 , . . . , xn )
                                  t≤y

   también está en C.



                                            43 / 59
~~~~

## Página 44

[Ver página en el PDF](teorica-MT.pdf#page=44)

~~~~text
Más ejemplos de funciones recursivas primitivas

    I   x div y es la división entera de x por y

                                  mı́n((t + 1) · y > x)
                                    t≤x

        Notar que con esta definición 0 div 0 es 0.
    I   x mód y es el resto de dividir a x por y
    I   pn es el n-ésimo primo (n > 0). Se define
        p0 = 0, p1 = 2, p2 = 3, p3 = 5, . . .

                           p0   =    0
                        pn+1    =         mı́n (primo(t) ∧ t > pn )
                                     t≤K(n)


        Necesitamos una cota K(n) que sea buena, es decir
          I   suficientemente grande y
          I   recursiva primitiva
        K(n) = pn ! + 1 funciona (ver que pn+1 ≤ pn ! + 1).

                                           44 / 59
~~~~

## Página 45

[Ver página en el PDF](teorica-MT.pdf#page=45)

~~~~text
Codificación de pares


   Definimos la función recursiva primitiva

                            hx, yi = 2x (2 · y + 1)−̇1

   Notar que 2x (2 · y + 1) 6= 0.

   Proposición
   Hay una única solución (x, y) a la ecuación hx, yi = z.

   Demostración.
     I   x es el máximo número tal que 2x |(z + 1)
     I   y = ((z + 1)/2x − 1)/2




                                      45 / 59
~~~~

## Página 46

[Ver página en el PDF](teorica-MT.pdf#page=46)

~~~~text
Observadores de pares
   Los observadores del par z = hx, yi son
     I `(z) = x
     I r(z) = y


   Proposición
   Los observadores de pares son recursivas primitivas.

   Demostración.
   Como x, y < z + 1 tenemos que
     I   `(z) = mı́n ((∃y)≤z z = hx, yi)
                x≤z
     I   r(z) = mı́n ((∃x)≤z z = hx, yi)
                y≤z


   Por ejemplo,
     I h2, 5i = 22 (2 · 5 + 1)−̇1 = 43
     I `(43) = 2
     I r(43) = 5
                                         46 / 59
~~~~

## Página 47

[Ver página en el PDF](teorica-MT.pdf#page=47)

~~~~text
Codificación de secuencias

   El número de Gödel de la secuencia

                                        a1 , . . . , an

   es el número
                                                       n
                                                       Y
                                [a1 , . . . , an ] =         pai i ,
                                                       i=1

   donde pi es el i-ésimo primo (i ≥ 1).

   Por ejemplo el número de Gödel de la secuencia

                                        1, 3, 3, 2, 2

   es
                  [1, 3, 3, 2, 2] = 21 · 33 · 53 · 72 · 112 = 40020750.



                                            47 / 59
~~~~

## Página 48

[Ver página en el PDF](teorica-MT.pdf#page=48)

~~~~text
Propiedades de la codificación de secuencias


   Teorema
   Si [a1 , . . . , an ] = [b1 , . . . , bn ] entonces ai = bi para todo i ∈ {1, . . . , n}.

   Demostración.
   Por la factorización única en primos.

   Observar que

              [a1 , . . . , an ] = [a1 , . . . , an , 0] = [a1 , . . . , an , 0, 0] = . . .

   pero
                                [a1 , . . . , an ] 6= [0, a1 , . . . , an ]




                                                  48 / 59
~~~~

## Página 49

[Ver página en el PDF](teorica-MT.pdf#page=49)

~~~~text
Observadores de secuencias
   Los observadores de la secuencia x = [a1 , . . . , an ] son
     I x[i] = ai
     I |x| = longitud de x

   Proposición
   Los observadores de secuencias son recursivas primitivas.

   Demostración.
     I   x[i] = mı́n(¬pt+1
                       i   |x)
                t≤x
     I   |x| = mı́n (x[i] 6= 0 ∧ (∀j)≤x (j ≤ i ∨ x[j] = 0))
               i≤x

   Por ejemplo,
     I [1, 3, 3, 2, 2][2] = 3= 40020750[2]
     I [1, 3, 3, 2, 2][6] = 0= 40020750[6]
     I |[1, 3, 3, 2, 2]| = 5= |40020750|
     I |[1, 3, 3, 2, 2, 0]| = |[1, 3, 3, 2, 2, 0, 0]| = 5= |40020750|
     I x[0] = 0 para todo x
     I 0[i] = 0 para todo i
                                          49 / 59
~~~~

## Página 50

[Ver página en el PDF](teorica-MT.pdf#page=50)

~~~~text
En resumen: codificación y decodificación de pares y secuencias


    Teorema (Codificación de pares)
     I   `(hx, yi) = x, r(hx, yi) = y
     I   z = h`(z), r(z)i
     I   `(z), r(z) ≤ z
     I   la codificación y observadores de pares son p.r.

    Teorema (Codificación de secuencias)
                               (
                                ai   si 1 ≤ i ≤ n
     I [a1 , . . . , an ][i] =
                                0    si no
     I   si n ≥ |x| entonces [x[1], . . . , x[n]] = x
     I   la codificación y observadores de secuencias son p.r.


                                           50 / 59
~~~~

## Página 51

[Ver página en el PDF](teorica-MT.pdf#page=51)

~~~~text
Minimización no acotada




   Definimos la minimización no acotada
                                 
                                     mínimo t tal que
                                                                       si existe tal t
                                 
                                 
                                 
                                  p(t, x , . . . , x ) es verdadero
                                          1          n
   mı́n p(t, x1 , . . . , xn ) =
    t                            
                                 
                                 
                                   ↑                                   si no
                                 




                                           51 / 59
~~~~

## Página 52

[Ver página en el PDF](teorica-MT.pdf#page=52)

~~~~text
Funciones computables

   Definición
   Una función parcial es parcialmente computable si se puede obtener a
   partir de las funciones iniciales por un número finito de aplicaciones de
     I   composición,
     I   recursión primitiva y
     I   minimización no acotada

   Definición
   Una función total es computable si se puede obtener a partir de las
   funciones iniciales por un número finito de aplicaciones de
     I   composición,
     I   recursión primitiva y
     I   minimización propia
         (del tipo mı́n q(x1 , . . . , xn , t) donde siempre existe al menos un t tal que
                      t
         q(x1 , . . . , xn , t) es verdadero)

                                                52 / 59
~~~~

## Página 53

[Ver página en el PDF](teorica-MT.pdf#page=53)

~~~~text
Damos un lenguaje de programación que permite definir todas las
funciones computables en base a las funciones iniciales, composicion,
recursión primitiva , minimización acotada y no acotada.

Teorema
Una función parcial f : Nm → N es parcialmente computable
equivalentemte existe un programa P en este lenguaje de programación
tal que
                                          (m)
                    f (r1 , . . . , rm )=ΨP (r1 , . . . , rm )
para todo (r1 , . . . , rm ) ∈ Nm .
La igualdad (del meta-lenguaje) es verdadera si
  I   los dos lados están definidos y tienen el mismo valor o
  I   los dos lados están indefinidos




                                      53 / 59
~~~~

## Página 54

[Ver página en el PDF](teorica-MT.pdf#page=54)

~~~~text
Las funciones parcialemte computables forman una clase
PRC




   Teorema
   La clase de funciones parcialmente ecomputables es una clase PRC.




                                    54 / 59
~~~~

## Página 55

[Ver página en el PDF](teorica-MT.pdf#page=55)

~~~~text
Teorema
Sea f : Nm → N una función parcial. Son equivalentes:
 1. f es parcialmente computable en Python
 2. f es parcialmente computable en C
 3. f es parcialmente computable en Haskell
 4. f es parcialmente Turing computable
No es importante
 I qué base usamos para representar a los números
       I usamos representación unaria (Σ = {B, 1})
       I pero podríamos haber elegido la binaria (Σ = {B, 0, 1})
       I o base 10 (Σ = {B, 0, 1, 2, . . . , 9})


  I si permitimos que al terminar la cinta tenga otras cosas escritas
    además de la salida o solo contenga la salida
  I si usamos esta variante de arquitectura:
       I una cinta de entrada (solo de lectura)
       I una cinta de salida (solo de escritura)
       I una o varias cintas de trabajo, de lectura/escritura


Â¡Siempre computamos la misma clase de funciones!
                                     55 / 59
~~~~

## Página 56

[Ver página en el PDF](teorica-MT.pdf#page=56)

~~~~text
Máquinas de Turing como generadoras




   Recordemos que L es c.e. si hay MT M tal que L(M) = L.
   Consideremos MT con dos cintas, una de ellas de salida, que no puede
   borrar lo que escribe y escribe palabrsa separadas por #.
   Sea G(M) el lenguaje generado por M. El conjunto G(+M ) puede ser
   finot o infinito. Si es infinito M debe computar para siempre. El orden de
   los elementos no se piuede elegir, ni se puede exigir que sea sin repetición.




                                       56 / 59
~~~~

## Página 57

[Ver página en el PDF](teorica-MT.pdf#page=57)

~~~~text
Teorema
L es c.e exactamente cuando hay MT M tal que G(M) = L.

Lemma
Si MT M entonces G(M) es un conjunto c.e.
Sea MT M0 con input x, que simula M. Cada vez que M escribe un
elemento en la salida, M0 lo compara con x. Si x ∈ G(M) entoces
∈ L(M).

Lemma
Si L es c.e. entonces existe TM M0 tal que G(M0 ) = L.
Consideremos w1 , w2 . . . la enumeración de todas las palabras de
(Σ \ {B})∗ . Sea M0 con una cinta de salida más que M. La máquina
M0 hace : Usando la función de pares M considera todos los i, j ≥ 1,
dea uno por vez. Computa M con entrada wi por j pasos, Si M acepta
wi , M0 copia wi en la cinta de salida de M0 y pone un #.


                                57 / 59
~~~~

## Página 58

[Ver página en el PDF](teorica-MT.pdf#page=58)

~~~~text
Un lenguaje L es de tipo 0 si es L = L(G), con G = (VN , VT , P, S) de
tipo 0, es decir, sin restricciones en P .
Teorema
Para toda gramática tipo 0 hay una MT tal que L(G) = L(M).




                                 58 / 59
~~~~

## Página 59

[Ver página en el PDF](teorica-MT.pdf#page=59)

~~~~text
Teorema
Para toda TM M hay una gramática tipo 0 tal que L(M) = L(G).




                              59 / 59
~~~~
