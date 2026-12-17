# Indecidibilidad, universalidad y conjuntos c.e. — transcripción

[PDF original](teorica-indecibilitad.pdf) · [Resumen](teorica-indecibilitad.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](teorica-indecibilitad.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

                                  Clase Teórica



                         Segundo Cuatrimestre 2024



Bibliografía
Introduction to Automata Theory, Languages and Computation, J. Hopcroft, R.
Motwani, J. Ullman, Second Edition, Addison Wesley, 2001. Capítulo 8 y 9.

Computability, Complexity, and Languages: Fundamentals of Theoretical ... By Martin
Davis, Ron Sigal, Elaine J. Weyuker, Second Ediiton, Morgan Kaufmann, 1994



                                       1 / 37
~~~~

## Página 2

[Ver página en el PDF](teorica-indecibilitad.pdf#page=2)

~~~~text
Tesis de Church

   Hay muchos modelos de cómputo.
   Está probado que tienen el mismo poder que S
     I   C
     I   Java
     I   Haskell
     I   máquinas de Turing
     I   ...

   Tesis de Church.Todos los algoritmos para computar en los naturales se
   pueden programar en S .

   Entonces, el problema de la detención dice
         no hay algoritmo para decidir la verdad o falsedad de HALT(x, y)



                                      2 / 37
~~~~

## Página 3

[Ver página en el PDF](teorica-indecibilitad.pdf#page=3)

~~~~text
Universalidad

   Para cada n > 0 definimos

    Φ(n) (x1 , . . . , xn , e)   =   salida del programa e con entrada x1 , . . . , xn
                                       (n)
                                 =   ΨP (x1 , . . . , xn )   donde #(P ) = e


   Teorema
   Para cada n > 0 la función Φ(n) es parcial computable.

   Observar que el programa para Φ(n) es un intérprete de programas.
   Se trata de un programa que interpreta programas (representados por
   números).

   Para demostrar el teorema, construimos el programa Un que
   computa Φ(n) .


                                              3 / 37
~~~~

## Página 4

[Ver página en el PDF](teorica-indecibilitad.pdf#page=4)

~~~~text
Idea de Un

   Un es un programa que computa

    Φ(n) (x1 , . . . , xn , e)   =   salida del programa e con entrada x1 , . . . , xn
                                       (n)
                                 =   ΨP (x1 , . . . , xn )   donde #(P ) = e

   Un necesita
     I   averiguar quién es P (decodifica e)
     I   llevar cuenta de los estados de P en cada paso
           I parte del estado inicial de P cuando la entrada es x1 , . . . , xn
           I codifica los estados con listas
           I por ejemplo Y = 0, X = 2, X = 1 lo codifica como [0, 2, 0, 1] = 63
                                    1        2

   En el código de Un
     I   K indica el número de instrucción de P que se está por ejecutar
     I   S describe el estado de P en cada momento


                                              4 / 37
~~~~

## Página 5

[Ver página en el PDF](teorica-indecibilitad.pdf#page=5)

~~~~text
Inicialización



           //    entrada = x1 , . . . , xn , e
           //    #(P ) = e = [i1 , . . . , im ] − 1
                 Z ← Xn+1 + 1
           //    Z = [i1 , . . . , im ]
                      Yn
                 S←        (p2j )Xj
                        j=1
           //    S = [0, X1 , 0, X2 , . . . , 0, Xn ] es el estado inicial
                 K←1
           //    la primera instrucción de P a analizar es la 1




                                          5 / 37
~~~~

## Página 6

[Ver página en el PDF](teorica-indecibilitad.pdf#page=6)

~~~~text
Caso V + +




       //    S codifica el estado, K es el número de instrucción
       //    Z = [i1 , . . . , im ], iK = ha, bi + 1,
       //    R es el primo para la variable V que aparece en iK
       //    se trata de V + +
             S ←S·R
       //    S = nuevo estado de P (suma 1 a V )
             K ←K +1




                                 6 / 37
~~~~

## Página 7

[Ver página en el PDF](teorica-indecibilitad.pdf#page=7)

~~~~text
Caso V − −




       //    S codifica el estado, K es el número de instrucción
       //    Z = [i1 , . . . , im ], iK = ha, bi + 1
       //    R es el primo para la variable V que aparece en iK
       //    se trata de V − − con V 6= 0
             S ← S div P
       //    S=nuevo estado de P (resta 1 a V )
             K ←K +1




                                 7 / 37
~~~~

## Página 8

[Ver página en el PDF](teorica-indecibilitad.pdf#page=8)

~~~~text
Caso while




             8 / 37
~~~~

## Página 9

[Ver página en el PDF](teorica-indecibilitad.pdf#page=9)

~~~~text
Caso pass




       //   S codifica el estado, K es el número de instrucción
       //   Z = [i1 , . . . , im ], iK = 0
       //   la instrucción no cambia el estado
            K ←K +1




                                     9 / 37
~~~~

## Página 10

[Ver página en el PDF](teorica-indecibilitad.pdf#page=10)

~~~~text
Devolución del resultado




       //    S codifica el estado final de P
       //    sale del ciclo principal
             Y ← S[1]
       //    Y = el valor que toma la variable Y de P al terminar




                                    10 / 37
~~~~

## Página 11

[Ver página en el PDF](teorica-indecibilitad.pdf#page=11)

~~~~text
Φ(x1 , . . . , xn , e) = ΨP (x1 , . . . xn ), donde e = #(P )
     Z ← Xn+1 + 1
            n
            Y
     S←         (primo2i )Xi
            i=1

     K←1
     while (0 ≤ K ≤ |Z|)do {
         I ← Z[K]
         if (I 6= 0){
           if (r(I) = 0){S ← Sprimo(`(I))}           suma
           if (r(I) = 1){S ← máx(1, S/primo(`(I))) }       resta
           if r(I) ≥ 2{
                  while (S[`(I)] 6= 0)do {S ← Φ(S, g(r(I), n))}
     g(x, n) es el codigo de programa x pero adaptado para recibir una secuencia
     de 2n+1 variables y devolver una secuencia de 2n+1 variables
         K ++
     }
     Y ← S[1]
                                           11 / 37
~~~~

## Página 12

[Ver página en el PDF](teorica-indecibilitad.pdf#page=12)

~~~~text
Step Counter


   Definimos

   STP(n) (x1 , . . . , xn , e, t)   sii    el programa e termina en
                                            t o menos pasos con entrada x1 , . . . , xn
                                     sii    hay un cómputo del programa e
                                            de longitud ≤ t + 1, comenzando
                                            con la entrada x1 , . . . , xn


   Teorema
   Para cada n > 0, el predicado STP(n) (x1 , . . . , xn , e, t) es r.p.




                                           12 / 37
~~~~

## Página 13

[Ver página en el PDF](teorica-indecibilitad.pdf#page=13)

~~~~text
Snapshot


   Definimos

      SNAP(n) (x1 , . . . , xn , e, t)   =   representación de la configuración
                                             instantánea del programa e
                                             con entrada x1 , . . . , xn en el paso t

   La configuración instantánea se representa como

               hnúmero de instrucción, lista representando el estadoi



   Teorema
   Para cada n > 0, la función SNAP(n) (x1 , . . . , xn , e, t) es r.p.



                                             13 / 37
~~~~

## Página 14

[Ver página en el PDF](teorica-indecibilitad.pdf#page=14)

~~~~text
Teorema de la Forma Normal
   Teorema
   Sea f : Nn → N una función parcial computable. Entonces existe un
   predicado r.p. R : Nn+1 → N tal que
                                                                      
                   f (x1 , . . . , xn ) = l mı́n R(x1 , . . . , xn , z)
                                              z


   Demostración.
   Sea e el número de algún programa para f (x1 , . . . , xn ).
   Recordar que la configuración instantánea se representa como
              hnúmero de instrucción, lista representando el estadoi
   El siguiente predicado R(x1 , . . . , xn , z) es el buscado:

                         STP(n) (x1 , . . . , xn , e, r(z)) ∧
                                                              
                   l(z) = r SNAP(n) (x1 , . . . , xn , e, r(z)) [1]
                          |                   {z               }
                           estado final de e con entrada x1 , . . . , xn
                           |                         {z                    }
                            valor de la variable Y en ese estado final
                                           14 / 37
~~~~

## Página 15

[Ver página en el PDF](teorica-indecibilitad.pdf#page=15)

~~~~text
Teorema del Parámetro
   Hay un programa Px2 para la función fx2 (x1 ) = f (x1 , x2 )
   La transformación (x2 , #(P )) 7→ #(Px2 ) es r.p., es decir, existe una
   función S : N2 → N r.p. tal que dado x2 e y = #(P ) calcula #(Px2 ):
                                                                     
                                    x2        |y+1|
                                    Y          Y             (y+1)[j]
         S(x2 , y) = 2109 · 3110 ·    p26
                                        j+2 ·       pj+x2 +2          −1
                                           j=1                  j=1


   Teorema
   Hay una función r.p. S : N2 → N tal que
                                                          (1)
                               Φ(2)
                                y (x1 , x2 ) = ΦS(x2 ,y) (x1 ).

   Teorema
                                                      n
   Para cada n, m > 0 hay una función r.p. inyectiva Sm : Nn+1 → N tal
   que
                                                                (m)
        Φy(n+m) (x1 , . . . , xm , u1 , . . . , un ) = ΦS n (u1 ,...,un ,y) (x1 , . . . , xm )
                                                                 m


                                                15 / 37
~~~~

## Página 16

[Ver página en el PDF](teorica-indecibilitad.pdf#page=16)

~~~~text
Programas autoreferentes




    I   en la demostración del Halting Problem construimos un programa P
        que, cuando se ejecuta con su mismo número de programa (es decir,
        #(P )), evidencia una contradicción
    I   en general, los programas pueden dar por supuesto que conocen su
        mismo número de programa
    I   pero si un programa P conoce su número de programa, podría, por
        ejemplo, devolver su mismo número, es decir, #(P )




                                    16 / 37
~~~~

## Página 17

[Ver página en el PDF](teorica-indecibilitad.pdf#page=17)

~~~~text
Teorema de la Recursión
   Teorema
   Si g : Nn+1 → N es parcial computable, existe un e tal que

                           Φ(n)
                            e (x1 , . . . , xn ) = g(e, x1 , . . . , xn )



   Demostración.
   Sea Sn1 la función del Teorema del Parámetro:
                                                             (n)
                    Φ(n+1)
                     y     (x1 , . . . , xn , u) = ΦS 1 (u,y) (x1 , . . . , xn ).
                                                              n


   La función (x1 , . . . , xn , v) 7→ g(Sn1 (v, v), x1 , . . . , xn ) es parcial
   computable, de modo que existe d tal que
                                                               (n+1)
                 g(Sn1 (v, v), x1 , . . . , xn )     =       Φd        (x1 , . . . , xn , v)
                                                              (n)
                                                     =       ΦS 1 (v,d) (x1 , . . . , xn )
                                                               n


   d está fijo; v es variable. Elegimos v = d y e = Sn1 (d, d).
                                                   17 / 37
~~~~

## Página 18

[Ver página en el PDF](teorica-indecibilitad.pdf#page=18)

~~~~text
Teorema de la Recursión

   Corolario
   Si g : Nn+1 → N es parcial computable, existen infinitos e tal que

                      Φ(n)
                       e (x1 , . . . , xn ) = g(e, x1 , . . . , xn )



   Demostración.
   En la demostración del teorema anterior, existen infinitos d tal que
                         (n+1)
                       Φd        = g(Sn1 (v, v), x1 , . . . , xn ).

   v 7→ Sn1 (v, v) es inyectiva de modo que existen infinitos

                                    e = Sn1 (d, d).




                                          18 / 37
~~~~

## Página 19

[Ver página en el PDF](teorica-indecibilitad.pdf#page=19)

~~~~text
Quines




   Un quine es un programa que cuando se ejecuta, devuelve como salida el
   mismo programa.

   Por ejemplo:

   char*f="char*f=%c%s%c;main()
   {printf(f,34,f,34,10);}%c";
   main(){printf(f,34,f,34,10);}




                                    19 / 37
~~~~

## Página 20

[Ver página en el PDF](teorica-indecibilitad.pdf#page=20)

~~~~text
Quines

   ¿Existe e tal que Φe (x) = e?

   Sí, el programa vacío tiene numero 0 y computa la función constante 0,
   es decir, Φ0 (x) = 0.


   Proposición
   Hay infinitos e tal que Φe (x) = e.

   Demostración.
   Considerar la función g : N2 → N, g(z, x) = z.
   Aplicando el Teorema de la Recursión, existen infinitos e tal que

                              Φe (x) = g(e, x) = e.




                                         20 / 37
~~~~

## Página 21

[Ver página en el PDF](teorica-indecibilitad.pdf#page=21)

~~~~text
Quines

   No hay nada especial con que la salida del programa sea su propio número
   en el resultado anterior. Funciona para cualquier h parcial computable.

   ¿Existe e tal que Φe (x) = h(e)?


   Proposición
   Hay infinitos e tal que Φe (x) = h(e).

   Demostración.
   Considerar la función g : N2 → N, g(z, x) = h(z).
   Aplicando el Teorema de la Recursión, existen infinitos e tal que

                            Φe (x) = g(e, x) = h(e).




                                      21 / 37
~~~~

## Página 22

[Ver página en el PDF](teorica-indecibilitad.pdf#page=22)

~~~~text
Teorema del Punto Fijo


   Teorema
   Si f : N → N es computable, existe un e tal que Φf (e) = Φe .

   Demostración.
   Considerar la función g : N2 → N,

                              g(z, x) = Φf (z) (x).

   Aplicando el Teorema de la Recursión, existe un e tal que para todo x,

                         Φe (x) = g(e, x) = Φf (e) (x)




                                       22 / 37
~~~~

## Página 23

[Ver página en el PDF](teorica-indecibilitad.pdf#page=23)

~~~~text
Conjuntos en teoría de la computabilidad


   Cuando hablamos de un conjunto de naturales A pensamos siempre en la
   función característica de ese conjunto.
                                      (
                                        1 si x ∈ A
                              A(x) =
                                        0 si no

   Así, un conjunto puede ser:
     I   computable
     I   primitivo recursivo

   Teorema
   Sean A, B conjuntos de una clase PRC C. Entonces A ∪ B, A ∩ B y A
   están en C.



                                   23 / 37
~~~~

## Página 24

[Ver página en el PDF](teorica-indecibilitad.pdf#page=24)

~~~~text
Conjuntos computablemente enumerables
   Igual que con las funciones
     I   hay conjuntos computables, por ejemplo
                         ∅ , N , {p : p es primo}
     I hay conjuntos no computables, por ejemplo

                 {hx, yi : HALT(x, y)}        , {hx, hy, zii : Φx (y) = z}


   Definición
   Un conjunto A es computablemente enumerable (c.e.) cuando existe una
   función parcial computable g : N → N tal que
                           A = {x : g(x) ↓} = dom g
     I   podemos decidir algoritmicamente si un elemento sí pertenece a A,
         pero para elementos que no pertenecen a A, el algoritmo se indefine
     I   se llaman algoritmos de semi-decisión: resuelven una aproximación al
         problema de decidir la pertenencia de un elemento al conjunto A

                                         24 / 37
~~~~

## Página 25

[Ver página en el PDF](teorica-indecibilitad.pdf#page=25)

~~~~text
Propiedades de los conjuntos c.e.
   Un conjunto A es co-c.e. si A es c.e.

   Teorema
   Si A es computable entonces A es c.e.

   Demostración.
   Sea PA un programa para [la función característica de] A. Consideremos
   el siguiente programa P :

                       [C]      IF PA (X) = 0 GOTO C

   Tenemos                            (
                                       0 si x ∈ A
                             ΨP (x) =
                                       ↑ si no
   y por lo tanto
                               A = {x : ΨP (x) ↓}


                                     25 / 37
~~~~

## Página 26

[Ver página en el PDF](teorica-indecibilitad.pdf#page=26)

~~~~text
Propiedades de los conjuntos c.e.

    Teorema
    Si A y B son c.e. entonces A ∪ B y A ∩ B también son c.e.

    Demostración.
    Sean        A = {x : Φp (x) ↓}      ,         B = {x : Φq (x) ↓}
(A ∩ B) El siguiente programa R tiene como dominio a A ∩ B:
                                              Y ← Φp (x)
                                              Y ← Φq (x)
           En efecto, ΨR (x) ↓ sii Φp (x) ↓ y Φq (x) ↓.
(A ∪ B) El siguiente programa R0 tiene como dominio a A ∪ B:
                          [C]     IF STP(1) (X, p, T ) = 1 GOTO E
                                  IF STP(1) (X, q, T ) = 1 GOTO E
                                  T ←T +1
                                  GOTO C
           En efecto, ΨR0 (x) ↓ sii Φp (x) ↓ o Φq (x) ↓.
                                            26 / 37
~~~~

## Página 27

[Ver página en el PDF](teorica-indecibilitad.pdf#page=27)

~~~~text
Propiedades de los conjuntos c.e.
   Teorema
   A es computable sii A y A son c.e.

   Demostración.
  (⇒) si A es computable entonces A es computable
  (⇐) supongamos que A y A son c.e.

                 A = {x : Φp (x) ↓}         ,   A = {x : Φq (x) ↓}

       Consideremos P :
                      [C]    IF STP(1) (X, p, T ) = 1 GOTO F
                             IF STP(1) (X, q, T ) = 1 GOTO E
                             T ←T +1
                             GOTO C
                      [F ]   Y ←1

        Para cada x, x ∈ A o bien x ∈ A. Entonces ΨP computa A.
                                      27 / 37
~~~~

## Página 28

[Ver página en el PDF](teorica-indecibilitad.pdf#page=28)

~~~~text
Teorema de la enumeración



   Definimos

            Wn = {x : Φn (x) ↓} = dominio del n-ésimo programa


   Teorema
   Un conjunto A es c.e. sii existe un n tal que A = Wn .

   Existe una enumeración de todos los conjuntos c.e.

                               W0 , W1 , W2 , . . .




                                      28 / 37
~~~~

## Página 29

[Ver página en el PDF](teorica-indecibilitad.pdf#page=29)

~~~~text
Problema de la detención (visto como conjunto)
   Recordar que
                               Wn = {x : Φn (x) ↓}
   Definimos
                               K = {n : n ∈ Wn }
   Observar que
               n ∈ Wn    sii       Φn (n) ↓      sii         HALT(n, n)

   Teorema
   K es c.e. pero no computable.

   Demostración.
    I   la función n 7→ Φ(n, n) es parcial computable, de modo que K es
        c.e.
    I   supongamos que K fuera computable. Entonces K también lo sería.
        Luego existe un e tal que K = We . Por lo tanto

                    e∈K          sii    e ∈ We         sii      e∈K
                                       29 / 37
~~~~

## Página 30

[Ver página en el PDF](teorica-indecibilitad.pdf#page=30)

~~~~text
Más propiedades de los conjuntos c.e.

   Teorema
   Si A es c.e., existe un predicado r.p. R : N2 → N tal que

                            A = {x : (∃t) R(x, t)}


   Demostración.
   Sea A = We . Es decir,

                              A = {x : Φe (x) ↓}.

   Entonces x ∈ A cuando en algún tiempo t, el programa e con entrada x
   termina, es decir,

                        A = {x : (∃t) STP(1) (x, e, t)}
                                      |    {z        }
                                        R(x, t)


                                     30 / 37
~~~~

## Página 31

[Ver página en el PDF](teorica-indecibilitad.pdf#page=31)

~~~~text
Más propiedades de los conjuntos c.e.
   Teorema
   Si A 6= ∅ es c.e., existe una función r.p. f : N → N tal que

                           A = {f (0), f (1), f (2), . . . }

   Demostración.
   Por el teorema anterior, existe P r.p. tal que

                             A = {x : (∃t) P (x, t)}.

   Sea a ∈ A y definamos
                                   (
                                       l(u) si P (l(u), r(u))
                         f (u) =
                                       a    si no

     I   x ∈ A ⇒ existe t tal que P (x, t) ⇒ f (hx, ti) = x
     I   sea x tal que f (u) = x para algún u. Entonces x = a o bien u es de
         la forma u = hx, ti, con P (x, t). Luego x ∈ A.
                                           31 / 37
~~~~

## Página 32

[Ver página en el PDF](teorica-indecibilitad.pdf#page=32)

~~~~text
Más propiedades de los conjuntos c.e.
   Teorema
   Si f : N → N es parcial computable, A = {f (x) : f (x) ↓} es c.e.

   Demostración.
   Sea Φp = f . Definamos el programa Q
                                               Notar que ΨQ (X) ↓ si existen Z, T
                                               tal que
 [A]   IF STP(1) (Z, p, T ) = 0 GOTO B           I   Z≤T
       IF Φp (Z) = X GOTO E                      I   STP(1) (Z, p, T ) es verdadero (es
 [B]   Z ←Z +1                                       decir, el programa para f termina
       IF Z ≤ T GOTO A                               en T o menos pasos con entrada
       T ←T +1                                       Z)
       Z←0                                       I   X = f (Z)
                                                                  (
       GOTO A                                                         0 si x ∈ A
                                                       ΨQ (x) =
                                                                      ↑ si no
                                               Luego A es c.e.
                                     32 / 37
~~~~

## Página 33

[Ver página en el PDF](teorica-indecibilitad.pdf#page=33)

~~~~text
Caracterizaciones de los conjuntos c.e.

   Teorema
   Si A 6= ∅, son equivalentes:
     1. A es c.e.
    2. A es el rango de una función primitiva recursiva
    3. A es el rango de una función computable
    4. A es el rango de una función parcial computable

   Demostración.
        (1 ⇒ 2) Teorema de hoja 31
        (2 ⇒ 3) Trivial
        (3 ⇒ 4) Trivial
        (4 ⇒ 1) Teorema de hoja 32



                                    33 / 37
~~~~

## Página 34

[Ver página en el PDF](teorica-indecibilitad.pdf#page=34)

~~~~text
Teorema de Rice
   A ⊆ N es un conjunto de índices si existe una clase de funciones N → N
   parciales computables C tal que A = {x : Φx ∈ C}

   Teorema
   Si A es un conjunto de índices tal que ∅ 6= A 6= N, A no es computable.

   Demostración.
   Supongamos C tal que A = {x : Φx ∈ C} computable. Sean f ∈ C y
   g∈/ C funciones parciales computables.
   Sea h : N2 → N la siguiente función parcial computable:
                                    (
                                      g(x) si t ∈ A
                          h(t, x) =
                                      f (x) si no

   Por el Teorema de la Recursión, existe e tal que Φe (x) = h(e, x).
     I   e ∈ A ⇒ Φ e = g ⇒ Φe ∈
                              /C⇒e∈
                                  /A
     I   e∈
          / A ⇒ Φe = f ⇒ Φe ∈ C ⇒ e ∈ A
                                     34 / 37
~~~~

## Página 35

[Ver página en el PDF](teorica-indecibilitad.pdf#page=35)

~~~~text
Aplicaciones del Teorema de Rice



   El teorema da una fuente de conjuntos no computables:
    I   {x : Φx es total}
    I   {x : Φx es creciente}
    I   {x : Φx tiene dominio infinito}
    I   {x : Φx es primitiva recursiva}

   Todos son no computables porque todos son conjuntos de índices no
   triviales!




                                      35 / 37
~~~~

## Página 36

[Ver página en el PDF](teorica-indecibilitad.pdf#page=36)

~~~~text
Ejemplos de conjuntos no c.e.
    I K = {x : Φx (x) ↑} no es c.e.
         I K es c.e. de modo que si K lo fuera, K sería computable

    I T ot = {x : Φx es total} no es c.e.:
         I es una diagonalización simple. Supongamos que T ot es c.e.

         I existe f computable tal que T ot = {f (0), f (1), f (2), . . . }

         I entonces existe e tal que Φe (x) = Φ
                                                  f (x) (x) + 1
         I como Φe es total, e ∈ T ot. De modo que existe u tal que f (u) = e

         I Φ
             f (u) (x) = Φf (x) (x) + 1. Absurdo para x = u.
    I T ot = {x : Φx no es total} no es c.e.
         I parecido a lo que hicimos la clase pasada. Supongamos T ot c.e.

         I existe d tal que T ot = dom Φ
                                            d
         I definimos el siguiente programa P :


                          [C]     IF STP(1) (X, d, T ) = 1 GOTO E
                                  T ←T +1
                                    GOTO C
         I   sigue igual a lo que vimos la clase pasada
                                                    (
                              (2)                    ↑ Φx es total
                             ΨP (x, y) = g(x, y) =
                                                     0 si no
                                       36 / 37
~~~~

## Página 37

[Ver página en el PDF](teorica-indecibilitad.pdf#page=37)

~~~~text
Conjuntos más difíciles que el halting problem




    I   K = {x : Φx (x) ↓} no es computable
          I   pero K es c.e.
    I   T ot = {x : Φx es total} no es computable
          I   T ot no es c.e.
          I   T ot no es c.e.
    I   de alguna forma, T ot es más difícil que K
          I   esto se formaliza dentro de la teoría
          I   no hay tiempo para verlo en esta materia




                                        37 / 37
~~~~
