# Expresiones regulares y conversiones — clase práctica — transcripción

[PDF original](Clase_ERs%20%286%29%20%281%29.pdf) · [Resumen](Clase_ERs%20%286%29%20%281%29.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=1)

~~~~text
Expresiones regulares y conversiones
          Teorı́a de Lenguajes




                DC-UBA


           18 de Septiembre




                                       1 / 55
~~~~

## Página 2

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=2)

~~~~text
Plan de la clase




      Expresiones regulares
      Conversión de AF a ER
      Conversión de ER a AF
      Ejercicio integrador




                               2 / 55
~~~~

## Página 3

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=3)

~~~~text
       Part I

Expresiones regulares




                        3 / 55
~~~~

## Página 4

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=4)

~~~~text
Expresiones regulares




      Las expresiones regulares se utilizan para denotar o definir
      lenguajes regulares, al igual que los autómatas finitos.
      Son utilizadas por muchas herramientas como grep, awk, sed y
      editores de texto, y están implementadas en muchos lenguajes
      de programación. Vamos a ver una versión más simple.
      Ejemplo clásico: *.txt.




                                                                      4 / 55
~~~~

## Página 5

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=5)

~~~~text
Ejemplos motivadores



  Ejemplos motivadores:
      Cadenas de as y bs de longitud mayor o igual que 1:

                                    (a|b)+
      Números naturales sin ceros no significativos con signo
      opcional:

                     0 (− | λ)(1| . . . |9)(0|1| . . . |9)∗




                                                                 5 / 55
~~~~

## Página 6

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=6)

~~~~text
¿Cómo se definen?


  Son expresiones regulares:
      ∅
      λ
      a (para cada a ∈ Σ)
  Además, si S y R son expresiones regulares, entonces también los
  son:
      L(R).L(S)                                      (Concatenación)
      R|S                                                    (Unión)
      R∗              (Clausura de Kleene, o informalmente estrella)
      R+                 (Clausura positiva, o informalmente ”más”)




                                                                        6 / 55
~~~~

## Página 7

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=7)

~~~~text
Lenguaje denotado
  Cada expresión regular e va a denotar un lenguaje regular L(e).
  Sean a ∈ Σ un sı́mbolo, R, S expresiones regulares

               e      Nombre                L(e)
               ∅      Vacı́o                ∅
               λ      Cadena vacı́a         {λ} = Λ
               a      Sı́mbolo              {a}
               R.S    Concatenación        L(R).L(S)
               R|S    Unión                L(R) ∪ L(S)
               R∗     Clausura de Kleene    (L(R))∗
               R+     Clausura positiva     L(R.R ∗ )


  Definición (Equivalencia de ERs)
  Dos expresiones regulares e y e ′ se dicen equivalentes si
  L(e) = L(e ′ ). Lo notamos como e = e ′ .

                                                                     7 / 55
~~~~

## Página 8

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=8)

~~~~text
Precedencia

  Podemos poner paréntesis para hacer explı́cito cómo agrupar los
  operadores, pero ¿cómo interpretamos estas expresiones?
      1.2∗ = 1.(2∗ ) o (1.2)∗
      0.1|2 = (0.1)|2 o 0.(1|2)
      0|1∗ = (0|1)∗ o 0|(1∗ )

  Precedencia
  La precedencia de los operadores es 1) ∗ 2) . 3) |

  ¿Qué es la precedencia?
  Nos dice cuales operadores se aplican primero. Por ejemplo para
  expresiones aritméticas, × tiene mayor precedencia que +, por lo
  que 1 + 2 × 3 = 1 + (2 × 3).


                                                                      8 / 55
~~~~

## Página 9

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=9)

~~~~text
Ejercicio 0




  Precedencia
  La precedencia de los operadores es 1) ∗ 2) . 3) |

  Ejercicio 0
  ¿Cómo se interpreta 0|0.1∗ ?

  (0 | ( 0 . (1∗ ))) y se suele escribir como 0|01∗




                                                       9 / 55
~~~~

## Página 10

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=10)

~~~~text
Ejercicio 1
  Sea Σ = {0, 1}, dar una expresión regular que defina:
   a. Cadenas terminadas en 01:
                          (((0|1)∗ ).0).1 = (0|1)∗ 01
   b.   Cadenas que tienen como subcadena a 000:
               (((((0|1)∗ ).0).0).0).((0|1)∗ ) = (0|1)∗ 000(0|1)∗

  Asociatividad
  La unión y concatenación son asociativas:

                     (R|S)|T = R|(S|T ) = R|S|T
                     (R.S).T = R.(S.T ) = R.S.T
   c.   Cadenas con 0s y 1s alternados:
                               (0|λ)(10)∗ (1|λ)
   d.   Complemento del primero (Cadenas que no terminan en 01):
                (0|1)∗ (00|10|11) | 0|1|λ = (0|1)∗ (0|11) | 1|λ     10 / 55
