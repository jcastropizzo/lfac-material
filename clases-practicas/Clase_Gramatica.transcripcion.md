# Gramáticas libres de contexto — clase práctica — transcripción

[PDF original](Clase_Gramatica.pdf) · [Resumen](Clase_Gramatica.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](Clase_Gramatica.pdf#page=1)

~~~~text
Lenguajes Formales, Autómatas y
        Computabilidad
    Gramáticas Libres de Contexto




               DC-UBA


        2do cuatrimestre 2024




                                     1 / 50
~~~~

## Página 2

[Ver página en el PDF](Clase_Gramatica.pdf#page=2)

~~~~text
Agenda de hoy




   1   Definiciones
   2   Ejercicios entre todos
   3   Propiedades
   4   Ejercicio más difı́cil




                                 2 / 50
~~~~

## Página 3

[Ver página en el PDF](Clase_Gramatica.pdf#page=3)

~~~~text
       Parte I

Repaso y definiciones




                        3 / 50
~~~~

## Página 4

[Ver página en el PDF](Clase_Gramatica.pdf#page=4)

~~~~text
Ejemplo motivador



  Las gramáticas son un formalismo para expresar lenguajes con una
  notación recursiva. Recordemos informalmente cómo eran con un
  ejemplo
  Ejemplo
  Dar una gramática para el lenguaje L0 denotado por la expresión
  regular a+ (sobre el alfabeto Σ = {a}).
  Ejemplos de cadenas:




                                                                      4 / 50
~~~~

## Página 5

[Ver página en el PDF](Clase_Gramatica.pdf#page=5)

~~~~text
Ejemplo motivador



  Las gramáticas son un formalismo para expresar lenguajes con una
  notación recursiva. Recordemos informalmente cómo eran con un
  ejemplo
  Ejemplo
  Dar una gramática para el lenguaje L0 denotado por la expresión
  regular a+ (sobre el alfabeto Σ = {a}).
  Ejemplos de cadenas: a, aa, aaa, aaaa, aaaaa, . . .




                                                                      4 / 50
~~~~

## Página 6

[Ver página en el PDF](Clase_Gramatica.pdf#page=6)

~~~~text
Ejemplo motivador
  ¿Cómo podemos definir recursivamente las cadenas que pertenecen
  al lenguaje L0 = L(a+ )?




                                                                     5 / 50
~~~~

## Página 7

[Ver página en el PDF](Clase_Gramatica.pdf#page=7)

~~~~text
Ejemplo motivador
  ¿Cómo podemos definir recursivamente las cadenas que pertenecen
  al lenguaje L0 = L(a+ )?
      Caso base: a ∈ L0 .
      Caso recursivo: Si α ∈ L0 , entonces aα ∈ L0 .




                                                                     5 / 50
~~~~

## Página 8

[Ver página en el PDF](Clase_Gramatica.pdf#page=8)

~~~~text
Ejemplo motivador
  ¿Cómo podemos definir recursivamente las cadenas que pertenecen
  al lenguaje L0 = L(a+ )?
      Caso base: a ∈ L0 .
      Caso recursivo: Si α ∈ L0 , entonces aα ∈ L0 .
  ¿Y cómo lo notamos formalmente con una gramática?

                 S →a                    (base)
                 S → aS                  (recursivo)

  Podemos generar la cadena aaaa ∈ L0 de la siguiente forma,

                 S ⇒ aS                   (S → aS)
                   ⇒ aaS                  (S → aS)
                   ⇒ aaaS                 (S → aS)
                   ⇒ aaaa                   (S → a)

                                                                     5 / 50
~~~~

## Página 9

[Ver página en el PDF](Clase_Gramatica.pdf#page=9)

~~~~text
Ejemplo motivador


  ¿Y si queremos generar a∗ en lugar de a+ ?
  Para a+ tenı́amos

                              S →a
                              S → aS




                                               6 / 50
~~~~

## Página 10

[Ver página en el PDF](Clase_Gramatica.pdf#page=10)

~~~~text
Ejemplo motivador


  ¿Y si queremos generar a∗ en lugar de a+ ?
  Para a+ tenı́amos

                              S →a
                              S → aS


  Alcanza con cambiar el caso base,


                              S →λ
                              S → aS




                                               6 / 50
~~~~

## Página 11

[Ver página en el PDF](Clase_Gramatica.pdf#page=11)

~~~~text
Definición de gramática
  Gramática
  Formalmente, una gramática se describe con una 4-upla

                        G = ⟨VN , VT , P, S⟩
  donde,
      VN son los sı́mbolos no terminales.
      VT son los sı́mbolos terminales, disjuntos de VN .
      P son las producciones.
      S ∈ VN es el sı́mbolo distinguido (start).




                                                           7 / 50
~~~~

## Página 12

[Ver página en el PDF](Clase_Gramatica.pdf#page=12)

~~~~text
Definición de gramática
  Gramática
  Formalmente, una gramática se describe con una 4-upla

                        G = ⟨VN , VT , P, S⟩
  donde,
      VN son los sı́mbolos no terminales.
      VT son los sı́mbolos terminales, disjuntos de VN .
      P son las producciones.
      S ∈ VN es el sı́mbolo distinguido (start).

  Ejemplo
  En el ejemplo de a+ , tenemos

                        G = ⟨{S}, {a}, P, S⟩
                        P : S → aS | a
                                                           7 / 50
~~~~

## Página 13

[Ver página en el PDF](Clase_Gramatica.pdf#page=13)

~~~~text
Tipos de gramáticas
  Tipos de gramáticas
  Se clasifican según la forma de sus producciones, ya que esto
  determina su poder expresivo:
  Regulares

          P : A → w | wB

  donde w ∈ VT∗ y A, B ∈ VN




                                                                   8 / 50
~~~~

## Página 14

[Ver página en el PDF](Clase_Gramatica.pdf#page=14)

~~~~text
Tipos de gramáticas
  Tipos de gramáticas
  Se clasifican según la forma de sus producciones, ya que esto
  determina su poder expresivo:
  Regulares                                Libres de contexto

          P : A → w | wB                          P:A→α

  donde w ∈ VT∗ y A, B ∈ VN               donde α ∈ (VT ∪ VN )∗ y
                                          A ∈ VN




                                                                    8 / 50
~~~~

## Página 15

[Ver página en el PDF](Clase_Gramatica.pdf#page=15)

~~~~text
Tipos de gramáticas
  Tipos de gramáticas
  Se clasifican según la forma de sus producciones, ya que esto
  determina su poder expresivo:
  Regulares                                Libres de contexto

          P : A → w | wB                          P:A→α

  donde w ∈ VT∗ y A, B ∈ VN               donde α ∈ (VT ∪ VN )∗ y
                                          A ∈ VN




                         Jerarquı́a de Chomsky
                                                                    8 / 50
~~~~

## Página 16

[Ver página en el PDF](Clase_Gramatica.pdf#page=16)

~~~~text
Tipos de gramáticas

  Tipos de gramáticas
  Regulares                                Libres de contexto

           P : A → w | wB                          P:A→α

  donde w ∈ VT∗ y A, B ∈ VN                donde α ∈ (VT ∪ VN )∗ y
                                           A ∈ VN

  De las definiciones se desprende que toda gramática regular es libre
  de contexto, pero no al revés. ¿Por qué?




                                                                          9 / 50
~~~~

## Página 17

[Ver página en el PDF](Clase_Gramatica.pdf#page=17)

~~~~text
Tipos de gramáticas

  Tipos de gramáticas
  Regulares                                Libres de contexto

           P : A → w | wB                          P:A→α

  donde w ∈ VT∗ y A, B ∈ VN                donde α ∈ (VT ∪ VN )∗ y
                                           A ∈ VN

  De las definiciones se desprende que toda gramática regular es libre
  de contexto, pero no al revés. ¿Por qué?
  Ejemplo
  ¿De qué tipo era la gramática del ejemplo?

                         G = ⟨{S}, {a}, P, S⟩
                         P : S → aS | a

                                                                          9 / 50
~~~~

## Página 18

[Ver página en el PDF](Clase_Gramatica.pdf#page=18)

~~~~text
Tipos de gramáticas

  Tipos de gramáticas
  Regulares                                Libres de contexto

           P : A → w | wB                          P:A→α

  donde w ∈ VT∗ y A, B ∈ VN                donde α ∈ (VT ∪ VN )∗ y
                                           A ∈ VN

  De las definiciones se desprende que toda gramática regular es libre
  de contexto, pero no al revés. ¿Por qué?
  Ejemplo
  ¿De qué tipo era la gramática del ejemplo? Regular

                         G = ⟨{S}, {a}, P, S⟩
                         P : S → aS | a

                                                                          9 / 50
~~~~

## Página 19

[Ver página en el PDF](Clase_Gramatica.pdf#page=19)

~~~~text
Derivaciones
  Para generar una cadena, vamos a partir del sı́mbolo distinguido
  reemplazando sı́mbolos no terminales que coincidan con la cabeza
  de alguna producción por su cuerpo. Para una producción A → β,
  tenemos
                            cabeza   cuerpo
                            z}|{ z}|{
                             A → β




                                                                     10 / 50
~~~~

## Página 20

[Ver página en el PDF](Clase_Gramatica.pdf#page=20)

~~~~text
Derivaciones
  Para generar una cadena, vamos a partir del sı́mbolo distinguido
  reemplazando sı́mbolos no terminales que coincidan con la cabeza
  de alguna producción por su cuerpo. Para una producción A → β,
  tenemos
                               cabeza       cuerpo
                               z}|{ z}|{
                                A → β
  Definimos formalmente el reemplazo de sı́mbolos según
  producciones mediante la relación ⇒.
  Definición de la relación ⇒ (derivación)
  Sean G = ⟨VN , VT , P, S⟩ una GLC, A → β ∈ P y
  α, β, γ ∈ (VN ∪ VT )∗ . Decimos que αAγ deriva directamente en
  αβγ y lo notamos como

                               αAγ ⇒ αβγ
                                        G

  Si está claro quien es G , podemos omitirlo y usar directamente ⇒.
                                                                        10 / 50
~~~~

## Página 21

[Ver página en el PDF](Clase_Gramatica.pdf#page=21)

~~~~text
Lenguaje generado
     Una cadena α ∈ (VN ∪ VT )∗ es una forma sentencial si se
                                        ∗
     deriva del sı́mbolo distinguido (S ⇒ α)




                                                                11 / 50
~~~~

## Página 22

[Ver página en el PDF](Clase_Gramatica.pdf#page=22)

~~~~text
Lenguaje generado
     Una cadena α ∈ (VN ∪ VT )∗ es una forma sentencial si se
                                        ∗
     deriva del sı́mbolo distinguido (S ⇒ α)
     El lenguaje generado por una gramática G = ⟨VN , VT , P, S⟩
     son las cadenas de solo terminales a las que se puede llegar
     partiendo del sı́mbolo distinguido (formas sentenciales de
     terminales). Es decir,
                                           ∗
                     L(G ) = {w ∈ VT∗ | S ⇒ w }
            ∗
     Donde ⇒ es la clausura de Kleene de la relación ⇒, que
     representa derivar en 0 o más pasos.




                                                                    11 / 50
~~~~

## Página 23

[Ver página en el PDF](Clase_Gramatica.pdf#page=23)

~~~~text
Lenguaje generado
     Una cadena α ∈ (VN ∪ VT )∗ es una forma sentencial si se
                                        ∗
     deriva del sı́mbolo distinguido (S ⇒ α)
     El lenguaje generado por una gramática G = ⟨VN , VT , P, S⟩
     son las cadenas de solo terminales a las que se puede llegar
     partiendo del sı́mbolo distinguido (formas sentenciales de
     terminales). Es decir,
                                            ∗
                      L(G ) = {w ∈ VT∗ | S ⇒ w }
            ∗
     Donde ⇒ es la clausura de Kleene de la relación ⇒, que
     representa derivar en 0 o más pasos.
     Los lenguajes generados por las GLCs son los lenguajes libres
     de contexto.




                                                                     11 / 50
~~~~

## Página 24

[Ver página en el PDF](Clase_Gramatica.pdf#page=24)

~~~~text
Lenguaje generado
     Una cadena α ∈ (VN ∪ VT )∗ es una forma sentencial si se
                                        ∗
     deriva del sı́mbolo distinguido (S ⇒ α)
     El lenguaje generado por una gramática G = ⟨VN , VT , P, S⟩
     son las cadenas de solo terminales a las que se puede llegar
     partiendo del sı́mbolo distinguido (formas sentenciales de
     terminales). Es decir,
                                            ∗
                      L(G ) = {w ∈ VT∗ | S ⇒ w }
            ∗
     Donde ⇒ es la clausura de Kleene de la relación ⇒, que
     representa derivar en 0 o más pasos.
     Los lenguajes generados por las GLCs son los lenguajes libres
     de contexto.
     Una observación clave es que las GLCs generan lenguajes, a
     diferencia de los formalismos que vimos anteriormente que los
     reconocı́an o denotaban.
                                                                     11 / 50
~~~~

## Página 25

[Ver página en el PDF](Clase_Gramatica.pdf#page=25)

~~~~text
Volviendo al ejemplo

  Ejemplo completo L0 = L(a+ )


                        G = ⟨{S}, {a}, P, S⟩
                         P : S → aS | a


    S ⇒ aS        (S → aS)
      ⇒ aaS       (S → aS)                          ∗
                                      ⇝          S ⇒ aaaa
      ⇒ aaaS      (S → aS)
      ⇒ aaaa       (S → a)


               L(G ) = {a, aa, aaa, aaaa, . . . } = L(a+ )


                                                             12 / 50
~~~~

## Página 26

[Ver página en el PDF](Clase_Gramatica.pdf#page=26)

~~~~text
Convenciones
  Por lo general,
       Usamos letras minúsculas (a, b, c), dı́gitos (0, 1, ..., 9) y otros
       caracteres (+, paréntesis, corchetes) para terminales

                                     a ∈ VT




                                                                              13 / 50
~~~~

## Página 27

[Ver página en el PDF](Clase_Gramatica.pdf#page=27)

~~~~text
Convenciones
  Por lo general,
       Usamos letras minúsculas (a, b, c), dı́gitos (0, 1, ..., 9) y otros
       caracteres (+, paréntesis, corchetes) para terminales

                                     a ∈ VT

       Usamos letras mayúsculas (A, B, C) para no terminales

                                    A ∈ VN




                                                                              13 / 50
~~~~

## Página 28

[Ver página en el PDF](Clase_Gramatica.pdf#page=28)

~~~~text
Convenciones
  Por lo general,
       Usamos letras minúsculas (a, b, c), dı́gitos (0, 1, ..., 9) y otros
       caracteres (+, paréntesis, corchetes) para terminales

                                     a ∈ VT

       Usamos letras mayúsculas (A, B, C) para no terminales

                                    A ∈ VN

       Usamos letras minúsculas del final del alfabeto (x, w, z) para
       cadenas de terminales
                                  w ∈ VT∗




                                                                              13 / 50
~~~~

## Página 29

[Ver página en el PDF](Clase_Gramatica.pdf#page=29)

~~~~text
Convenciones
  Por lo general,
       Usamos letras minúsculas (a, b, c), dı́gitos (0, 1, ..., 9) y otros
       caracteres (+, paréntesis, corchetes) para terminales

                                     a ∈ VT

       Usamos letras mayúsculas (A, B, C) para no terminales

                                    A ∈ VN

       Usamos letras minúsculas del final del alfabeto (x, w, z) para
       cadenas de terminales
                                  w ∈ VT∗
       Usamos letras griegas minúsculas (α, β, γ) para cadenas
       compuestas de terminales y no terminales

                                α ∈ (VN ∪ VT )∗


                                                                              13 / 50
~~~~

## Página 30

[Ver página en el PDF](Clase_Gramatica.pdf#page=30)

~~~~text
Parte II

Ejercicios




             14 / 50
~~~~

## Página 31

[Ver página en el PDF](Clase_Gramatica.pdf#page=31)

~~~~text
Ejercicio 1
  Ejercicio 1
  Sea L1 = {an b n | n ∈ N0 }, dar una gramática libre de contexto
  para L1 . Ejemplos de cadenas:
       λ, ab, aabb, aaabbb, aaaabbbb ∈ L y
       a, b, aab, abb, bbaa, aabbab ∈
                                    /L




                                                                      15 / 50
~~~~

## Página 32

[Ver página en el PDF](Clase_Gramatica.pdf#page=32)

~~~~text
Ejercicio 1
  Ejercicio 1
  Sea L1 = {an b n | n ∈ N0 }, dar una gramática libre de contexto
  para L1 . Ejemplos de cadenas:
       λ, ab, aabb, aaabbb, aaaabbbb ∈ L y
       a, b, aab, abb, bbaa, aabbab ∈
                                    /L



                        G1 = ⟨{S}, {a, b}, P, S⟩
                         P : S → aSb | λ

  Veamos, por ejemplo, que la cadena aabb ∈ L(G1 ):




                                                                      15 / 50
~~~~

## Página 33

[Ver página en el PDF](Clase_Gramatica.pdf#page=33)

~~~~text
Ejercicio 1
  Ejercicio 1
  Sea L1 = {an b n | n ∈ N0 }, dar una gramática libre de contexto
  para L1 . Ejemplos de cadenas:
       λ, ab, aabb, aaabbb, aaaabbbb ∈ L y
       a, b, aab, abb, bbaa, aabbab ∈
                                    /L



                        G1 = ⟨{S}, {a, b}, P, S⟩
                         P : S → aSb | λ

  Veamos, por ejemplo, que la cadena aabb ∈ L(G1 ):

                 S ⇒ aSb ⇒ aaSbb ⇒ aaλbb = aabb
  Se puede demostrar formalmente que L(G1 ) = {an b n | n ∈ N0 }
  (con la doble inclusión), pero no vamos a hacerlo en la materia.
                                                                      15 / 50
~~~~

## Página 34

[Ver página en el PDF](Clase_Gramatica.pdf#page=34)

~~~~text
Ejercicio 2
  Ejercicio 2
  Sea L2 = {an b m | n, m ∈ N0 y n > m}, dar una GLC para L2 .
  Ejemplos de cadenas:




                                                                 16 / 50
~~~~

## Página 35

[Ver página en el PDF](Clase_Gramatica.pdf#page=35)

~~~~text
Ejercicio 2
  Ejercicio 2
  Sea L2 = {an b m | n, m ∈ N0 y n > m}, dar una GLC para L2 .
  Ejemplos de cadenas:
       a, aab, aaa, aaab, aaabb, aaaab ∈ L
       λ, ab, b, abb, aaba ∈
                           /L




                                                                 16 / 50
~~~~

## Página 36

[Ver página en el PDF](Clase_Gramatica.pdf#page=36)

~~~~text
Ejercicio 2
  Ejercicio 2
  Sea L2 = {an b m | n, m ∈ N0 y n > m}, dar una GLC para L2 .
  Ejemplos de cadenas:
       a, aab, aaa, aaab, aaabb, aaaab ∈ L
       λ, ab, b, abb, aaba ∈
                           /L


  G2 = ⟨{S, S ′ , A}, {a, b}, P, S⟩          G2′ = ⟨{S}, {a, b}, P, S⟩
  P : S → AS ′                               P : S → aSb | aS | a
          ′       ′
         S → aS b | λ
         A → aA | a

  Veamos, por ejemplo, que la cadena aaab ∈ L(G2 ):

              S ⇒ AS ′ ⇒ AaS ′ b ⇒ Aaλb ⇒ aAab ⇒ aaabbb
                                                                         16 / 50
~~~~

## Página 37

[Ver página en el PDF](Clase_Gramatica.pdf#page=37)

~~~~text
Ejercicio 2 - Validando solución
  Ejercicio 2
  Sea L2 = {an b m | n, m ∈ N0 y n > m}, dar una GLC para L2 .

  Para convencernos de que la gramática genera el lenguaje que
  queremos, podemos pensar intuitivamente en el lenguaje generado
  por cada sı́mbolo no terminal.




                                                                    17 / 50
~~~~

## Página 38

[Ver página en el PDF](Clase_Gramatica.pdf#page=38)

~~~~text
Ejercicio 2 - Validando solución
  Ejercicio 2
  Sea L2 = {an b m | n, m ∈ N0 y n > m}, dar una GLC para L2 .

  Para convencernos de que la gramática genera el lenguaje que
  queremos, podemos pensar intuitivamente en el lenguaje generado
  por cada sı́mbolo no terminal.


                G2 = ⟨{S, S ′ , A}, {a, b}, P, S⟩
                P : S → AS ′                      (a+ an b n )
                       S ′ → aS ′ b | λ           (an b n )
                       A → aA | a                 (a+ )

  luego, podemos interpretar a+ como ak , k > 0. Con lo que

                  a+ an b n = ak an b n = ak+n b n = am b n

  y m = n + k > n ⇐⇒ k > 0 ✓.
                                                                    17 / 50
~~~~

## Página 39

[Ver página en el PDF](Clase_Gramatica.pdf#page=39)

~~~~text
Ejercicio 2 - Casos de test

  Usemos las cadenas que pertenecen o no al lenguaje como casos de
  test para darnos más confianza de que es correcta.

     Cadena    ¿Generada?
     a             ✓
     aab           ✓
     aaa           ✓                 G2 = ⟨{S, S ′ , A}, {a, b}, P, S⟩
     aaab          ✓
                                      P : S → AS ′
     aaabb         ✓
     λ             ✗                        S ′ → aS ′ b | λ
     ab            ✗                        A → aA | a
     b             ✗
     abbb          ✗



                                                                         18 / 50
~~~~

## Página 40

[Ver página en el PDF](Clase_Gramatica.pdf#page=40)

~~~~text
Ejercicio 3
  Ejercicio 3
  Sea L3 = {an b n c m d m | n, m ∈ N0 }, dar una GLC para L3 .
  Ejemplos de cadenas:




                                                                  19 / 50
~~~~

## Página 41

[Ver página en el PDF](Clase_Gramatica.pdf#page=41)

~~~~text
Ejercicio 3
  Ejercicio 3
  Sea L3 = {an b n c m d m | n, m ∈ N0 }, dar una GLC para L3 .
  Ejemplos de cadenas:
       λ, abcd, aabbcd, ab, cd, aaabbbccdd ∈ L3
       ad, bc, aabcd, aabbcdd, aabbcdab ∈
                                        / L3




                                                                  19 / 50
~~~~

## Página 42

[Ver página en el PDF](Clase_Gramatica.pdf#page=42)

~~~~text
Ejercicio 3
  Ejercicio 3
  Sea L3 = {an b n c m d m | n, m ∈ N0 }, dar una GLC para L3 .
  Ejemplos de cadenas:
       λ, abcd, aabbcd, ab, cd, aaabbbccdd ∈ L3
       ad, bc, aabcd, aabbcdd, aabbcdab ∈
                                        / L3


                  G3 = ⟨{S, N, M}, {a, b, c, d}, P, S⟩
                   P : S → NM
                         N → aNb | λ
                         M → cMd | λ
  Veamos, por ejemplo, que la cadena aabbcd ∈ L(G3 ):



                                                                  19 / 50
~~~~

## Página 43

[Ver página en el PDF](Clase_Gramatica.pdf#page=43)

~~~~text
Ejercicio 3
  Ejercicio 3
  Sea L3 = {an b n c m d m | n, m ∈ N0 }, dar una GLC para L3 .
  Ejemplos de cadenas:
       λ, abcd, aabbcd, ab, cd, aaabbbccdd ∈ L3
       ad, bc, aabcd, aabbcdd, aabbcdab ∈
                                        / L3


                  G3 = ⟨{S, N, M}, {a, b, c, d}, P, S⟩
                   P : S → NM
                         N → aNb | λ
                         M → cMd | λ
  Veamos, por ejemplo, que la cadena aabbcd ∈ L(G3 ):
  S ⇒ NM ⇒ aNbM ⇒ aaNbbM ⇒ aabbM ⇒ aabbcMd ⇒ aabbcd
  ¿Hay otras derivaciones posibles?
                                                                  19 / 50
~~~~

## Página 44

[Ver página en el PDF](Clase_Gramatica.pdf#page=44)

~~~~text
Derivaciones L y R

              S → NM      N → aNb | λ    M → cMd | λ
  Hay más de una derivación para la cadena aabbcd:
Reemplazando siempre el primer
no terminal de la izquierda:

    S ⇒ NM ⇒ aNbM
       L      L
      ⇒ aaNbbM
       L
      ⇒ aaλbbM
       L
      ⇒ aabbcMd
       L
      ⇒ aabbcλd = aabbcd
       L




                                                       20 / 50
~~~~

## Página 45

[Ver página en el PDF](Clase_Gramatica.pdf#page=45)

~~~~text
Derivaciones L y R

              S → NM      N → aNb | λ    M → cMd | λ
  Hay más de una derivación para la cadena aabbcd:
Reemplazando siempre el primer      Reemplazando siempre el de la
no terminal de la izquierda:        derecha:

    S ⇒ NM ⇒ aNbM                        S ⇒ NM ⇒ NcMd
       L      L                             R      R
      ⇒ aaNbbM                             ⇒ Ncλd
       L                                    R
      ⇒ aaλbbM                             ⇒ aNbcd
       L                                    R
      ⇒ aabbcMd                            ⇒ aaNbbcd
       L                                    R
      ⇒ aabbcλd = aabbcd                   ⇒ aaλbbcd = aabbcd
       L                                    R




                                                                    20 / 50
~~~~

## Página 46

[Ver página en el PDF](Clase_Gramatica.pdf#page=46)

~~~~text
Derivaciones L y R

              S → NM      N → aNb | λ    M → cMd | λ
  Hay más de una derivación para la cadena aabbcd:
Reemplazando siempre el primer      Reemplazando siempre el de la
no terminal de la izquierda:        derecha:

    S ⇒ NM ⇒ aNbM                        S ⇒ NM ⇒ NcMd
       L      L                             R      R
      ⇒ aaNbbM                             ⇒ Ncλd
       L                                    R
      ⇒ aaλbbM                             ⇒ aNbcd
       L                                    R
      ⇒ aabbcMd                            ⇒ aaNbbcd
       L                                    R
      ⇒ aabbcλd = aabbcd                   ⇒ aaλbbcd = aabbcd
       L                                    R
  Y otras más, por ejemplo:
             S ⇒ NM ⇒ NcMd ⇒ aNbcMd
                  ⇒ aaNbbcMd ⇒ aaNbbcλd ⇒ aabλbcd
                                                                    20 / 50
~~~~

## Página 47

[Ver página en el PDF](Clase_Gramatica.pdf#page=47)

~~~~text
Derivaciones L y R


  Definición de derivaciones L y R
  Sea G = ⟨VN , VT , P, S⟩ una gramática libre de contexto.
      Una derivación más a la izquierda es una derivación
      w Aα ⇒ w βα tal que
             L
           A → β ∈ P,
           w ∈ VT∗ , α ∈ (VT ∪ VN )∗ ,
           A es el primer sı́mbolo no terminal desde la izquierda.




                                                                     21 / 50
~~~~

## Página 48

[Ver página en el PDF](Clase_Gramatica.pdf#page=48)

~~~~text
Derivaciones L y R


  Definición de derivaciones L y R
  Sea G = ⟨VN , VT , P, S⟩ una gramática libre de contexto.
      Una derivación más a la izquierda es una derivación
      w Aα ⇒ w βα tal que
             L
           A → β ∈ P,
           w ∈ VT∗ , α ∈ (VT ∪ VN )∗ ,
           A es el primer sı́mbolo no terminal desde la izquierda.
      Una derivación más a la derecha es una derivación
      αAw ⇒ αβw tal que
             R
           A → β ∈ P,
           w ∈ VT∗ , α ∈ (VT ∪ VN )∗ ,
           A es el primer sı́mbolo no terminal desde la derecha.




                                                                     21 / 50
~~~~

## Página 49

[Ver página en el PDF](Clase_Gramatica.pdf#page=49)

~~~~text
Árboles de derivación
  Volviendo al ejemplo, ambas derivaciones se pueden representar
  con un único árbol que abstrae el orden en el cuál se aplicaron.
                                                     2
       S ⇒ NM ⇒ aNbM ⇒ aaNbbM ⇒ aabbM ⇒ aabbcd
          L       L         L            L           L
       S ⇒ NM ⇒ NcMd ⇒ Ncd ⇒ aNbcd ⇒ aaNbbcd ⇒ aabbcd
         R        R         R       R          R             R




                                                                        22 / 50
~~~~

## Página 50

[Ver página en el PDF](Clase_Gramatica.pdf#page=50)

~~~~text
Árboles de derivación
     Volviendo al ejemplo, ambas derivaciones se pueden representar
     con un único árbol que abstrae el orden en el cuál se aplicaron.
                                                         2
          S ⇒ NM ⇒ aNbM ⇒ aaNbbM ⇒ aabbM ⇒ aabbcd
              L       L           L            L         L
          S ⇒ NM ⇒ NcMd ⇒ Ncd ⇒ aNbcd ⇒ aaNbbcd ⇒ aabbcd
              R       R           R       R         R           R

                      S                       G3 = ⟨{S, N, M}, {a, b}, P, S⟩
                                              P : S → NM
         N                    M                     N → aNb | λ
                                                    M → cMd | λ
 a       N        b       c   M       d


 a       N        b           λ


          λ
                                                                           22 / 50
~~~~

## Página 51

[Ver página en el PDF](Clase_Gramatica.pdf#page=51)

~~~~text
Árboles de derivación

  Definición de árbol de derivación
  Un árbol de derivación de una gramática G = ⟨VN , VT , P, S⟩ es
  aquel que cumple con las siguientes condiciones.
     La raı́z es el sı́mbolo distinguido S.
                                                               S
     Cada nodo interno es un no terminal.
     Cada hoja es o un terminal, o λ.                    N          M

     Si un nodo interno es A y sus hijos               a N b       c M d
     X1 , X2 , . . . , Xk entonces
     A → X1 X2 . . . Xk ∈ P.                           a N b        λ
     Si un vértice es λ, entonces es una hoja y
     es el único hijo de su padre.                      λ


  Hay una correspondencia uno a uno entre árboles de derivación,
  derivaciones más a la izquierda y derivaciones más a la derecha.

                                                                           23 / 50
~~~~

## Página 52

[Ver página en el PDF](Clase_Gramatica.pdf#page=52)

~~~~text
Errores comunes en árboles de derivación
  ¡Ojo! Errores comunes
       Los dibujamos como ejes y no arcos dirigidos
      Hay un nodo por sı́mbolo


               S                                      S


          N         M                          N           M


         aNb       cMd                      a N b         c M d


         aNb         λ                      a N b          λ


          λ                                    λ

               ✗                                      ✓
                                                                  24 / 50
~~~~

## Página 53

[Ver página en el PDF](Clase_Gramatica.pdf#page=53)

~~~~text
¿Para qué sirven las GLCs?

      Las gramáticas libres de contexto se suelen usar en los
      compiladores para describir la sintaxis de lenguajes de
      programación.




                                                                 25 / 50
~~~~

## Página 54

[Ver página en el PDF](Clase_Gramatica.pdf#page=54)

~~~~text
¿Para qué sirven las GLCs?

      Las gramáticas libres de contexto se suelen usar en los
      compiladores para describir la sintaxis de lenguajes de
      programación.
      Los árboles de derivación son usados para representar la
      estructura de los programas.




                                                                   25 / 50
~~~~

## Página 55

[Ver página en el PDF](Clase_Gramatica.pdf#page=55)

~~~~text
¿Para qué sirven las GLCs?

      Las gramáticas libres de contexto se suelen usar en los
      compiladores para describir la sintaxis de lenguajes de
      programación.
      Los árboles de derivación son usados para representar la
      estructura de los programas.
      Existe una forma automática de generar a partir de una
      descripción de una gramática un parser, el componente del
      compilador que descubre la estructura del programa y verifica
      que sea sintácticamente correcto.




                                                                      25 / 50
~~~~

## Página 56

[Ver página en el PDF](Clase_Gramatica.pdf#page=56)

~~~~text
¿Para qué sirven las GLCs?

      Las gramáticas libres de contexto se suelen usar en los
      compiladores para describir la sintaxis de lenguajes de
      programación.
      Los árboles de derivación son usados para representar la
      estructura de los programas.
      Existe una forma automática de generar a partir de una
      descripción de una gramática un parser, el componente del
      compilador que descubre la estructura del programa y verifica
      que sea sintácticamente correcto.
      La gramática tiene que expresar algo, los árboles que genera
      tienen que capturar la estructura de la cadena.




                                                                       25 / 50
~~~~

## Página 57

[Ver página en el PDF](Clase_Gramatica.pdf#page=57)

~~~~text
¿Para qué sirven las GLCs?

      Las gramáticas libres de contexto se suelen usar en los
      compiladores para describir la sintaxis de lenguajes de
      programación.
      Los árboles de derivación son usados para representar la
      estructura de los programas.
      Existe una forma automática de generar a partir de una
      descripción de una gramática un parser, el componente del
      compilador que descubre la estructura del programa y verifica
      que sea sintácticamente correcto.
      La gramática tiene que expresar algo, los árboles que genera
      tienen que capturar la estructura de la cadena.
      Nos vamos a enfocar en esto en esta segunda mitad de la
      materia.


                                                                       25 / 50
~~~~

## Página 58

[Ver página en el PDF](Clase_Gramatica.pdf#page=58)

~~~~text
Ejercicio 4
  Ejercicio 4
  Sea L4 el lenguaje de expresiones aritméticas con variables sobre el
  alfabeto {id, (, ), +, ×}, donde los paréntesis son opcionales. Dar
  una GLC que lo genere.
  Ejemplos de cadenas que pertenecen a L4 :
      id
      id + id, id × id
      id + id × id, (id + id) × (id + id)




                                                                          26 / 50
~~~~

## Página 59

[Ver página en el PDF](Clase_Gramatica.pdf#page=59)

~~~~text
Ejercicio 4
  Ejercicio 4
  Sea L4 el lenguaje de expresiones aritméticas con variables sobre el
  alfabeto {id, (, ), +, ×}, donde los paréntesis son opcionales. Dar
  una GLC que lo genere.
  Ejemplos de cadenas que pertenecen a L4 :
      id
      id + id, id × id
      id + id × id, (id + id) × (id + id)


                   G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                     P :E → E +E
                            | E ×E
                            | (E )
                            | id
                                                                          26 / 50
~~~~

## Página 60

[Ver página en el PDF](Clase_Gramatica.pdf#page=60)

~~~~text
Ejercicio 4



                   G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                   P : E → E + E | E × E | (E ) | id

  Veamos una derivación para id + id × id.
              E


        E     +    E


        id    E    ×    E


              id        id




                                                          27 / 50
~~~~

## Página 61

[Ver página en el PDF](Clase_Gramatica.pdf#page=61)

~~~~text
Ejercicio 4



                   G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                   P : E → E + E | E × E | (E ) | id

  Veamos una derivación para id + id × id.
              E                                               E


        E     +    E                                      E   ×    E


        id    E    ×    E                         E       +   E    id


              id        id                        id          id




                                                                        27 / 50
~~~~

## Página 62

[Ver página en el PDF](Clase_Gramatica.pdf#page=62)

~~~~text
Ejercicio 4


                   G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                   P : E → E + E | E × E | (E ) | id

  Veamos una derivación para id + id × id.
              E                                               E


         E    +     E                                     E   ×    E


        id    E     ×    E                        E       +   E    id


              id         id                       id          id


         id + (id × id)                            (id + id) × id


                                                                        27 / 50
~~~~

## Página 63

[Ver página en el PDF](Clase_Gramatica.pdf#page=63)

~~~~text
Ejercicio 4


                   G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                   P : E → E + E | E × E | (E ) | id

  Veamos una derivación para id + id × id. ¡Hay más de una! Y una
  sola representa la precedencia usual
              E                                               E


        E     +     E                                     E   ×    E


        id    E     ×    E                        E       +   E    id


              id         id                       id          id


         id + (id × id)                            (id + id) × id

                                                                        27 / 50
~~~~

## Página 64

[Ver página en el PDF](Clase_Gramatica.pdf#page=64)

~~~~text
Ejercicio 4


                   G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                   P : E → E + E | E × E | (E ) | id

  Veamos una derivación para id + id × id. ¡Hay más de una! Y una
  sola representa la precedencia usual
              E                                               E


        E     +     E                                     E   ×    E


        id    E     ×    E                        E       +   E    id


              id         id                       id          id


         id + (id × id)                            (id + id) × id

                                                                        27 / 50
~~~~

## Página 65

[Ver página en el PDF](Clase_Gramatica.pdf#page=65)

~~~~text
Ambigüedad



  Gramática ambigua
  Decimos que una gramática libre de contexto G es ambigua si
  existe α ∈ L(G ) para la cuál hay más de un árbol de derivación
  distinto (o, equivalentemente, más de una derivación L / R).


  ¿Cómo probamos que es una gramática ambigua? Basta con
  exhibir dos árboles de derivación distintos para alguna cadena.




                                                                        28 / 50
~~~~

## Página 66

[Ver página en el PDF](Clase_Gramatica.pdf#page=66)

~~~~text
Ambigüedad



  Gramática ambigua
  Decimos que una gramática libre de contexto G es ambigua si
  existe α ∈ L(G ) para la cuál hay más de un árbol de derivación
  distinto (o, equivalentemente, más de una derivación L / R).


  ¿Cómo probamos que es una gramática ambigua? Basta con
  exhibir dos árboles de derivación distintos para alguna cadena.

  ¡G4 es ambigua! Mostramos que tiene dos árboles de derivación
  diferentes para la cadena id + id × id.




                                                                        28 / 50
~~~~

## Página 67

[Ver página en el PDF](Clase_Gramatica.pdf#page=67)

~~~~text
¿Por qué es un problema?




      Como dijimos antes, para el proceso de parsing los árboles de
      derivación representarán la estructura de la cadena.
      A partir de ellos vamos a querer hacer cómputos.
      Si fueramos a reemplazar los identificadores por números,
      dependiendo de la estructura que nos dé la gramática
      obtendrı́amos resultados diferentes, lo cual no es deseable
      para un lenguaje de programación.




                                                                       29 / 50
~~~~

## Página 68

[Ver página en el PDF](Clase_Gramatica.pdf#page=68)

~~~~text
Desambiguación



  ¿Cómo desambiguamos G4 ?

                G4 = ⟨{E }, {id, (, ), +, ×}, P, E ⟩
                 P : E → E + E | E × E | (E ) | id

  Problema: No define ni la precedencia ni la asociatividad.
  Las siguientes cadenas generan ambigüedad:
      id + id + id y id × id × id (asociatividad)
      id + id × id y id × id + id (precedencia)




                                                               30 / 50
~~~~

## Página 69

[Ver página en el PDF](Clase_Gramatica.pdf#page=69)

~~~~text
Repaso precedencia y asociatividad

  ¿Qué era la precedencia?
  Nos dice cuales operadores se aplican primero. Por ejemplo, ×
  tiene mayor precedencia que +, por lo que 1 + 2 × 3 = 1 + (2 × 3).

  ¿Qué era la asociatividad?
  Nos dice en qué dirección asocian. Usualmente todos los
  operadores aritméticos asocian a izquierda, por lo que

                       1 + 2 + 3 = (1 + 2) + 3.

  Para + y × no cambia el resultado ya que ambas operaciones son
  asociativas (aunque generen ambiguedad). Pero si tuvieramos la
  resta,

           1 − 3 − 2 = (1 − 3) − 2 = −4 ̸= 1 − (3 − 2) = 0

                                                                       31 / 50
~~~~

## Página 70

[Ver página en el PDF](Clase_Gramatica.pdf#page=70)

~~~~text
Desambiguación
  Queremos que la gramática nos de árboles que cumplan con las
  siguientes precedencias y asociatividades, ordenadas de menos a
  más precedentes.
                     Operador     Asociatividad
                     +            Izquierda
                     ×            Izquierda
                     (·), id      -
      Queremos restringir la gramática para forzarlo.
      Intuitivamente, queremos que los operadores con menor
      precedencia aparezcan “más arriba” en el árbol de derivación
      (para que se evalúen más tarde) y las de mayor precedencia
      “más abajo” (para que se evalúen primero). Los paréntesis
      reinician la precedencia.
      Para la asociatividad a la izquierda, queremos permitir que
      dentro del mismo nivel de precedencia se “expandan”
      solamente hacia la izquierda.
                                                                        32 / 50
~~~~

## Página 71

[Ver página en el PDF](Clase_Gramatica.pdf#page=71)

~~~~text
Precedencia

      El problema es la producción E → E × E , que nos permite
      tener el × más arriba y dentro expandir alguna de las E por
      E → E + E.
      Para evitarlo, jerarquizamos la gramática mediante no
      terminales. Primero generamos los + (expresiones), luego los
      × (términos) y finalmente los identificadores o paréntesis
      (factores)

              E →E +E |T                  (expresiones)
              T →T ×T |F                  (términos)
              F → (E ) | id               (factores)


  Queda como ejercicio verificar que de esta forma no tenemos
  problemas con la precedencia (cadenas id + id × id y id × id + id)

                                                                       33 / 50
~~~~

## Página 72

[Ver página en el PDF](Clase_Gramatica.pdf#page=72)

~~~~text
Asociatividad


  Tenemos

            E →E +E |T      (expresiones)
            T →T ×T |F      (términos)
            F → (E ) | id   (factores)




                                            34 / 50
~~~~

## Página 73

[Ver página en el PDF](Clase_Gramatica.pdf#page=73)

~~~~text
Asociatividad


  Tenemos

             E →E +E |T                  (expresiones)
             T →T ×T |F                  (términos)
             F → (E ) | id               (factores)


      Pero nos sigue generando ambigüedades con la asociatividad,
      por las producciones E → E + E para la suma y T → T × T
      para la multiplicación.
      Nos quedamos con las que asocian a izquierda, E → E + T y
      T → T × F.



                                                                     34 / 50
~~~~

## Página 74

[Ver página en el PDF](Clase_Gramatica.pdf#page=74)

~~~~text
Gramática desambiguada


  La gramática final queda


                G4′ = ⟨{E , T , F }, {id, (,), +, ×}, P, E ⟩
                 P : E →E +T |T              (expresiones)
                       T →T ×F |F               (términos)
                       F → (E ) | id             (factores)


  Seguimos necesitando las producciones E → T y T → F para
  permitir expresiones sin + y sin × respectivamente.




                                                               35 / 50
~~~~

## Página 75

[Ver página en el PDF](Clase_Gramatica.pdf#page=75)

~~~~text
Desambiguación

  Derivación de id + id × id

           E


    E      +     T
                                G4′ = ⟨{E , T , F }, {id, (, ), +, ×}, P, E ⟩
                                 P : E →E +T |T
    T      T     ×      F
                                       T →T ×F |F
                                       F → (E ) | id
    F      F           id


    id     id



                                                                         36 / 50
~~~~

## Página 76

[Ver página en el PDF](Clase_Gramatica.pdf#page=76)

~~~~text
Ambigüedad intrı́nseca

  Definición de ambigüedad intrı́nseca
  Decimos que un lenguaje libre de contexto (¡no gramática!) es
  intrı́nsecamente ambiguo si toda gramática que lo genera es
  ambigua.

  Consecuencia
  ¡No siempre vamos a poder desambiguar una gramática y
  mantener lenguaje generado!




                                                                   37 / 50
~~~~

## Página 77

[Ver página en el PDF](Clase_Gramatica.pdf#page=77)

~~~~text
Ambigüedad intrı́nseca

  Definición de ambigüedad intrı́nseca
  Decimos que un lenguaje libre de contexto (¡no gramática!) es
  intrı́nsecamente ambiguo si toda gramática que lo genera es
  ambigua.

  Consecuencia
  ¡No siempre vamos a poder desambiguar una gramática y
  mantener lenguaje generado!

  Ejemplo
  El siguiente lenguaje es intrı́nsecamente ambiguo

        L = {an b n c m d m | n, m ≥ 1} ∪ {an b m c m d n | n, m ≥ 1}


                                                                        37 / 50
~~~~

## Página 78

[Ver página en el PDF](Clase_Gramatica.pdf#page=78)

~~~~text
Ejercicio 5
  Ejercicio 5
  Dar una gramática libre de contexto para el lenguaje de cadenas de
  paréntesis balanceados.
  Ejemplos de cadenas:
  λ, (), ()(), (()), ()(()), (())() ∈ L5




                                                                        38 / 50
~~~~

## Página 79

[Ver página en el PDF](Clase_Gramatica.pdf#page=79)

~~~~text
Ejercicio 5
  Ejercicio 5
  Dar una gramática libre de contexto para el lenguaje de cadenas de
  paréntesis balanceados.
  Ejemplos de cadenas:
  λ, (), ()(), (()), ()(()), (())() ∈ L5



                       G5 = ⟨{S}, {(, )}, P, S⟩
                        P : S → (S) | SS | λ




                                                                        38 / 50
~~~~

## Página 80

[Ver página en el PDF](Clase_Gramatica.pdf#page=80)

~~~~text
Ejercicio 5
  Ejercicio 5
  Dar una gramática libre de contexto para el lenguaje de cadenas de
  paréntesis balanceados.
  Ejemplos de cadenas:
  λ, (), ()(), (()), ()(()), (())() ∈ L5



                       G5 = ⟨{S}, {(, )}, P, S⟩
                        P : S → (S) | SS | λ

      ¿Es una gramática ambigua?




                                                                        38 / 50
~~~~

## Página 81

[Ver página en el PDF](Clase_Gramatica.pdf#page=81)

~~~~text
Ejercicio 5
  Ejercicio 5
  Dar una gramática libre de contexto para el lenguaje de cadenas de
  paréntesis balanceados.
  Ejemplos de cadenas:
  λ, (), ()(), (()), ()(()), (())() ∈ L5



                        G5 = ⟨{S}, {(, )}, P, S⟩
                        P : S → (S) | SS | λ

      ¿Es una gramática ambigua? Si, hay más de un árbol de
      derivación para la cadena ()()().
      Y también para la cadena λ,
           S ⇒λ
              L
           S ⇒ SS ⇒ λS ⇒ λλ = λ
              L     L     L

                                                                        38 / 50
~~~~

## Página 82

[Ver página en el PDF](Clase_Gramatica.pdf#page=82)

~~~~text
Ejercicio 5

                         G5 = ⟨{S}, {(, )}, P, S⟩
                         P : S → (S) | SS | λ

  Árboles de derivación para ()()()

                     S                              S


          S                  S             S                S


    S            S        ( S )         ( S )           S         S


  ( S )       ( S )          λ             λ        ( S )       ( S )


    λ           λ                                       λ         λ
                                                                        39 / 50
~~~~

## Página 83

[Ver página en el PDF](Clase_Gramatica.pdf#page=83)

~~~~text
Ejercicio 5



  ¡La producción que genera la ambigüedad es S → SS! Se puede
  aplicar a cualquiera de los dos subárboles,

              S                                          S


         S            S                          S           S


                  S       S                  S       S




                                                                  40 / 50
~~~~

## Página 84

[Ver página en el PDF](Clase_Gramatica.pdf#page=84)

~~~~text
Ejercicio 5



  ¡La producción que genera la ambigüedad es S → SS! Se puede
  aplicar a cualquiera de los dos subárboles,

              S                                          S


         S            S                          S           S


                  S       S                  S       S

  ¿Será intrı́nsecamente ambiguo?




                                                                  40 / 50
~~~~

## Página 85

[Ver página en el PDF](Clase_Gramatica.pdf#page=85)

~~~~text
Desambiguación de paréntesis balanceados
      Podemos pensar que hay dos operadores, el unario (·) y la
      concatenación.
      S → SS nos genera una ambigüedad de asociatividad en la
      concatenación (que no cambia en nada el resultado final ni la
      estructura de forma significativa)
      Para solucionarlo podemos separar en dos niveles, y forzar solo
      asociatividad a derecha
                                S → TS | λ
                               T → (S)
      Como T no es más que un renombre podemos quitarlo
  Concluimos que no es intrı́nsecamente ambiguo, ya que la siguiente
  gramática no ambigua genera el lenguaje.
                       G5′ = ⟨{S}, {(, )}, P, S⟩
                       P : S → (S)S | λ
                                                                        41 / 50
~~~~

## Página 86

[Ver página en el PDF](Clase_Gramatica.pdf#page=86)

~~~~text
Propiedades

  Sean L1 = L(⟨VN1 , VT1 , P1 , S1 ⟩), L2 = L(⟨VN2 , VT2 , P2 , S2 ⟩)
  lenguajes libres de contexto.
       L1 ∪ L2




                                                                        42 / 50
~~~~

## Página 87

[Ver página en el PDF](Clase_Gramatica.pdf#page=87)

~~~~text
Propiedades

  Sean L1 = L(⟨VN1 , VT1 , P1 , S1 ⟩), L2 = L(⟨VN2 , VT2 , P2 , S2 ⟩)
  lenguajes libres de contexto.
       L1 ∪ L2 es libre de contexto (cerrados por unión)
       Dem: Generado por (Con S ∈   / (VN1 ∪ VN2 ))
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 | S2 }, S⟩
       L1 L2




                                                                        42 / 50
~~~~

## Página 88

[Ver página en el PDF](Clase_Gramatica.pdf#page=88)

~~~~text
Propiedades

  Sean L1 = L(⟨VN1 , VT1 , P1 , S1 ⟩), L2 = L(⟨VN2 , VT2 , P2 , S2 ⟩)
  lenguajes libres de contexto.
       L1 ∪ L2 es libre de contexto (cerrados por unión)
       Dem: Generado por (Con S ∈   / (VN1 ∪ VN2 ))
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 | S2 }, S⟩
       L1 L2 es libre de contexto (cerrados por concatenación)
       Dem: Generado por (Idem S)
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 S2 }, S⟩
       L1 ∩ L2




                                                                        42 / 50
~~~~

## Página 89

[Ver página en el PDF](Clase_Gramatica.pdf#page=89)

~~~~text
Propiedades

  Sean L1 = L(⟨VN1 , VT1 , P1 , S1 ⟩), L2 = L(⟨VN2 , VT2 , P2 , S2 ⟩)
  lenguajes libres de contexto.
       L1 ∪ L2 es libre de contexto (cerrados por unión)
       Dem: Generado por (Con S ∈   / (VN1 ∪ VN2 ))
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 | S2 }, S⟩
       L1 L2 es libre de contexto (cerrados por concatenación)
       Dem: Generado por (Idem S)
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 S2 }, S⟩
       L1 ∩ L2 no necesariamente es libre de contexto.
       Contraejemplo: an b n c m ∩ am b n c n = an b n c n no es libre de
       contexto (se puede ver con pumping).
       L+
        1




                                                                            42 / 50
~~~~

## Página 90

[Ver página en el PDF](Clase_Gramatica.pdf#page=90)

~~~~text
Propiedades

  Sean L1 = L(⟨VN1 , VT1 , P1 , S1 ⟩), L2 = L(⟨VN2 , VT2 , P2 , S2 ⟩)
  lenguajes libres de contexto.
       L1 ∪ L2 es libre de contexto (cerrados por unión)
       Dem: Generado por (Con S ∈   / (VN1 ∪ VN2 ))
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 | S2 }, S⟩
       L1 L2 es libre de contexto (cerrados por concatenación)
       Dem: Generado por (Idem S)
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 S2 }, S⟩
       L1 ∩ L2 no necesariamente es libre de contexto.
       Contraejemplo: an b n c m ∩ am b n c n = an b n c n no es libre de
       contexto (se puede ver con pumping).
       L+
        1 es libre de contexto (cerrados por clausura positiva)
       Dem: Generado por (Idem S)
       G = ⟨VN1 ∪ VN2 ∪ {S}, VT1 ∪ VT2 , P1 ∪ P2 ∪ {S → S1 S | S1 }, S⟩


                                                                            42 / 50
~~~~

## Página 91

[Ver página en el PDF](Clase_Gramatica.pdf#page=91)

~~~~text
        Parte III

Ejercicio más complicado




                            43 / 50
~~~~

## Página 92

[Ver página en el PDF](Clase_Gramatica.pdf#page=92)

~~~~text
Ejercicio más complicado

  Ejercicio
  Dar una GLC para L = {0n 12m | n ̸= m}

  Ejemplos de cadenas que pertenecen al lenguaje:




                                                    44 / 50
~~~~

## Página 93

[Ver página en el PDF](Clase_Gramatica.pdf#page=93)

~~~~text
Ejercicio más complicado

  Ejercicio
  Dar una GLC para L = {0n 12m | n ̸= m}

  Ejemplos de cadenas que pertenecen al lenguaje:
       0, 00, 0+ , (11)+ , 0011, 00011, 0001111 ∈ L
       λ, 011, 0111, 0011111 ∈
                             /L




                                                      44 / 50
~~~~

## Página 94

[Ver página en el PDF](Clase_Gramatica.pdf#page=94)

~~~~text
Ejercicio más complicado

  Ejercicio
  Dar una GLC para L = {0n 12m | n ̸= m}

  Ejemplos de cadenas que pertenecen al lenguaje:
       0, 00, 0+ , (11)+ , 0011, 00011, 0001111 ∈ L
       λ, 011, 0111, 0011111 ∈
                             /L
  Obs: {0n 12m | n ̸= m} = {0n (11)m | n ̸= m}




                                                      44 / 50
~~~~

## Página 95

[Ver página en el PDF](Clase_Gramatica.pdf#page=95)

~~~~text
Ejercicio más complicado

  Ejercicio
  Dar una GLC para L = {0n 12m | n ̸= m}

  Ejemplos de cadenas que pertenecen al lenguaje:
       0, 00, 0+ , (11)+ , 0011, 00011, 0001111 ∈ L
       λ, 011, 0111, 0011111 ∈
                             /L
  Obs: {0n 12m | n ̸= m} = {0n (11)m | n ̸= m}
  Pista: Es parecido a L2 = {an b m | n > m}




                                                      44 / 50
~~~~

## Página 96

[Ver página en el PDF](Clase_Gramatica.pdf#page=96)

~~~~text
Ejercicio más complicado

  Ejercicio
  Dar una GLC para L = {0n 12m | n ̸= m}

  Ejemplos de cadenas que pertenecen al lenguaje:
       0, 00, 0+ , (11)+ , 0011, 00011, 0001111 ∈ L
       λ, 011, 0111, 0011111 ∈
                             /L
  Obs: {0n 12m | n ̸= m} = {0n (11)m | n ̸= m}
  Pista: Es parecido a L2 = {an b m | n > m}


 G = ⟨{S, B, Z , U}, {0, 1}, P, S⟩      G ′ = ⟨{S, Z , U}, {0, 1}, P ′ , S⟩
 P : S → ZB | BU                        P ′ : S → 0S11 | Z | U
       B → 0B11 | λ                            Z → 0Z | 0
       Z → 0Z | 0                              U → 11U | 11
       U → 11U | 11
                                                                              44 / 50
~~~~

## Página 97

[Ver página en el PDF](Clase_Gramatica.pdf#page=97)

~~~~text
2c2018 1p - Ej 4

  2c2018 1p - Ej 4
  Dar una GLC para L = {0n 12m | n ̸= m}

  Veamos por ejemplo la derivación de 00001111

               S
                                    G = ⟨{S, B, Z , U}, {0, 1}, P, S⟩
       Z              B             P : S → ZB | BU
                                           B → 0B11 | λ
      0 Z          0 B 1 1                 Z → 0Z | 0
                                           U → 11U | 11
           0       0 1 1


                                                                    45 / 50
~~~~

## Página 98

[Ver página en el PDF](Clase_Gramatica.pdf#page=98)

~~~~text
               Parte IV

Gramáticas sensibles al contexto y sin
             restricciones




                                          46 / 50
~~~~

## Página 99

[Ver página en el PDF](Clase_Gramatica.pdf#page=99)

~~~~text
Gramáticas sensibles al contexto y sin restricciones



  Tipo 1 y 0
  Sensibles al contexto                    Sin restricciones

             P:α→β                                P:α→β

  donde , β ∈ (VT ∪ VN )+ y                donde (VT ∪ VN )+ y
  |α| ≤ |β| (Se permite S → λ, y S         β ∈ (VT ∪ VN )∗
  no aparece en el lado derecho)

  Es fácil ver que toda GSC es una GSR.




                                                                 47 / 50
~~~~

## Página 100

[Ver página en el PDF](Clase_Gramatica.pdf#page=100)

~~~~text
Gramáticas sensibles al contexto - Ejemplo


  Similar Ej 10.c
  Dada la siguiente gramática decidir de que tipo es y describir el
  lenguaje generado.


                   G =       ⟨{S, B}, {a, b, c}, P, S⟩
                    P :    S → abc
                           S → aSBc
                          cB → Bc
                          bB → bb




                                                                       48 / 50
~~~~

## Página 101

[Ver página en el PDF](Clase_Gramatica.pdf#page=101)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc    (S → aSBc)




                                              49 / 50
~~~~

## Página 102

[Ver página en el PDF](Clase_Gramatica.pdf#page=102)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc    (S → aSBc)
  ⇒ aaSBcBc     (S → aSBc)




                                              49 / 50
~~~~

## Página 103

[Ver página en el PDF](Clase_Gramatica.pdf#page=103)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc      (S → aSBc)
  ⇒ aaSBcBc      (S → aSBc)
  ⇒ aaabcBcBc      (S → abc)




                                              49 / 50
~~~~

## Página 104

[Ver página en el PDF](Clase_Gramatica.pdf#page=104)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc      (S → aSBc)
  ⇒ aaSBcBc      (S → aSBc)
  ⇒ aaabcBcBc      (S → abc)
  ⇒ aaabBccBc      (cB → Bc)




                                              49 / 50
~~~~

## Página 105

[Ver página en el PDF](Clase_Gramatica.pdf#page=105)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc      (S → aSBc)
  ⇒ aaSBcBc      (S → aSBc)
  ⇒ aaabcBcBc      (S → abc)
  ⇒ aaabBccBc      (cB → Bc)
  ⇒ aaabBcBcc      (cB → Bc)




                                              49 / 50
~~~~

## Página 106

[Ver página en el PDF](Clase_Gramatica.pdf#page=106)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc      (S → aSBc)
  ⇒ aaSBcBc      (S → aSBc)
  ⇒ aaabcBcBc      (S → abc)
  ⇒ aaabBccBc      (cB → Bc)
  ⇒ aaabBcBcc      (cB → Bc)
  ⇒ aaabBBccc      (cB → Bc)




                                              49 / 50
~~~~

## Página 107

[Ver página en el PDF](Clase_Gramatica.pdf#page=107)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc      (S → aSBc)
  ⇒ aaSBcBc      (S → aSBc)
  ⇒ aaabcBcBc      (S → abc)
  ⇒ aaabBccBc      (cB → Bc)
  ⇒ aaabBcBcc      (cB → Bc)
  ⇒ aaabBBccc      (cB → Bc)
  ⇒ aaabbBccc     (bB → bb)




                                              49 / 50
~~~~

## Página 108

[Ver página en el PDF](Clase_Gramatica.pdf#page=108)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  S ⇒ aSBc      (S → aSBc)
  ⇒ aaSBcBc      (S → aSBc)
  ⇒ aaabcBcBc      (S → abc)
  ⇒ aaabBccBc      (cB → Bc)
  ⇒ aaabBcBcc      (cB → Bc)
  ⇒ aaabBBccc      (cB → Bc)
  ⇒ aaabbBccc     (bB → bb)
  ⇒ aaabbbccc     (bB → bb)




                                              49 / 50
~~~~

## Página 109

[Ver página en el PDF](Clase_Gramatica.pdf#page=109)

~~~~text
Gramáticas sensibles al contexto - Ejemplo



  Tipo de Gramática:
      La gramática es sensible al contexto, ya que ninguna
      producción tiene un lado derecho mas corto que el lado
      izquierdo. No es libre de contexto ya que tiene múltiples
      sı́mbolos del lado izquierdo.
  Lenguaje Generado:
      El lenguaje generado es L = {an b n c n | n ≥ 1}.
      Ejemplos: abc, aabbcc, aaabbbccc, . . .




                                                                   50 / 50
~~~~
