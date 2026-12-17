# Computabilidad parcial y problema de la detención — transcripción

[PDF original](teorica-HALT.pdf) · [Resumen](teorica-HALT.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](teorica-HALT.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

  Clase Teórica: Funciones parcialmente computables y la función Halt



                         Segundo Cuatrimestre 2024



Bibliografía
Introduction to Automata Theory, Languages and Computation, J. Hopcroft, R.
Motwani, J. Ullman, Second Edition, Addison Wesley, 2001. Capítulo 8 y 9.




                                      1 / 59
~~~~

## Página 2

[Ver página en el PDF](teorica-HALT.pdf#page=2)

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

                                     Bx1 Bx2 B . . . xn B

   Por ejemplo,
     I   el número 0 se representa como 1
     I   el número 3 se representa como 1111
     I   la tupla (1, 2) se representa como B11B111B
     I   la tupla (0, 0, 1) se representa como B1B1B11B
                                           2 / 59
~~~~

## Página 3

[Ver página en el PDF](teorica-HALT.pdf#page=3)

~~~~text
Funciones parciales


   Una función parcial f : Nn → N es una función que puede estar
   indefinida para algunos (tal vez ninguno; tal vez todos) sus argumentos.

   f (x1 , . . . , xn ) ↓ cuando f está definida para x1 , . . . , xn .
   En este caso f (x1 , . . . , xn ) es un número natural.
   f (x1 , . . . , xn ) ↑ cuando f está indefinida para x1 , . . . , xn

   El conjunto de argumentos para los que f está definida se llama dominio
   de f , notado dom(f ).

                     dom(f ) = {(x1 , . . . , xn ) : f (x1 , . . . , xn ) ↓}


   La función f es total si dom(f ) = Nn .



                                              3 / 59
~~~~

## Página 4

[Ver página en el PDF](teorica-HALT.pdf#page=4)

~~~~text
Funciones parciales Turing computables

   Definición
   Una función parcial f : Nn → N es Turing computable si existe una
   máquina de Turing determinística M = (Σ, Q, δ, q0 , qf ) con Σ = {B, 1}
   tal que cuando empieza en la configuración inicial
   ... B B B             x1      B      x2            B   ...   B   xn        B B B ...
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
                                             4 / 59
~~~~

## Página 5

[Ver página en el PDF](teorica-HALT.pdf#page=5)

~~~~text
Cómputo de la función f (x) = 0




                 B/R        B/1             1/R
   inicio   q0         q1              q2         qf




                              5 / 59
~~~~

## Página 6

[Ver página en el PDF](teorica-HALT.pdf#page=6)

~~~~text
Cómputo de la función f (x) = x + 1




                 B/1        1/R
   inicio   q0         q1              qf




                              6 / 59
~~~~

## Página 7

[Ver página en el PDF](teorica-HALT.pdf#page=7)

~~~~text
Cómputo de una función parcial


   Supongamos                    (
                                     x si x es par
                       f (x) =
                                     ↑ si no

                                                         1/R

                 B/L         1/L                   B/R         B/B
   inicio   q0         q1                     q2         q3          qf


                                 1/L               1/L

                                              q4




                                     7 / 59
~~~~

## Página 8

[Ver página en el PDF](teorica-HALT.pdf#page=8)

~~~~text
Iniciales, composición y recursión primitiva
   Las siguientes funciones se llaman iniciales:
   s(x) = x + 1,       (siguiente)
   n(x) = 0,          (cero),
   uni (x1 , . . . , xn ) = xi para i ∈ {1, . . . , n},           (proyecciones)

   Sean f : Nk → N y g1 , . . . , gk : Nn → N.
   La composición de f y g1 , . . . , gk es h : Nn → N,

               h(x1 , . . . , xn ) = f (g1 (x1 , . . . , xn ), . . . , gk (x1 , . . . , xn ))

   Sean g : Nn+2 → N y f : Nn → N.
   Definimos h : Nn+1 → N por recursión primitiva

                 h(x1 , . . . , xn , 0)    =     f (x1 , . . . , xn )
            h(x1 , . . . , xn , t + 1)     =     g(h(x1 , . . . , xn , t), x1 , . . . , xn , t)

   En este contexto, una función 0-aria es una constante k.
   Si h es 1-aria y t = 0, entonces h(t) = k = s(k) (n(t)).
                                                   8 / 59
~~~~

## Página 9

[Ver página en el PDF](teorica-HALT.pdf#page=9)

~~~~text
Definition (funciones recursivas primitivas)
Una función es recursiva primitiva (r.p.), f : Nk → N, si se define
mediante las funciones iniciales y un número finito de aplicaciones de
composición y recursión primitiva.




                                   9 / 59
~~~~

## Página 10

[Ver página en el PDF](teorica-HALT.pdf#page=10)

~~~~text
Ejemplos de función recursivas primitivas

   La función suma(x, y) = x + y es r.p. porque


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

                                             10 / 59
~~~~

## Página 11

[Ver página en el PDF](teorica-HALT.pdf#page=11)

~~~~text
Clases Cerradas por Recursión Primitiva (CRP)




   Una clase C de funciones totales es Cerrada por Recursión Primitiva
   (CRP ) si
    1. las funciones iniciales están en C
    2. si una función f se obtiene a partir de otras pertenecientes a C por
       medio de composición o recursión primitiva, entonces f también
       está en C




                                      11 / 59
~~~~

## Página 12

[Ver página en el PDF](teorica-HALT.pdf#page=12)

~~~~text
Teorema
Una función es r.p. sii pertenece a toda clase CRP.
Demostración.
(⇐) La clase de funciones r.p. es una clase CRP. Luego, si f pertenece a
    toda clase CRP, en particular f es r.p.
(⇒) Sea f r.p. y sea C una clase CRP. Como f es r.p., hay una lista

     tal que                     f1 , f2 , . . . , fn

     f = fn
     fi es inicial (está en C ) o se obtiene por composición (está en C) o
     recursión primitiva a partir de funciones fj , j < i (están en C).
     Entonces todas las funciones de la lista están en C (por inducción).
     En particular, fn ∈ C.



                                    12 / 59
~~~~

## Página 13

[Ver página en el PDF](teorica-HALT.pdf#page=13)

~~~~text
Clase de funciones r.p. es la clase CRP más chica




  Teorema
  La clase de funciones totales Turing computables es una clase CRP.

  Corolario
  Toda función r.p. es total y Turing computable.

  ¿ Toda función total Turing computable es r.p.? No.




                                    13 / 59
~~~~

## Página 14

[Ver página en el PDF](teorica-HALT.pdf#page=14)

~~~~text
Teorema
La función de Ackermann es total Turing computable y no es recursiva
primitiva.
Damos a continuación la definición, pero no la demostración.




                                 14 / 59
~~~~

## Página 15

[Ver página en el PDF](teorica-HALT.pdf#page=15)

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

   Para cada i, Ai : N2 → N es r.p. pero A : N3 → N no es r.p.
                                          15 / 59
~~~~

## Página 16

[Ver página en el PDF](teorica-HALT.pdf#page=16)

~~~~text
Predicados en las clases CRP




   Los predicados son simplemente funciones que toman valores en {0, 1}.
     I   1 se interpreta como verdadero
     I   0 se interpreta como falso
   Los predicados r.p. son aquellos representados por funciones r.p. en
   {0, 1}.

   Por ejemplo, el predicado x ≤ y es r.p. ya que α(x−̇y).




                                      16 / 59
~~~~

## Página 17

[Ver página en el PDF](teorica-HALT.pdf#page=17)

~~~~text
Predicados en las clases CRP
   Teorema
   Sea C una clase CRP. Si p y q son predicados en C entonces ¬p, p ∧ q y
   p ∨ q están en C.

   Demostración.
     I   ¬p se define como α(p)
     I   p ∧ q se define como p · q
     I   p ∨ q se define como ¬(¬p ∧ ¬q)


   Corolario
   Si p y q son predicados r.p., entonces también lo son los predicados ¬p,
   p∨q y p∧q

   Corolario
   Si p y q son predicados totales Turing computables entonces también lo
   son los predicados ¬p, p ∨ q y p ∧ q
                                      17 / 59
~~~~

## Página 18

[Ver página en el PDF](teorica-HALT.pdf#page=18)

~~~~text
Definición por casos (2) en las clases CRP


   Teorema
   Sea C una clase CRP. Sean h, g : Nn → N funciones en C y sea
   p : Nn → {0, 1} un predicado en C. La función
                                    (
                                      g(x1 , . . . , xn ) si p(x1 , . . . , xn )
             f (x1 , . . . , xn ) =
                                      h(x1 , . . . , xn ) si no

   está en C.

   Demostración.
   f (x1 , . . . , xn ) =
   g(x1 , . . . , xn ) · p(x1 , . . . , xn ) + h(x1 , . . . , xn ) · α(p(x1 , . . . , xn ))




                                                  18 / 59
~~~~

## Página 19

[Ver página en el PDF](teorica-HALT.pdf#page=19)

~~~~text
Definición por casos (m + 1) en las clases CRP



   Teorema
   Sea C una clase CRP. Sean g1 , . . . , gm , h : Nn → N funciones en C y sean
   p1 , . . . , pm : Nn → {0, 1} predicados mutuamente excluyentes en C.
   La función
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




                                          19 / 59
~~~~

## Página 20

[Ver página en el PDF](teorica-HALT.pdf#page=20)

~~~~text
Sumatorias y productorias (desde 0) en las clases CRP


   Teorema
   Sea C una clase CRP. Si f : Nn+1 → N está en C entonces también están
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



                                               20 / 59
~~~~

## Página 21

[Ver página en el PDF](teorica-HALT.pdf#page=21)

~~~~text
Sumatorias y productorias (desde 1) en las clases CRP

   Teorema
   Sea C una clase CRP. Si f : Nn+1 → N está en C entonces también están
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

                                               21 / 59
~~~~

## Página 22

[Ver página en el PDF](teorica-HALT.pdf#page=22)

~~~~text
Cuantificadores acotados en las clases CRP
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

                                               22 / 59
~~~~

## Página 23

[Ver página en el PDF](teorica-HALT.pdf#page=23)

~~~~text
Cuantificadores acotados (con ≤) en las clases CRP
   Teorema
   Sea p : Nn+1 → {0, 1} un predicado perteneciente a una clase CRP C.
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

                                                 23 / 59
~~~~

## Página 24

[Ver página en el PDF](teorica-HALT.pdf#page=24)

~~~~text
Cuantificadores acotados (con <) en las clases CRP



   Teorema
   Sea p : Nn+1 → {0, 1} un predicado perteneciente a una clase CRP C.
   Los siguientes predicados también están en C:

                                  (∀t)<y p(t, x1 , . . . , xn )

                                  (∃t)<y p(t, x1 , . . . , xn )


   Demostración.
   (∀t)<y p(t, x1 , . . . , xn ) sii (∀t)≤y (t = y ∨ p(t, x1 , . . . , xn ))
   (∃t)<y p(t, x1 , . . . , xn ) sii (∃t)≤y (t 6= y ∧ p(t, x1 , . . . , xn ))




                                              24 / 59
~~~~

## Página 25

[Ver página en el PDF](teorica-HALT.pdf#page=25)

~~~~text
Más ejemplos de funciones recursivas primitivas




    I   y|x sii y divide a x. Se define como

                                   (∃t)≤x y · t = x

        Notar que con esta definición 0|0.
    I   primo(x) sii x es primo.




                                      25 / 59
~~~~

## Página 26

[Ver página en el PDF](teorica-HALT.pdf#page=26)

~~~~text
Minimización acotada en las clases CRP
   Sea p : Nn+1 → {0, 1} un predicado de una clase CRP C.
                                              y
                                              X u
                                                Y
                   g(y, x1 , . . . , xn ) =               α(p(t, x1 , . . . , xn ))
                                              u=0 t=0

   ¿ Qué hace g?
   Supongamos que existe un t ≤ y tal que p(t, x1 , . . . , xn ) es verdadero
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
     I  entonces g(y, x1 , . . . , xn ) es el mínimo t ≤ y tal que p(t, x1 , . . . , xn )
        es verdadero
   Si no existe tal t, g(y, x1 , . . . , xn ) = y + 1
                                                26 / 59
~~~~

## Página 27

[Ver página en el PDF](teorica-HALT.pdf#page=27)

~~~~text
Minimización acotada en las clases CRP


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
   Sea p : Nn+1 → {0, 1} un predicado de una clase CRP C. La función

                                  mı́n p(t, x1 , . . . , xn )
                                  t≤y

   también está en C.



                                            27 / 59
~~~~

## Página 28

[Ver página en el PDF](teorica-HALT.pdf#page=28)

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

                                           28 / 59
~~~~

## Página 29

[Ver página en el PDF](teorica-HALT.pdf#page=29)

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




                                      29 / 59
~~~~

## Página 30

[Ver página en el PDF](teorica-HALT.pdf#page=30)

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
                                         30 / 59
~~~~

## Página 31

[Ver página en el PDF](teorica-HALT.pdf#page=31)

~~~~text
Codificación de secuencias

   El número de Gödel de la secuencia de números naturales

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



                                            31 / 59
~~~~

## Página 32

[Ver página en el PDF](teorica-HALT.pdf#page=32)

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




                                                  32 / 59
~~~~

## Página 33

[Ver página en el PDF](teorica-HALT.pdf#page=33)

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
                                          33 / 59
~~~~

## Página 34

[Ver página en el PDF](teorica-HALT.pdf#page=34)

~~~~text
En resumen: codificación y decodificación de pares y secuencias


    Teorema (Codificación de pares)
     I   `(hx, yi) = x, r(hx, yi) = y
     I   z = h`(z), r(z)i
     I   `(z), r(z) ≤ z
     I   la codificación y observadores de pares son r.p.

    Teorema (Codificación de secuencias)
                               (
                                ai   si 1 ≤ i ≤ n
     I [a1 , . . . , an ][i] =
                                0    si no
     I   si n ≥ |x| entonces [x[1], . . . , x[n]] = x
     I   la codificación y observadores de secuencias son r.p.


                                           34 / 59
~~~~

## Página 35

[Ver página en el PDF](teorica-HALT.pdf#page=35)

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




                                           35 / 59
~~~~

## Página 36

[Ver página en el PDF](teorica-HALT.pdf#page=36)

~~~~text
Funciones computables

   Definición
   Una función parcial es parcial computable si se puede obtener a partir de
   las funciones iniciales por un número finito de aplicaciones de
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

                                                36 / 59
~~~~

## Página 37

[Ver página en el PDF](teorica-HALT.pdf#page=37)

~~~~text
S++

 Usaremos variables en N, Y, X1 , Z1 , X2 , Z2 , . . . , Xk , Zk
 donde Y es variable de salida, las Xi sin de entrada y las Zi son
 auxiliares.
 Damos un lenguaje de programación S++ con 4 de instrucciones:
   I   V ++
   I   V −−
   I   while (V 6= 0) do {
           P
       }
   I   pass

 Observar que pass no tiene ninguna variable. Mientras que V + +,
 V − − y la condición de while (V 6= 0) { tienen exactamente una
 variable V . Tenemos que P es una lista de instrucciones, seguida de }


                                   37 / 59
~~~~

## Página 38

[Ver página en el PDF](teorica-HALT.pdf#page=38)

~~~~text
Estados

   Un estado de un programa P es una lista de igualdades de la forma
   V = m (donde V es una variable y m es un número) tal que
     I   hay una igualdad para cada variable que se usa en P
     I   no hay dos igualdades para la misma variable
   Por ejemplo, para P :
   while (X 6= 0) do {
       X −−
       Y ++
   }
   Son estados de P :
     I   X = 3, Y = 1
     I   X = 2, Y = 1



                                      38 / 59
~~~~

## Página 39

[Ver página en el PDF](teorica-HALT.pdf#page=39)

~~~~text
Descripción instantánea




   Supongamos que el programa P tiene longitud n.
   Para un estado σ de P y un i ∈ {1, . . . , n + 1},
     I   el par (i, σ) es una descripción instantánea de P
     I   (i, σ) se llama terminal si i = n + 1




                                       39 / 59
~~~~

## Página 40

[Ver página en el PDF](teorica-HALT.pdf#page=40)

~~~~text
Descripción instantánea
   Para un (i, σ) no terminal, podemos definir su sucesor (j, τ ) como:
   Si la i-ésima instrucción de P es V + +.
     I   j =i+1
     I   τ tiene las mismas igualdades que σ, salvo que V = m se reemplaza
         por V = m + 1
   Si la i-ésima instrucción de P es V − −.
     I   j =i+1
     I   τ tiene las mismas igualdades que σ, salvo que V = m se reemplaza
         por V = máx{m − 1, 0}
   Si la i-ésima instrucción de P es while (V 6= 0) do {R}, donde R tiene
   r instrucciones,
     I   si σ tiene V = 0 entonces j = i + r + 1 y τ tiene las mismas
         igualdades que σ ;
     I   si σ tiene V = m para m 6= 0 entonces j = i y τ es el estado de la
         configuración terminal de R que se obtiene a partir de la
         configuración inicial para R determinada por la primera instrucción
         de R y el estado σ.
                                      40 / 59
~~~~

## Página 41

[Ver página en el PDF](teorica-HALT.pdf#page=41)

~~~~text
Cómputos




  Un cómputo de un programa P a partir de una descripción instantánea
  d1 es una lista
                            d1 , d2 , . . . , dk
  de descripciones instantáneas de P tal que
    I   di+1 es sucesor de di para i ∈ {1, 2, . . . , k − 1}
    I   dk es terminal




                                        41 / 59
~~~~

## Página 42

[Ver página en el PDF](teorica-HALT.pdf#page=42)

~~~~text
Estados y descripciones iniciales


   Sea P un programa y sean r1 , . . . , rm números dados.
     I   el estado inicial de P para r1 , . . . , rm es el estado σ1 , que tiene

              X1 = r1     ,   X2 = r2     ,     ...      ,   Xm = rm   ,   Y =0

         junto con
                                              V =0
         para cada variable V que aparezca en P y no sea X1 , . . . , Xm , Y
     I   la descripción inicial de P para r1 , . . . , rm es

                                              (1, σ1 )




                                          42 / 59
~~~~

## Página 43

[Ver página en el PDF](teorica-HALT.pdf#page=43)

~~~~text
                      (m)
Las funciones ΨP (r1 , . . . , rm )
   Sea P un programa y sean
     I r1 , . . . , rm números dados
     I σ1 el estado inicial

   Hay dos posibilidades:

   Definition
   Si hay un cómputo de P d1 , . . . , dk tal que d1 = (1, σ1 ) entonces
            (m)
          ΨP (r1 , . . . , rm ) = Y, donde Y es la variable de salida en dk .
                    (m)
   Decimos que ΨP (r1 , . . . , rm ) está definido, escribimos
    (m)
   ΨP (r1 , . . . , rm ) ↓.
   Si no hay tal cómputo: existe una secuencia infinita d1 , d2 , d3 , . . . donde
     I   d1 = (1, σ1 ).
     I   di+1 es sucesor de di .
                    (m)
   Decimos que ΨP (r1 , . . . , rm ) está indefinido, escribimos
    (m)
   ΨP (r1 , . . . , rm ) ↑
                                         43 / 59
~~~~

## Página 44

[Ver página en el PDF](teorica-HALT.pdf#page=44)

~~~~text
Teorema
Una función parcial f : Nm → N es parcialmente computable sii existe un
programa P en S++ tal que para todo (r1 , . . . , rm ) ∈ Nm ,
                                           (m)
                     f (r1 , . . . , rm )=ΨP (r1 , . . . , rm )

La igualdad (del meta-lenguaje) es verdadera si
  I   los dos lados están definidos y tienen el mismo valor o
  I   los dos lados están indefinidos
Para demostrarlo debemos ver que S++ permite definir todas las
funciones parcialmente computables. Debemos ver que podemos definir
en S++ las funciones iniciales, composición, recursión primitiva ,
minimización acotada y no acotada.




                                       44 / 59
~~~~

## Página 45

[Ver página en el PDF](teorica-HALT.pdf#page=45)

~~~~text
Minimización no acotada



   Teorema
   Si p : Nn+1 → {0, 1} es un predicado computable entonces

                                mı́n p(t, x1 , . . . , xn )
                                  t

   se define en S++ .

   Demostración.
   El siguiente programa computa mı́n p(t, x1 , . . . , xn ):
                                         t
   while p(Y, X1 , . . . , Xn ) 6= 1 do { Y + + }




                                             45 / 59
~~~~

## Página 46

[Ver página en el PDF](teorica-HALT.pdf#page=46)

~~~~text
Clausura por composición

   Asumamos que X ← Y . X ← f (Y, Z) ya las tenemos definidas

   Teorema
   Si h se obtiene a partir de las funciones (parciales) computables
   f, g1 , . . . , gk por composición entonces h se define en S++ .

   Demostración.
   El siguiente programa computa h:

                                   Z1 ← g1 (X1 , . . . , Xn )
                                       ..
                                        .
                                   Zk ← gk (X1 , . . . , Xn )
                                   Y ← f (Z1 , . . . , Zk )

   Si f, g1 , . . . , gk son totales entonces h es total.


                                           46 / 59
~~~~

## Página 47

[Ver página en el PDF](teorica-HALT.pdf#page=47)

~~~~text
Clausura por recursión primitiva


   Teorema
   Si h se obtiene a partir de g por recursión primitiva y g es computable
   entonces h se define en S++ .

   Demostración.
   El siguiente programa computa h:
                              Y ←k
                                while X 6= 0 do {
                                Y ← g(Y, Z)
                                Z ++
                                 X −− }
   Si g es total entonces h es total.



                                     47 / 59
~~~~

## Página 48

[Ver página en el PDF](teorica-HALT.pdf#page=48)

~~~~text
Teorema
La clase de funciones parcialmente computables es una clase CRP.

Demostración.
Ya vimos que la clase de funciones computables está cerrada por
composición y recursión primitiva Veamos que las funciones iniciales son
computables:
  I   s(x) = x + 1 se computa con el programa
                                     Y ←X +1
  I   n(x) = 0 se computa con el programa vacío
  I   uni (x1 , . . . , xn ) = xi se computa con el programa
                                      Y ← Xi




                                      48 / 59
~~~~

## Página 49

[Ver página en el PDF](teorica-HALT.pdf#page=49)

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


¡Siempre computamos la misma clase de funciones!
                                     49 / 59
~~~~

## Página 50

[Ver página en el PDF](teorica-HALT.pdf#page=50)

~~~~text
Tipos de datos en S++



    I   vimos que el único tipo de dato en S++ son los naturales
    I   sin embargo podemos simular otros tipos. Por ejemplo,
          I tipo bool: lo representamos con el 1 (verdadero) y el 0 (falso)
          I tipo par de números naturales: la codificación y decodificación de
            pares son funciones primitivas recursivas
          I tipo entero: podría ser codificada con un par



                                     hbool, número naturali

          I   tipo secuencias finitas de números naturales: la codificación y
              decodificación de secuencias son funciones primitivas recursivas
    I   ahora vamos a ver como simular el tipo programa en S++




                                         50 / 59
~~~~

## Página 51

[Ver página en el PDF](teorica-HALT.pdf#page=51)

~~~~text
Codificación de programas en S++



   Recordemos que las instrucciones de S++ eran:
    1. V + +
    2. V − −
    3. while (V 6= 0) do {P }
    4. pass

   Observar que pass no tiene ninguna variable. Mientras que V + +,
   V − − y la condición de while (V 6= 0) { tienen exactamente una
   variable V . Tenemos que P es una lista de instrucciones, seguida de }




                                     51 / 59
~~~~

## Página 52

[Ver página en el PDF](teorica-HALT.pdf#page=52)

~~~~text
Codificación de variables de S++


   Ordenamos las variables:

                         Y, X1 , Z1 , X2 , Z2 , X3 , Z3 , . . .

   Escribimos #(V ) para la posición que ocupa la variable V en la lista.

   Por ejemplo,
     I   #(Y ) = 0
     I   #(X1 ) = 1
     I   #(Z1 ) = 2
     I   #(X2 ) = 3




                                         52 / 59
~~~~

## Página 53

[Ver página en el PDF](teorica-HALT.pdf#page=53)

~~~~text
Codificación de instrucciones de S++


   Definimos la función primitiva recursiva # : expresiones de S++ → N
        #(pass ) = 0
        #(I) = ha, bi + 1, para I 6= pass
   donde
   a = #(V ) donde V es la variable mencionada en I,
     si V es variable de salida Y , #(Y ) = 0
     si V es variable de entrada Xi , #(Xi ) = 2i − 1
     si V es variable local Zi , #(Zi ) = 2i
     b = 0 si I es V + +
     b = 1 si I es V − −
     b = #(P ) + 2 si I es while V 6= 0 do {P }

   Todo número x representa a una única instrucción I.




                                    53 / 59
~~~~

## Página 54

[Ver página en el PDF](teorica-HALT.pdf#page=54)

~~~~text
Codificación de programas en S++




   Un programa P es una lista (finita) de instrucciones I1 , . . . , Ik

   Codificamos al programa P con

                           #(P ) = [#(I1 ), . . . , #(Ik )]

   Prohibimos los programas que terminan con la instrucción pass y con
   esto cada número representa a un único programa.




                                        54 / 59
~~~~

## Página 55

[Ver página en el PDF](teorica-HALT.pdf#page=55)

~~~~text
Hay más funciones N → N que números naturales
   Teorema (Cantor)
   El conjunto de las funciones (totales) N → N no es numerable.

   Demostración.
   Supongamos que lo fuera. Las enumero: f0 , f1 , f2 . . .
               valores de f0   =     f0 (0)   f0 (1)   f0 (2)   f0 (3)   ...
               valores de f1   =     f1 (0)   f1 (1)   f1 (2)   f1 (3)   ...
               valores de f2   =     f2 (0)   f2 (1)   f2 (2)   f2 (3)   ...
                     ..
                      .
               valores de fk   =     fk (0)   fk (1)   fk (2)   fk (3)   ...
                      ..                                                 ..
                       .                                                    .
   Defino la siguiente función g : N → N

                                   g(x) = fx (x) + 1.

   Para todo k, fk 6= g (en particular difieren en el punto k). Entonces g no
   está listada. Absurdo: f0 , f1 , f2 . . . era una enumeración de todas las
   funciones N → N.                         55 / 59
~~~~

## Página 56

[Ver página en el PDF](teorica-HALT.pdf#page=56)

~~~~text
Hay funciones no computables




    I   hay una cantidad no numerable de funciones N → N
    I   o sea, hay más funciones N → N que números naturales
    I   hay tantos programas como números naturales
    I hay tantas funciones computables como números naturales
    I tiene que haber funciones N → N no computables
      Pero ¿qué ejemplo concreto tenemos?




                                   56 / 59
~~~~

## Página 57

[Ver página en el PDF](teorica-HALT.pdf#page=57)

~~~~text
El problema de la detención (Halting problem)


   HALT(x, y) : N2 → {0, 1} es verdadero sii el programa con número y y
   entrada x no se indefine,
                                    (
                                                (1)
                                      1 si ΨP (x) ↓
                       HALT(x, y) =
                                      0 si no
   donde P es el único programa tal que #(P ) = y.

   Ejemplo:
   Supongamos programa P busca incrementalmente el primer numero par
   que no es la suma de dos primos. Sea #(P ) = e.
   ¿Cuánto vale HALT(x, e)?

   HALT(x, e) = 1 sii ΨP (x) ↓      sii       la conjetura de Goldbach es falsa




                                    57 / 59
~~~~

## Página 58

[Ver página en el PDF](teorica-HALT.pdf#page=58)

~~~~text
HALT  no es computable
  Supongamos #(P ) = e.
                  
                      1   si   ΨP (x) ↓,
   HALT(x, e) =
                      0   si   ΨP (x) ↑

   Teorema (Turing, 1936)
   HALT no es computable.

   Demostración.
   Supongamos que HALT es computable. Construimos el siguiente programa:

               Programa P       while HALT(X, X) 6= 0 do {pass }

   Supongamos que #(P ) = e. Entonces, por el programa P escrito en azul,
                                (
                                 ↑ si HALT(x, x) = 1
                      ΨP (x) =
                                 0 si no

   Entonces

               HALT(x, e) = 1    sii   ΨP (x) ↓      sii   HALT(x, x) 6= 1

   e está fijo pero x es variable. Llegamos a un absurdo con x = e.
                                           58 / 59
~~~~

## Página 59

[Ver página en el PDF](teorica-HALT.pdf#page=59)

~~~~text
Diagonalización
   En general, sirve para definir una función distinta a muchas otras.

   En el caso de HALT(x, y),
     I sea Pi el programa con número i

     I supongo que HALT(x, y) es computable

     I defino una función f computable
     I núcleo de la demostración: ver que f ∈
                                            / {ΨP0 , ΨP1 , ΨP2 , . . . }
           I   para esto, me aseguro que f (x) 6= ΨPx (x), en particular:


                                                    ΨP0 (0)      ΨP0 (1)   ΨP0 (2)   ...

               f (x) ↓ sii ΨPx (x) ↑                ΨP1 (0)      ΨP1 (1)   ΨP1 (2)   ...

                                                    ΨP2 (0)      ΨP2 (1)   ΨP2 (2)   ...


     I   ¡pero f era computable! Absurdo: tenía que estar en

                                   {ΨP0 , ΨP1 , ΨP2 , . . . }.
                                          59 / 59
~~~~