~~~~

## Página 11

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=11)

~~~~text
Aclaraciones

         No vamos a pedir que demuestren rigurosamente que la ER
         genera el lenguaje pedido, pero tiene que haber una
         justificación convincente de por qué lo hace.
         El poder expresivo de las ER y AF son el mismo (lenguajes
         regulares), pero a veces que un formalismo es más
         intuitivo para un lenguaje que otro. Por ejemplo, el
         ejercicio de cantidad par de 0s no es tan sencillo con ERs
         como con AFs.
         También es más cómodo trabajar complemento,
         iniciales/finales/subcadenas, reversa, etc. de un lenguaje
         sobre AFs que sobre ERs.1
         Recordemos que aceptar (o denotar) un lenguaje L se refiere
         exactamente a L, y no alguno incluido o otro que lo incluya.

    1
        Spoiler: Útil para el ejercicio integrador del final
                                                                        11 / 55
~~~~

## Página 12

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=12)

~~~~text
Otras propiedades


     Conmutatividad de |

                              u|v = v |u

     (notar que . no es conmutativo)
     Distributividad de . respecto de |

                           u(v |w ) = uv |uw
                           (u|v )w = uw |vw

     Elemento neutro de .:u.λ = λ.u = u
     Elemento absorbente de .: u.∅ = ∅.u = ∅
     Elemento neutro de |: u|∅ = ∅|u = u



                                               12 / 55
~~~~

## Página 13

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=13)

~~~~text
Extensiones que suelen aparecer

  Muchos lenguajes de programación implementan expresiones
  regulares y suelen agregar otras caracterı́sticas además de los
  operadores que vimos. Si R es una expresión regular, n, m
  naturales:
       R? = R|λ
       R{n} = R n
       R{n, m} = R n |R n+1 | . . . |R m
       () = λ
       . = cualquier carácter
       ˆ = comienzo de lı́nea
       $ = fin de lı́nea
       \ para escapear carácteres especiales
  Si quieren jugar un poco, visiten https://regexr.com/

                                                                     13 / 55
~~~~

## Página 14

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=14)

~~~~text
Extensiones que suelen aparecer



  Conjuntos de caracteres:
      [abc] = a|b|c
      [a - z] = a| . . . |z
      ˆ al comienzo de la lista indica el complemento,
      [^abc] = cualquier cáracter menos a, b o c.
  Hay clases de carácteres predefinidas: (en POSIX) alnum, alpha,
  digit, space, . . .




                                                                     14 / 55
~~~~

## Página 15

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=15)

~~~~text
       Part II

Conversión de AF a ER




                         15 / 55
~~~~

## Página 16

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=16)

~~~~text
Ejercicio 2


  Ejercicio 2
  Convertir el siguiente autómata a expresión regular

                      A = ⟨{0, 1}, {a, b}, δ, 0, {1}⟩

                     a             b

                            b             a
                     0             1            T       a, b



  A ojı́metro: a∗ b +
  ¿Pero si es más complicado? Vamos a proponer un método más
  mecánico


                                                                  16 / 55
~~~~

## Página 17

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=17)

~~~~text
Repaso autómatas finitos

  Sea A = ⟨Q, Σ, δ, q0 , F ⟩ un AFD, donde
       Q es el conjunto de estados
       Σ es el alfabeto
       δ : Q × Σ → Q es la función de transición
       q0 ∈ Q es el estado inicial
       F ⊆ Q es el conjunto de estados finales.
  A partir de δ se define la relación ⊢ entre configuraciones
  instantáneas (elementos de Q × Σ∗ ):

                 (qi , aα) ⊢ (qj , α) ⇐⇒ δ(qi , a) = qj .

  Y el lenguaje aceptado por el autómata se define como

            L(A) = {α ∈ Σ∗ | ∃qf ∈ F : (q0 , α) ⊢∗ (qf , λ)}.


                                                                 17 / 55
~~~~

## Página 18

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=18)

