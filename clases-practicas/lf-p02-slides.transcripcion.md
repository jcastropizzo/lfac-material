# Autómatas finitos — transcripción

[PDF original](lf-p02-slides.pdf) · [Resumen](lf-p02-slides.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-p02-slides.pdf#page=1)

~~~~text
Autómatas finitos
Lenguajes formales, autómatas y computabilidad

DC-UBA

2do cuatrimestre 2024




                                                  1 / 36
~~~~

## Página 2

[Ver página en el PDF](lf-p02-slides.pdf#page=2)

~~~~text
Autómatas finitos

    • La clase pasada vimos sı́mbolos, alfabetos, cadenas y
      lenguajes
    • Hoy vamos a ver una máquina abstracta que nos
      permite reconocer lenguajes: los autómatas finitos
    • Estos reconocen exactamente una clase de lenguajes
      en particular: los lenguajes regulares




                     Jerarquı́a de Chomsky

    • Consumen cadenas sı́mbolo por sı́mbolo y mantienen
      un estado interno.
                                                              2 / 36
~~~~

## Página 3

[Ver página en el PDF](lf-p02-slides.pdf#page=3)

~~~~text
Ejercicio 1 - Repaso y definiciones

   Ejemplo motivador (Ej 1b de la práctica 1)


               L1 = {α | α ∈ {0, 1}∗ y |α|0 es par }
   Cadenas sobre Σ = {0, 1} con cantidad par de ceros.

   Ejemplos de cadenas:
      • Que pertenecen: 1, 00, 010, 00100010
      • Que no pertenecen: 0, 10010, 1110
   El autómata A1 que reconoce L1 es,
                           1                1
                                   0
                          qp                qi

                                   0
                                                         3 / 36
~~~~

## Página 4

[Ver página en el PDF](lf-p02-slides.pdf#page=4)

~~~~text
Seguimientos de cadenas




                            1         1
                                  0
                            qp        qi

                                  0

          0      1     0
    • qp −−→ qi −−→ qi −−→ qp ✓
         A1     A1     A1
          1      0      1
    • qp −−→ qp −−→ qi −−→ qi ✗
         A1     A1     A1




                                           4 / 36
~~~~

## Página 5

[Ver página en el PDF](lf-p02-slides.pdf#page=5)

~~~~text
Definición



   Autómata finito
   Un AFD es una tupla de la forma

                          A = ⟨Q, Σ, δ, q0 , F⟩,

   donde:
     • Q es un conjunto de estados
     • Σ es el alfabeto
     • δ : Q × Σ → Q es la función de transición
     • q0 es el estado inicial
     • F ⊆ Q es el conjunto de estados finales



                                                     5 / 36
~~~~

## Página 6

[Ver página en el PDF](lf-p02-slides.pdf#page=6)

~~~~text
Volviendo al ejemplo




  La tupla que describe a A1 es
                          Q        Σ         inicial   F
               A1 = ⟨{qp , qi }, {0, 1}, δ, qp , {qp }⟩
  y antes dimos una representación pictórica de δ, que más
  formalmente está dada por la siguiente tabla

                              δ    0    1
                              qp   qi   qp
                              qi   qp   qi




                                                                6 / 36
~~~~

## Página 7

[Ver página en el PDF](lf-p02-slides.pdf#page=7)

~~~~text
La tupla y los parciales

   Para los ejercicios alcanza con el dibujo para especificar δ,
   no es necesario que escriban la tabla. Pero, en especial en
   los parciales,

   ¡No olviden la tupla!




                                                                   7 / 36
~~~~

## Página 8

[Ver página en el PDF](lf-p02-slides.pdf#page=8)

~~~~text
Hay otros?

                    1                         1        1
                                                   0
                                 0
                    q0                        q1       q2

                                                   0
                     0
               r1           r2
           0                         0

      r0       11           11           r3

     0                                    0

      r7       11                        r4
                            11

           0                         0
               r6           r5
                        0                                   8 / 36
~~~~

## Página 9

[Ver página en el PDF](lf-p02-slides.pdf#page=9)

~~~~text
Configuraciones instantáneas

  ¿Cómo formalizamos que un autómata acepte una cadena?
    • Vamos a definir configuraciones instantáneas, una tupla
      compuesta por el estado actual y lo que resta de
      consumir de la cadena. Representan una foto del
      proceso de reconocimiento de una cadena en un
      instante dado.
    • Luego, el autómata va a transicionar entre
      configuraciones a medida que consume la cadena.
  Ejemplo: α = 010

         1               1
                 0                     (qp , 010) ⊢A1 (qi , 10)
        qp               qi                      ⊢A1 (qi , 0)
                                                 ⊢A1 (qp , λ)
                 0
                                                                  9 / 36
~~~~

## Página 10

[Ver página en el PDF](lf-p02-slides.pdf#page=10)

~~~~text
Formalizando

  Dado A = ⟨Q, Σ, δ, q0 , F⟩, definimos:
  Configuraciones instantáneas


                          (q, α) ∈ Q × Σ∗
  donde q es el estado actual y α es lo que resta por consumir
  de la cadena de entrada.
  ¿Cómo podemos formalizar la transición entre ellas?
  Podemos pasar de un estado a otro consumiendo un
  sı́mbolo solo si δ nos dice que existe tal transición
  Relación de transición entre configuraciones


               (qi , a.α) ⊢A (qj , α) ⇐⇒ δ(qi , a) = qj


                                                                 10 / 36
~~~~

## Página 11

[Ver página en el PDF](lf-p02-slides.pdf#page=11)

~~~~text
Pertenencia al lenguaje

  Con todo lo que vimos, ¿Se les ocurre cómo definir el
  lenguaje aceptado por un autómata?
  Lenguaje aceptado


            α ∈ L(A) ⇐⇒ ∃qf ∈ F | (q0 , α) ⊢∗A (qf , λ)

  α pertenece al lenguaje aceptado si partiendo de la
  configuración inicial (q0 , α) se puede consumir toda la
  cadena llegando a un estado final. Es decir, llegar a la
  configuración (qf , λ) con qf ∈ F.

  Recordatorio
  Recordemos que ⊢∗ quiere decir aplicar ⊢ cero o más veces.
  ¿Cuando necesitamos aplicarla cero veces? Cuando la
  entrada es λ.
                                                                11 / 36
~~~~

## Página 12

[Ver página en el PDF](lf-p02-slides.pdf#page=12)

~~~~text
Seguimientos de cadenas




                               1                  1
                                         0
                              qp                  qi

                                         0

    • (qp , 010) ⊢A1 (qi , 10) ⊢A1 (qi , 0) ⊢A1 (qp , λ) ✓
    • (qp , 101) ⊢A1 (qp , 01) ⊢A1 (qi , 1) ⊢A1 (qi , λ) ✗




                                                             12 / 36
~~~~

## Página 13

[Ver página en el PDF](lf-p02-slides.pdf#page=13)

~~~~text
Ejercicio 2


   Enunciado
   Cadenas sobre Σ = {0, 1} que comienzan con 01.

                      L2 = {01α | α ∈ {0, 1}∗ }


   ¿Qué tenemos que recordar? Si vimos un 0 y luego un 1
   Proponemos el siguiente autómata A2 para L2 ,

                        0                1
               q0               q1                q2        0,1

                                                       δ      0    1
 ¿Qué problema tiene?                                 q0     q1    ?
 ¡La función de transición está incompleta!         q1      ?   q2
                                                       q2     q2   q2
                                                                        13 / 36
~~~~

## Página 14

[Ver página en el PDF](lf-p02-slides.pdf#page=14)

~~~~text
Estado trampa

  Para que el autómata quede bien definido, vamos a
  completarlo con un estado trampa (o de error), al que van
  todas las transiciones no definidas y cicla sobre sı́ mismo
  con todos los sı́mbolos del alfabeto


               0                    1
      q0                 q1                   q2         0,1
                                                    δ      0      1
                   1                                q0     q1     qT
                           0
                                                    q1     qT     q2
                                                    q2     q2     q2
                         qT                         qT     qT     qT


                        0,1
             A2 = ⟨{q0 , q1 , q2 , qT }, {0, 1}, δ, q0 , {q2 }⟩        14 / 36
~~~~

## Página 15

[Ver página en el PDF](lf-p02-slides.pdf#page=15)

~~~~text
Ejercicio 3

   Ejercicio 3
   Cadenas sobre Σ = {0, 1} que terminan con 01.

                         L3 = {α01 | α ∈ {0, 1}∗ }

 A3 :
        1                     0

                     0            Significado intuitivo de cada estado:
        q0                 q1
                                      • q0 : “La cadena no termina en 0
                                        ni en 01”
                                      • q1 : “La cadena termina en 0”
                          1       0
                 1                    • q2 : “La cadena termina en 01”

                           q2
                                                                         15 / 36
~~~~

## Página 16

[Ver página en el PDF](lf-p02-slides.pdf#page=16)

~~~~text
Casos de test


                   L3 = {α01 | α ∈ {0, 1}∗ }
  A3 :
                       1                  0

                                  0
                      q0               q1


                                      1        0
                              1

                                       q2

    • 0, 1, 010, 011, 1111010 ✗
    • 01, 0001, 010101, 1100001 ✓
                                                   16 / 36
~~~~

## Página 17

[Ver página en el PDF](lf-p02-slides.pdf#page=17)

~~~~text
Alternativa


  El lenguaje L3 es muy parecido a L2 , pero el autómata se ve
  más complicado. Nos gustarı́a que el formalismo nos
  permita expresar algo como “Puede venir cualquier cadena,
  siempre y cuando termine con 01”, al igual que para L2 nos
  permitı́a decir “Si arranca por 01 puede seguir cualquier
  cadena”.
  Proponemos A′3 ,

                 0,1

                          0                1
                 q0               q1               q2


  Pero no cuadra con la definición que vimos antes, δ(q0 , 0)
  tiene más de una opción: q0 y q1 . ¡No es determinı́stico!

                                                                  17 / 36
~~~~

## Página 18

[Ver página en el PDF](lf-p02-slides.pdf#page=18)

~~~~text
Seguimientos

  A′3 :

                 0,1

                             0            1
                  q0               q1             q2


  Para la cadena α = 101 ∈ L3 tenemos dos caminos posibles
           1      0      1
     • q0 −−→
            ′
              q0 −−→
                   ′
                     q1 −−→
                          ′
                            q2 ✓
          A3     A3     A3
           1      0      1
     • q0 −−→
            ′
              q0 −−→
                   ′
                     q0 −−→
                          ′
                            q0 ✗
          A3     A3     A3

  Alcanza con que exista al menos un recorrido desde el inicial
  a un estado final cuya etiqueta sea la cadena para que
  pertenezca al lenguaje. No importa que haya otros que
  no sean exitosos.
                                                                  18 / 36
~~~~

## Página 19

[Ver página en el PDF](lf-p02-slides.pdf#page=19)

~~~~text
AFND-λ

  Los autómatas que venı́amos viendo hasta ahora eran
  determinı́sticos, en cada momento tenı́an una sola acción
  posible. A′3 es un autómata finito no determinı́stico, que
  en cada paso puede tener más de una alternativa para
  elegir. Al igual que los AFDs, son una tupla A = ⟨Q, Σ, δ, q0 , F⟩
  pero cambia la función de transición:
                           δ : Q × (Σ ∪ λ) → P(Q)
      • En lugar de un solo estado, devuelve un conjunto
      • Además de transiciones por un sı́mbolo de la entrada,
        podemos transicionar por λ 1 sin consumir ningún
        sı́mbolo
  Diferencia con bibliografı́a
  Se suele diferenciar entre AFNDs con y sin transiciones λ (a
  veces llamadas ϵ), pero para nosotros va a ser lo mismo.
  1
      No confundir con la cadena λ, es una notación
                                                                       19 / 36
~~~~

## Página 20

[Ver página en el PDF](lf-p02-slides.pdf#page=20)

~~~~text
Volviendo al ejercicio


                  0,1

                              0                         1
                   q0                      q1                q2


   La tupla que describe a A′3 es

                A′3 = ⟨{q0 , q1 , q2 }, {0, 1}, δ, q0 , {q2 }⟩

   donde δ está dada por la siguiente tabla,

                        δ        0               1      λ
                        q0    {q0 , q1 }        {q0 }   ∅
                        q1       ∅              {q2 }   ∅
                        q2       ∅               ∅      ∅

                                                                  20 / 36
~~~~

## Página 21

[Ver página en el PDF](lf-p02-slides.pdf#page=21)

~~~~text
AFNDs no hacen trampa




                     δ       0          1      λ
                     q0   {q0 , q1 }   {q0 }   ∅
                     q1      ∅         {q2 }   ∅
                     q2      ∅          ∅      ∅

  Trampas en AFNDs
  Observen que en AFNDs no es necesario completar con
  un estado trampa. La imagen de δ son los conjuntos y
  asumimos que si una transición no está en el dibujo, va a ∅




                                                                  21 / 36
~~~~

## Página 22

[Ver página en el PDF](lf-p02-slides.pdf#page=22)

~~~~text
Relación ⊢ y lenguaje

   Las configuraciones instantáneas son las mismas que para
   AFDs, ¿pero cómo es la relación entre ellas? Hay dos casos:
   consumiendo un sı́mbolo o por λ
   Relación de transición entre configuraciones



                (qi , a.α) ⊢A (qj , α) ⇐⇒ qj ∈ δ(qi , a)
                  (qi , α) ⊢A (qj , α) ⇐⇒ qj ∈ δ(qi , λ)



   La definición del lenguaje es idéntica
   Lenguaje aceptado


              α ∈ L(A) ⇐⇒ ∃qf ∈ F | (q0 , α) ⊢∗A (qf , λ)
                                                                   22 / 36
~~~~

## Página 23

[Ver página en el PDF](lf-p02-slides.pdf#page=23)

~~~~text
Seguimientos

  A′3 :

                    0,1

                               0                   1
                     q0                  q1                  q2


  Para la cadena α = 101 ∈ L3 tenemos dos caminos posibles
     • (q0 , 101) ⊢A′3 (q0 , 01) ⊢A′3 (q1 , 1) ⊢A′3 (q2 , λ) ✓
     • (q0 , 101) ⊢A′3 (q0 , 01) ⊢A′3 (q0 , 1) ⊢A′3 (q0 , λ) ✗
  Por la definición de lenguaje aceptado, alcanza con que
  exista al menos una secuencia de configuraciones que lleve
  a un estado final consumiendo toda la cadena para que
  pertenezca al lenguaje. No importa que otras secuencias
  no lleven a aceptar.
                                                                  23 / 36
~~~~

## Página 24

[Ver página en el PDF](lf-p02-slides.pdf#page=24)

~~~~text
Más seguimientos

  A′3 :

                    0,1

                               0                     1
                    q0                  q1               q2

  Para la cadena β = 010 ∈    / L3 tenemos tres caminos posibles
    • (q0 , 010) ⊢A′3 (q0 , 10) ⊢A′3 (q0 , 0) ⊢A′3 (q1 , λ) ✗
      (q0 , 010) ⊢A′3 (q0 , 10) ⊢A′3 (q0 , 0) ⊢A′3 (q0 , λ) ✗

          Consumen toda la cadena pero no llegan a un estado
          final

     • (q0 , 010) ⊢A′3 (q1 , 10) ⊢A′3 (q2 , 0) ? ✗

          Llega a un estado final pero no consume toda la
          cadena
                                                                   24 / 36
~~~~

## Página 25

[Ver página en el PDF](lf-p02-slides.pdf#page=25)

~~~~text
Aclaración sobre lenguaje aceptado



  Lenguaje aceptado


            α ∈ L(A) ⇐⇒ ∃qf ∈ F | (q0 , α) ⊢∗A (qf , λ)


  ¡Hay que consumir toda la cadena!
  Un autómata finito solo acepta una cadena si puede
  consumirla toda y terminar en un estado final. No alcanza
  solo con llegar a un estado final, tiene que consumir toda
  la cadena.
  Esto suele generar confusión sobre todo con autómatas no
  determinı́sticos.


                                                               25 / 36
~~~~

## Página 26

[Ver página en el PDF](lf-p02-slides.pdf#page=26)

~~~~text
Ejercicio 4 - Unión




   Ejercicio 4
   L4 = L1 ∪ L3 . Con L1 = cadenas con cantidad par de 0s y
   L3 = cadenas que terminan en 01. ¿Qué significa L4 ?
   Cadenas que terminen en 01 o tengan cantidad par de 0s.

   Pista: ¿Cómo podemos usar A1 y A′3 ?




                                                              26 / 36
~~~~

## Página 27

[Ver página en el PDF](lf-p02-slides.pdf#page=27)

~~~~text
Ejercicio 4 - Unión


                            1                     1
                                       0
                           q0                    q1

                  λ                    0


             I
                      λ 0,1

                                       0                    1
                           p0                    p1                       p2


          A4 = ⟨{I, q0 , q1 , p0 , p1 , p2 }, {0, 1}, δ, I, {q0 , p2 }⟩

                                                                               27 / 36
~~~~

## Página 28

[Ver página en el PDF](lf-p02-slides.pdf#page=28)

~~~~text
Ejercicio 5 - Complemento


  Ejercicio 5.a

    a. Con L2 = cadenas que comienzan por 01,
       Lc2 = cadenas que no comienzan por 01

  Pista: ¿Cómo podemos usar A2 ?

                     0                1
              q0             q1             q2      0,1


  Convención del trampa implı́cito
  Vamos a tomar el estado trampa como implı́cito cuando un
  autómata sea determinı́stico (no haya más de una opción)
  pero tenga δ indefinida para algunas transiciones.

                                                                28 / 36
~~~~

## Página 29

[Ver página en el PDF](lf-p02-slides.pdf#page=29)

~~~~text
Ejercicio 5 - Complemento

  Ejercicio 5.a

    a. Con L2 = cadenas que comienzan por 01,
       Lc2 = cadenas que no comienzan por 01

  Pista: ¿Cómo podemos usar A2 ?
                      0               1
              q0              q1              q2      0,1

  ¡Invertimos los estados finales!
                      0                1
              q0              q1              q2      0,1

  Pero 111 ∈
           / L2 (no arranca con 01) y, ¡no la reconoce! El
  autómata tiene que estar completo, sino perdemos
  cadenas.
                                                             29 / 36
~~~~

## Página 30

[Ver página en el PDF](lf-p02-slides.pdf#page=30)

~~~~text
Ejercicio 5 - Complemento

  Ejercicio 5.a

    a. Lc2 = cadenas que no comienzan por 01


          Ac2 = ⟨{q0 , q1 , q2 , qT }, {0, 1}, δ, q0 , {q0 , q1 , qT }⟩
                           0                     1
               q0                    q1                    q2        0,1


                               1
                                        0


                                     qT


                                    0,1
                                                                           30 / 36
~~~~

## Página 31

[Ver página en el PDF](lf-p02-slides.pdf#page=31)

~~~~text
Ejercicio 5 - Complemento

  Ejercicio 5.b

    a. Lc3 = cadenas que no terminan con 01

  Candidato:
                  0,1

                         0               1
                  q0             q1             q2

  ¡No funciona! Aceptamos cadenas demás como 01 (en
  particular en este caso aceptamos Σ∗ ). Para cada cadena
  que aceptábamos, habı́a caminos que no aceptaban.
  Entonces si invertimos los finales, esos caminos pueden
  pasar a ser de aceptación (excepto que se traben) y
  aceptamos cadenas que no deberı́amos.
  El autómata tiene que ser determinı́stico.
                                                             31 / 36
~~~~

## Página 32

[Ver página en el PDF](lf-p02-slides.pdf#page=32)

~~~~text
Ejercicio 5 - Complemento

  Ejercicio 5.b

    b. Lc3 = cadenas que no terminan con 01


             Ac3 = ⟨{q0 , q1 , q2 }, {0, 1}, δ, q0 , {q0 , q1 }⟩
                            1                      0

                                        0
                           q0                   q1


                                               1       0
                                    1

                                                q2
                                                                   32 / 36
~~~~

## Página 33

[Ver página en el PDF](lf-p02-slides.pdf#page=33)

~~~~text
Ejercicio 6 - Reversa

   Ejercicio 6
   Lr4 , con L4 = L1 ∪ L3 , cadenas que terminan en 01 o tienen
   cantidad par de 0s

                        1               1
                                0
                        q0              q1

                 λ              0


             I
                     λ 0,1

                                0               1
                        p0              p1              p2
                                                                  33 / 36
~~~~

## Página 34

[Ver página en el PDF](lf-p02-slides.pdf#page=34)

~~~~text
Ejercicio 6 - Reversa


                1                     1
                           0
                q0                    q1
                           0

            λ
    I                                                                        J
                0,1                        λ
        λ                                                                λ
                p0                    p1                    p2
                           0                     1


            Ar4 = ⟨{I, J, q0 , q1 , p0 , p1 , p2 }, {0, 1}, δ, J, {I}⟩
                                                                                 34 / 36
~~~~

## Página 35

[Ver página en el PDF](lf-p02-slides.pdf#page=35)

~~~~text
Operaciones en general

  Unión
  Dados A1 y A2 AFs, para obtener L(A1 ) ∪ L(A2 ) agregar un
  nuevo estado inicial con transiciones λ a los iniciales de A1 y
  A2 .

  Complemento
  Dado un AFD completo, invertir los finales: F ′ = F \ Q

  Reversa
  Dado un AFND-λ, obtener A′ = ⟨Q′ , Σ, δ ′ , q′0 , F ′ ⟩ tal que:
    • Q′ = Q ∪ {q′0 } (nuevo inicial)
    • δ ′ (q′0 , λ) = F (arrancar por los finales)
    • q2 ∈ δ ′ (q1 , a) ⇐⇒ q1 ∈ δ(q2 , a) (dar vuelta flechas)
    • F ′ = {q0 } (terminar con iniciales)
                                                                     35 / 36
~~~~

## Página 36

[Ver página en el PDF](lf-p02-slides.pdf#page=36)

~~~~text
Conclusiones




  Vimos,
    • AFDs, AFNDs y sus definiciones formales
    • La importancia de que cada estado tenga un propósito
      claro
    • Problemas que son más sencillos de resolver con
      AFNDs
    • Algunos autómatas para operaciones entre lenguajes:
      Unión, complemento, reversa (más en la práctica)

  Ya pueden hacer toda la práctica 2



                                                              36 / 36
~~~~