~~~~text
Intuición


       Tenemos L, el conjunto de cadenas aceptadas partiendo de q0 .
       Vamos a pensar en Li = el lenguaje aceptado partiendo
       del estado qi .
       Queremos denotar cada uno con una expresión regular.
       De esa forma, la ER que denote L0 = L(A) va a denotar el
       lenguaje que acepta el autómata.

                     a           b

                           b           a
                     0           1           T     a, b




                                                                       18 / 55
~~~~

## Página 19

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=19)

~~~~text
Lenguaje aceptado por un estado

  ¿Cómo podemos expresar el lenguaje aceptado por un estado con
  una ER?
  Por ejemplo, si tenemos el siguiente autómata
                                     a

                                     0


  Genera o bien λ (base, por ser final), o a y una cadena que acepte
  L0 (recursivo). Podemos expresarlo con una ecuación:

                            L0 = a.L0 | λ
  Contamos con un resultado que nos brinda una forma de obtener
  una ER cerrada para este tipo de ecuaciones: El Lema de Arden

                                                                       19 / 55
~~~~

## Página 20

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=20)

~~~~text
Lema de Arden

  Lema (Arden)
  Sea R un lenguaje, α, β expresiones regulares sobre Σ,

                                 / L(α)a , entonces R = α∗ .β
              Si R = α.R | β y λ ∈
    a
        Si no se cumple λ ∈
                          / L(α), la solución podrı́a no ser única ni regular.

  Intuición: α es el caso recursivo y β el caso base.
  Usando Arden podemos resolver la ecuación anterior, con α = a,
  β=λyλ∈      / L(a) = {a}


                                     L0 = a.L0 | λ
                                        = a∗ .λ
                                        = a∗


                                                                                   20 / 55
~~~~

## Página 21

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=21)

~~~~text
Volvamos al autómata

                     a           b

                           b           a
                     0           1           T      a, b


  Si escribimos estas ecuaciones para todos los estados, nos queda el
  siguiente sistema

                         L0 = a.L0 | b.L1
                         L1 = a.LT | b.L1 | λ
                         LT = a.LT | b.LT | ∅


  Si lo resolvemos, vamos a tener una expresión cerrada que denote
  L0 = L(A).

                                                                        21 / 55
~~~~

## Página 22

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=22)

~~~~text
Resolviendo el sistema
  Para resolver estos sistemas de ecuaciones, en general
      Elegimos una ecuación, la pasamos a la forma:
                                   α.R | β
      Usamos Arden para obtener una expresión cerrada.
      Reemplazamos en todas las ecuaciones que tengan
      dependencias.
      Repetir hasta conseguir L0 .
                          L0 = a.L0 | b.L1
                          L1 = a.LT | b.L1 | λ
                         LT = a.LT | b.LT | ∅


          LT = a.LT | b.LT | ∅ = (a|b).LT | ∅ = (a|b)∗ .∅ = ∅
          L1 = a.LT | b.L1 | λ = b.L1 | λ = b ∗ .λ = b ∗
          L0 = a.L0 | b.L1 = a.L0 | b.b ∗ = a∗ b +
  de esta forma, obtuvimos la ER a∗ b + que denota L0 = L(A) y es la 22 / 55
~~~~

## Página 23

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=23)

~~~~text
Ejercicio 3


  Veamos un ejemplo un poco más complicado. ¿Qué lenguaje
  reconoce el siguiente autómata?

                   A3 = ⟨{P, I }, {0, 1}, δ, P, {I }⟩

                              1              1
                                     0
                              P              I
                                     0

  Cantidad impar de ceros. Ya no es trivial dar una ER. Usemos el
  método que vimos recién para convertirlo de forma mecánica.



                                                                    23 / 55
~~~~

## Página 24

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=24)

~~~~text
Resolución
                                    1          1
                                         0
                                    P           I
                                         0

                          LP = 1.LP | 0.LI
                              LI = 1.LI | 0.LP | λ
  Hay una dependencia mútua entre ambos, pero se puede resolver
  despejando sin mucho problema.
      LI = 1∗ (0.Lp | λ) = 1∗ 0.LP | 1∗      (λ ∈
                                                / L(1), Arden)
     LP = 1.LP | 0.(1∗ 0.LP | 1∗ )           (Reemplazando LI )
                  ∗             ∗
        = (1 | 01 0).LP | 01                 (Factor común)
                  ∗   ∗   ∗
        = (1 | 01 0) 01                         / L(1 | 01∗ 0), Arden)
                                             (λ ∈


                                                                         24 / 55
~~~~

## Página 25

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=25)

~~~~text
Formalización - Generalización de lenguaje aceptado



  De la misma forma que definimos el lenguaje L como el conjunto
  de cadenas aceptadas por el autómata partiendo del estado q0 ,

           L(A) = {α ∈ Σ∗ | ∃qf ∈ F : (q0 , α) ⊢∗ (qf , λ)},
  para cada estado qi podemos definir un lenguaje Li que
  corresponda al conjunto de cadenas aceptadas partiendo de él

             Li = {α ∈ Σ∗ | ∃qf ∈ F : (qi , α) ⊢∗ (qf , λ)}.




                                                                    25 / 55
~~~~

## Página 26

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=26)

~~~~text
Formalización - Ecuaciones
  Queremos una forma de caracterizar el lenguaje generado por cada
  estado qi con una expresión regular. Consideremos las siguientes
  igualdades para un estado qi y Σ = {a1 , . . . , am }

          δ(qi , a1 ) = qk1                              qk1
                                                   a1
          δ(qi , a2 ) = qk2                   qi
                    ..                              am
                     .                                   qkm
          δ(qi , am ) = qkm
  A partir de ellas, podemos expresar el lenguaje Li mediante la
  siguiente ecuación
                 Li = a1 .Lk1 | a2 .Lk2 | · · · | am .Lkm | ϵ(Li )
  donde                            (
                                       ∅  si λ ∈
                                               /L
                          ϵ(L) =
                                      {λ} si λ ∈ L
                                                                      26 / 55
~~~~

## Página 27

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=27)

~~~~text
Formalización - Ecuaciones entre lenguajes


  Es complicado dar un método general para resolver ecuaciones
  entre lenguajes. Pero para la conversión nos va a alcanzar con que
  tengan la forma L = αL | β donde α, β son expresiones regulares
  sobre Σ.
  Lema (Arden)
  Sea R un lenguaje, α, β expresiones regulares sobre Σ,

                               / L(α), entonces R = α∗ .β
            Si R = α.R | β y λ ∈

  Si no se cumple la hipótesis λ ∈
                                  / L(α), la solución podrı́a no ser
  única. Incluso no regular.




                                                                        27 / 55
~~~~

## Página 28

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=28)

~~~~text
Resumen conversión AF a ER


  Conversión AF → ER
  Para hacer la conversión de AF a ER queremos encontrar una
  expresión cerrada que denote L0 = L. Para ello,
      Planteamos el sistema de ecuaciones

                      Li = a1 .Lk1 | · · · | am .Lkm | ϵ(Li )

      Donde ϵ(Li ) = λ si Li es final y ∅ sino.
      Lo resolvemos llevando las ecuaciones a una forma que nos
      permita aplicar el Teorema de Arden.
      Terminamos al encontrar una expresión cerrada para L0




                                                                  28 / 55
~~~~

## Página 29

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=29)

~~~~text
       Part III

Conversión de ER a AF




                         29 / 55
~~~~

## Página 30

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=30)

~~~~text
ER → AF - Intuición
       Queremos formular un método para el camino inverso: dada
       una expresión regular, construir un autómata que acepte el
       mismo lenguaje.
       La idea será interpretar a las ER como estados que nos indican
       qué cadenas se aceptan partiendo de ellos. Las transiciones
       corresponderán a hacerlas “consumir” un sı́mbolo del alfabeto,
       dando como resultado otra ER que acepta lo que resta.
  Ejemplo intuitivo - Conversión a∗ b +
  Si estamos parados sobre a∗ b + y consumimos una a, seguimos
  aceptando a∗ b + . Pero si consumimos una b, nos resta por
  consumir b ∗ . Aplicando el razonamiento para todos los estados,
                      a            b

                             b             a
                    a∗ b +         b∗          T     a, b

                                                                         30 / 55
~~~~

## Página 31

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=31)

~~~~text
Derivada de un lenguaje


  Para formalizar la noción de “consumir” un sı́mbolo, vamos a
  definir las derivadas. Comencemos definiéndolas sobre lenguajes.
  Derivada de un lenguaje
  Sea L un lenguaje sobre un alfabeto Σ, a ∈ Σ,

             ∂a(L) = {α | α ∈ Σ∗ que cumplen aα ∈ L}

  Por ejemplo, si Σ = {a, b, c} y L = {abc, cbe, a}
      ∂a(L) = {bc, λ}
      ∂c(L) = {be}
      ∂a(∂c(L)) = ∅




                                                                      31 / 55
~~~~

## Página 32

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=32)

~~~~text
Derivada de una expresión regular



      De la misma manera que definimos la derivada de un
      lenguaje, podemos definirla para una expresión regular.
      La idea va a ser que si R es una ER, ∂a(R) es otra ER que
      denota ∂a(L(R)) (igual que antes, pero sobre el lenguaje
      generado por la expresión regular).
      Dada una expresión regular R, la derivada ∂a(R) nos dice a
      cuál ER transiciona luego de consumir a.
      Vamos a definirla recursivamente sobre la estructura de la
      expresión regular.




                                                                    32 / 55
~~~~

## Página 33

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=33)

~~~~text
Estructura ERs (Repaso)


  Sean a ∈ Σ un sı́mbolo, R, S expresiones regulares
  Definición
                e     Nombre               L(e)
                ∅     Vacı́o               ∅
                λ     Cadena vacı́a        {λ} = Λ
                a     Sı́mbolo             {a}
                R.S   Concatenación       L(R).L(S)
                R|S   Unión               L(R) ∪ L(S)
                R∗    Clausura de Kleene   (L(R))∗
                R+    Clausura positiva    L(R.R ∗ )




                                                         33 / 55
~~~~

## Página 34

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=34)

~~~~text
Derivada de una expresión regular

  Derivada de una ER según su estructura
  Para a ∈ Σ,
                                                   (
              ∂a(∅) = ∅                             λ   si a = b
                                           ∂a(b) =
              ∂a(λ) = ∅                             ∅   si a ̸= b
  Si R, S son expresiones regulares,

                   ∂a(R|S) = ∂a(R) | ∂a(S)
                   ∂a(R.S) = ∂a(R).S | ϵ(R).∂a(S)
                    ∂a(R ∗ ) = ∂a(R).R ∗
               (
                ∅      si λ ∈
                            / L(R)
  donde ϵ(R) =
                λ      si λ ∈ L(R)


                                                                    34 / 55
~~~~

## Página 35

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=35)

~~~~text
Ejercicio 3 - Derivadas de ERs
  Calcular las siguientes derivadas
      ∂a(a) = λ
      ∂a(a|b) = ∂a(a)|∂a(b) = λ|∅ = λ
      ∂a((a|b).c) = ∂a(a|b).c | ϵ(a|b).∂a(c)
                   = λ.c | ∅|∅
                   =c
      ∂a(a∗ ) = ∂a(a).a∗ = λ.a∗ = a∗
      ∂a(a+ ) = ∂a(a.a∗ )
               = ∂a(a).a∗ | ϵ(a).∂a(a∗ )
               = λ.a∗ | ∅.∂a(a∗ )
               = a∗
      ∂a(b.a20 ) = ∂a(b).a20 | ϵ(b).∂a(a2 0)
                  = ∅.a20 | ∅.∂a(a2 0)
                  =∅
                                               35 / 55
~~~~

## Página 36

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=36)

~~~~text
¿Por qué las derivadas nos dan las transiciones?
  Recordemos las igualdades que habı́amos planteado antes. Para un
  estado qi y Σ = {a1 , . . . , am }, tenı́amos ecuaciones de la forma
                                 δ(qi , aj ) = qkj
  que nos permitı́an expresar el lenguaje Li como
                 Li = a1 .Lk1 | a2 .Lk2 | · · · | am .Lkm | ϵ(Li )             (1)
  es decir, que está formado por las cadenas que empiezan con aj y
  siguen con alguna cadena de Lkj . Esto lo podemos expresar
  mediante una derivada
                                  ∂aj (Li ) = Lkj


               ∂a(L) = {α | aα ∈ L} donde a ∈ Σ, α ∈ Σ∗

  Reemplazando en 1,
         Li = a1 .∂a1 (Li ) | a2 .∂a2 (Li ) | · · · | am .∂am (Li ) | ϵ(Li )
                                                                                     36 / 55
~~~~

## Página 37

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=37)

~~~~text
¿Por qué las derivadas nos dan las transiciones?
  Como conocemos la expresión regular R que define el lenguaje,
  también tenemos la que define L0 = L(R). Luego, como

                                  ∂aj (L0 ) = Lkj ,
  entonces

        L0 = a1 .Lk1 | a2 .Lk2 | · · · | am .Lkm | ϵ(L0 )
             = a1 .∂a1 (L0 ) | a2 .∂a2 (L0 ) | · · · | am .∂am (L0 ) | ϵ(L0 ).

  De esa forma, si derivamos e con respecto a cada sı́mbolo aj ∈ Σ,
  obtendremos la expresión regular que define el lenguaje aceptado
  por el autómata partiendo del estado δ(q0 , aj ) (que puede ser el
  mismo L0 u otro lenguaje Lk ).
  Repitiendo este proceso, iremos obteniendo una cantidad finita de
  expresiones regulares, que iremos tomando como estados del
  autómata.
                                                                                 37 / 55
~~~~

## Página 38

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=38)

~~~~text
Ejercicio 4
  Ejercicio 4 - a∗ b +
  Dar un autómata finito que reconozca el lenguaje L4 = L(a∗ b + )
  usando el método de las derivadas.
  Veamos como obtendrı́amos más metódicamente lo que antes
  hicimos a ojo de forma intuitiva
       ∂a(L0 ) = ∂a(a∗ b + )
               = ∂a(a∗ ).b + | ϵ(a∗ ).∂a(b + )
               = a∗ .b + | λ.∅ = a∗ b + = L0
       ∂b(L0 ) = ∂b(a∗ b + )
               = ∂b(a∗ ).b + | ϵ(a∗ ).∂b(b + )
               = ∅.b + | λ.b ∗
               = b ∗ = L1
       ∂a(L1 ) = ∂a(b ∗ ) = ∅ = LT
       ∂b(L1 ) = ∂b(b ∗ ) = b ∗ = L1
       ∂a(LT ) = ∂b(LT ) = ∅ = LT
                                                                      38 / 55
~~~~

## Página 39

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=39)

~~~~text
Armado del autómata

  Una vez que tenemos las derivadas calculadas, podemos construir
  el autómata correspondiente:
       Los estados son las expresiones regulares Li ,
       δ(Li , a) = Lj si ∂a(Li ) = Lj ,
       Son estados finales los Li tales que λ ∈ Li .

  Para L0 = a∗ b + tenemos
                                               a                b
      Li    =        ∂a    ∂b                           b
      L0    a∗ b +   L0    L1                 L0            L1         (b ∗ )
      L1    b∗       LT    L1
                                            (a∗ b + )
      LT    ∅        LT    LT                               a
L1 es el único final pues λ ∈ L1 .            (∅)      T       a, b


                                                                                39 / 55
~~~~

## Página 40

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=40)

~~~~text
Resumen conversión ER → AF



  Conversión ER → AF
  Para hacer la conversión de una ER R a AF,
      Tomamos como el estado inicial a R
      Para cada estado nuevo (que será una ER), lo hacemos
      transicionar por todos los sı́mbolos del alfabeto usando las
      derivadas.
      Tomamos como estados finales aquellas ER que acepten λ
      (λ ∈ L(Q))




                                                                     40 / 55
~~~~

## Página 41

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=41)

~~~~text
      Part IV

Ejercicio integrador




                       41 / 55
~~~~

## Página 42

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=42)

~~~~text
Ejercicio integrador
  Ejercicio integrador
  En caso de que exista, dar una expresión regular que denote
  L((12|2)∗ (1|λ))c . Si no existe, probarlo.

  Observaciones:
        ¿Es regular? ¡Sı́! Ya vimos que los lenguajes regulares son
        cerrados por complemento (como el lenguaje es regular, existe
        un autómata y sabemos conseguir su complemento
        algorı́tmicamente).
        ¿Cómo conseguimos el complemento de una expresión
        regular? Más fácil es complementar un autómata.
  La estrategia va a ser la siguiente:
    1   Convertir la ER (12|2)∗ (1|λ) a AFD.
    2   Complementarlo.
    3   Convertir el resultado a ER.
                                                                        42 / 55
~~~~

## Página 43

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=43)

~~~~text
1 - Conversión a AFD
  Tenemos L0 = (12|2)∗ (1|λ)
      ∂1(L0 ) = ∂1((12|2)∗ (1|λ))
             = ∂1((12|2)∗ ).(1|λ) | ϵ((12|2)∗ ).∂1((1|λ))
             = ∂1(12|2)(12|2)∗ (1|λ) | λ.∂1((1|λ))
             = (∂1(12)|∂1(2)).(12|2)∗ (1|λ) | ∂1(1) | ∂1(λ)
             = 2(12|2)∗ (1|λ)|λ = L1
      ∂2(L0 ) = ∂2((12|2)∗ (1|λ))
             = ∂2((12|2)∗ )(1|λ) | ϵ((12|2)∗ ).∂2((1|λ))
             = ∂2((12|2))(12|2)∗ (1|λ) | ∅
             = λ(12|2)∗ (1|λ)
              = (12|2)∗ (1|λ) = L0
      ∂1(L1 ) = ∂1(2(12|2)∗ (1|λ)|λ) = ∅ = LT
      ∂2(L1 ) = ∂2(2(12|2)∗ (1|λ)|λ) = (12|2)∗ (1|λ) = L0
      ∂1(LT ) = ∂2(LT ) = ∅ = LT
                                                              43 / 55
~~~~

## Página 44

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=44)

~~~~text
1 - Construcción del AFD


             Li          =                 ∂1       ∂2     λ ∈?
             L0     (12|2)∗ (1|λ)          L1       L0      Si
             L1    2(12|2)∗ (1|λ)|λ        LT       L0      Si
             LT           ∅                LT       LT      No

             A = ⟨{L0 , L1 , LT }, {1, 2}, δ, 0, {L0 , L1 }⟩

                       2                                 a, b

                               1                1
                       L0             L1                 LT
                               2




                                                                  44 / 55
~~~~

## Página 45

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=45)

~~~~text
2 - Complemento del AFD

              A = ⟨{L0 , L1 , LT }, {1, 2}, δ, 0, {L0 , L1 }⟩
                        2                            1, 2

                                1              1
                        L0             L1            LT
                                2

  Para complementar un AFD completo, hacemos F ′ = Q \ F .


               Ac = ⟨{L0 , L1 , LT }, {1, 2}, δ, 0, {LT }⟩
                        2                           1, 2

                                1              1
                        L0            L1             LT
                                2
                                                                45 / 55
~~~~

## Página 46

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=46)

~~~~text
3 - Conversión a ER

Ac = ⟨{L0 , L1 , LT }, {1, 2}, δ, 0, {LT }⟩
                                                L0 = 1.L1 | 2.L0 | ∅
          2                  1, 2
                                                L1 = 1.LT | 2.L0 | ∅
                1        1
          L0        L1       LT                 LT = 1.LT | 2.LT | λ
                2


                                  / L(α), entonces R = α∗ .β
               Si R = α.R | β y λ ∈

       LT = (1|2).LT | λ = (1|2)∗ .λ = (1|2)∗         (λ ∈
                                                         / (1|2))
       L1 = 1.LT | 2.L0 = 1(1|2)∗ | 2.L0
       L0 = 1.L1 | 2.L0
           = 1(1(1|2)∗ | 2.L0 ) | 2.L0
           = 11(1|2)∗ | 12.L0 | 2.L0
           = (12|2).L0 | 11(1|2)∗      (λ ∈
                                          / (12|2))
                     ∗        ∗
           = (12|2) 11(1|2)
                                                                       46 / 55
~~~~

## Página 47

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=47)

~~~~text
Terminando

  Ej 2 - 2c2021 r1p
  En caso de que exista, dar una expresión regular que denote
  L((12|2)∗ (1|λ))c . Si no existe, probarlo.

  Estrategia:
    1   Convertir la ER (12|2)∗ (1|λ) a AFD.
    2   Complementarlo.
    3   Convertir el resultado a ER.
  Respuesta
    Existe una expresión regular que denota L((12|2)∗ (1|λ))c y es

                             (12|2)∗ 11(1|2)∗



                                                                      47 / 55
~~~~

## Página 48

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=48)

~~~~text
Conclusiones




  Vimos,
      Expresiones regulares, ejemplos y ejercicios
      Pasaje de AF a ER (Método de ecuaciones + Arden)
      Pasaje de ER a AF (Método de derivadas)
      Un ejercicio integrador
  Ya pueden hacer toda la Práctica 4 (Expresiones Regulares).




                                                                 48 / 55
~~~~

## Página 49

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=49)

~~~~text
      Part V

Anexo: Ejemplo extra




                       49 / 55
~~~~

## Página 50

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=50)

~~~~text
Ejemplo extra
  Ejercicio extra - Ida y vuelta
  Convertir el siguiente autómata a una expresión regular mediante
  el método de las ecuaciones y de vuelta a autómata mediante el
  método de las derivadas.

              A = ⟨{q0 , q1 , q2 , q3 }, {a, b}, δ, q0 , {q1 , q3 }⟩

                                            a

                                        q1

                                a       a, b        b


                          q0            qT              q3   a
                                                b
                                        b       a
                                    b
                                        q2

                                                                       50 / 55
~~~~

## Página 51

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=51)

~~~~text
AF → ER: Ecuaciones


                      a

                  q1

          a       a, b        b            L0 = a.L1 | b.L2 | ∅
                                           L1 = a.L1 | b.L3 | λ
     q0           qT              q3   a   L2 = a.L3 | b.LT | ∅
                          b                L3 = a.L3 | b.LT | λ
                  b       a                LT = a.LT | b.LT | ∅
              b
                  q2




                                                                  51 / 55
~~~~

## Página 52

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=52)

~~~~text
AF → ER: Resolución
                       a

                   q1

          a        a, b        b


    q0             qT              q3   a
                           b
                   b       a
              b
                   q2



         LT = a.LT |b.LT |∅ = (a|b).LT |∅
                  / L(a|b) = {a, b}, entonces LT = (a|b)∗ .∅ = ∅
         y como λ ∈
         L3 = a.L3 |b.LT |λ = a.L3 |b.∅|λ = a.L3 |λ
         y como λ ∈ / {a}, entonces L3 = a∗ .λ = a∗
         L2 = a.L3 |b.LT |∅ = a.a∗ |∅ = a+
         L1 = a.L1 |b.L3 |λ = a.L1 |(b.a∗ |λ)
         y como λ ∈ / {a}, entonces L1 = a∗ .(b.a∗ | λ)
         L0 = a.L1 |b.L2 |∅ = a.a∗ .(b.a∗ | λ) | b.a+
                  = a+ (ba∗ | λ) | ba+
                                                                   52 / 55
~~~~

## Página 53

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=53)

~~~~text
ER → AF

 Vamos con la vuelta, de la ER a+ (ba∗ |λ)|ba+ a AF.
 Partimos de L0 = a+ (ba+ |λ)|ba+
     ∂a(L0 ) = ∂a(a+ (ba∗ |λ)|ba+ )
            = ∂a(a+ (ba∗ |λ)) | ∂a(ba+ )
            = ∂a(a+ )(ba∗ |λ) | ϵ(a+ )∂a(ba∗ |λ) | ∅
            = a∗ (ba∗ |λ) | ∅.∂a(ba∗ |λ)
            = a∗ (ba∗ |λ) = L1
     ∂b(L0 ) = ∂b(a+ (ba∗ |λ)|ba+ )
             = ∂b(a+ (ba∗ |λ)) | ∂b(ba+ )
             = ∅ | ∂b(b).a+ |ϵ(b).∂b(a+ )
             = λ.a+ | ∅.∂b(a+ )
             = a+ = L2


                                                       53 / 55
~~~~

## Página 54

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=54)

~~~~text
ER → AF
    ∂a(L1 ) = ∂a(a∗ (ba∗ |λ))
           = ∂a(a∗ ).(ba∗ |λ) | ϵ(a∗ ).∂a(ba∗ |λ)
           = a∗ .(ba∗ |λ) | λ.(∂a(ba∗ )|∂a(λ))
           = a∗ (ba∗ |λ) | (∅|∅)
            = a∗ (ba∗ |λ) = L1
    ∂b(L1 ) = ∂b(a∗ (ba∗ |λ))
           = ∂b(a∗ ).(ba∗ |λ) | ϵ(a∗ ).∂b(ba∗ |λ)
           = ∅ | λ.(∂b(b).a∗ |ϵ(b).∂b(a∗ ) | ∂b(λ))
           = (λ.a∗ |∅.∂b(a∗ ) | ∅)
            = a∗ = L3
    ∂a(L2 ) = ∂a(a+ ) = a∗ = L3
    ∂b(L2 ) = ∂b(a+ ) = ∅ = LT
    ∂a(L3 ) = ∂a(a∗ ) = a∗ = L3
    ∂b(L3 ) = ∂b(a∗ ) = ∅ = LT
    ∂a(LT ) = ∂b(LT ) = ∅ = LT
                                                      54 / 55
~~~~

## Página 55

[Ver página en el PDF](Clase_ERs%20%286%29%20%281%29.pdf#page=55)

~~~~text
ER → AF
 Construyamos el autómata
              Li           =                 ∂a      ∂b   λ ∈?
              L0   a+ (ba∗ |λ)|ba+           L1      L2    No
              L1     a∗ (ba∗ |λ)             L1      L3    Si
              L2         a+                  L3      LT    No
              L3         a∗                  L3      LT    Si
              LT          ∅                  LT      LT    No
                                         a

                                     L1
                             a       a, b        b


                      L0             LT              L3   a
                                             b
                                     b       a
                                 b
                                     L2
                                                                 55 / 55
~~~~
