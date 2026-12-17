# Lenguajes — transcripción

[PDF original](lf-p01-slides.pdf) · [Resumen](lf-p01-slides.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-p01-slides.pdf#page=1)

~~~~text
                 Lenguajes

Lenguajes Formales, Autómatas y Computabilidad
             Departamento de Computación
                     FCEyN, UBA


             28 de agosto de 2024
~~~~

## Página 2

[Ver página en el PDF](lf-p01-slides.pdf#page=2)

~~~~text
Deﬁniciones básicas



Un alfabeto es un conjunto ﬁnito de símbolos.

• Los nombramos con letras griegas mayúsculas.
• Ejemplos:
  • Σ = {𝑙, 𝑓, 𝑎, 𝑐}
  • Γ = {0, 1}
  • Π = {□, △, ○}
~~~~

## Página 3

[Ver página en el PDF](lf-p01-slides.pdf#page=3)

~~~~text
Cadenas


Una cadena es una secuencia ﬁnita de símbolos de
un alfabeto.

• También llamadas secuencias o strings.
• Los nombramos con letras griegas minúsculas.
• Ejemplos sobre Σ = {𝑎, 𝑏, 𝑐}:
  • 𝛼 = 𝑎𝑏
  • 𝛽 = 𝑏𝑎𝑏𝑐𝑐𝑎
  • 𝜎=𝑐
  • 𝜆 = (cadena vacía)
~~~~

## Página 4

[Ver página en el PDF](lf-p01-slides.pdf#page=4)

~~~~text
La cadena vacía



• Usamos la notación 𝜆 para denotar una cadena que
  no contiene símbolos.
• En la bibliografía es común encontrarla como 𝜀.
• 𝜆 no es un símbolo del alfabeto. Es un meta-símbolo
  que usamos para referirnos a una cadena (una
  secuencia de símbolos) en particular.
~~~~

## Página 5

[Ver página en el PDF](lf-p01-slides.pdf#page=5)

~~~~text
Potencia de un alfabeto

• Dado un alfabeto Σ, podemos pensar que una
  cadena sobre Σ de longitud 𝑛 es una tupla de 𝑛
  elementos de Σ.
• Por ejemplo, si Σ = {𝑎, 𝑏},
         𝑎𝑏𝑎 = (𝑎, 𝑏, 𝑎) ∈ Σ × Σ × Σ = Σ3

Usamos la notación Σ𝑛 para denotar el conjunto de
todas las cadenas de longitud 𝑛 sobre Σ, la 𝑛-ésima
potencia de Σ.
~~~~

## Página 6

[Ver página en el PDF](lf-p01-slides.pdf#page=6)

~~~~text
Clausura de Kleene y clausura positiva


La clausura de Kleene de un alfabeto Σ es el
conjunto Σ∗ de todas las cadenas sobre Σ.

Formalmente, Σ∗ = Σ0 ∪ Σ1 ∪ Σ2 ∪ … = ⋃𝑖≥0 Σ𝑖 .


La clausura positiva de un alfabeto Σ es el conjunto
Σ+ de todas las cadenas no vacías sobre Σ.

Formalmente, Σ+ = ⋃𝑖≥1 Σ𝑖 .
~~~~

## Página 7

[Ver página en el PDF](lf-p01-slides.pdf#page=7)

~~~~text
Ejercicio 1



Sea Σ = {𝑎, 𝑏, 𝑐}. Determinar verdadero o falso:

a. 𝑎 ∈ Σ      (Verdadero)    f. {𝑎𝑐, 𝑏𝑏} ⊆ Σ2        (Verd.)
b. 𝜆 ∈ Σ           (Falso)   g. 𝜆 ∈ Σ∗      (Verdadero)
c. 𝜆 ⊆ Σ           (Falso)   h. 𝜆 ∈ Σ+             (Falso)
d. 𝜆 ∈ Σ0     (Verdadero)    i. |Σ𝑛 | = 3𝑛 , 𝑛 ≥ 0      (V.)
~~~~

## Página 8

[Ver página en el PDF](lf-p01-slides.pdf#page=8)

~~~~text
Concatenación de cadenas

• La operación básica para operar con cadenas es la
  concatenación.

Dadas 𝛼, 𝛽 ∈ Σ∗ , su concatenación es una cadena
                      𝛼.𝛽 ∈ Σ∗
que contiene los símbolos de 𝛼 seguidos por los
símbolos de 𝛽.

• Si el contexto es claro podemos omitir el punto y
  escribir 𝛼𝛽.
~~~~

## Página 9

[Ver página en el PDF](lf-p01-slides.pdf#page=9)

~~~~text
Propiedades de la concatenación




• ¿Es asociativa? Sí: 𝛼.(𝛽.𝛾) = (𝛼.𝛽).𝛾.
• ¿Es conmutativa? No: 𝛼.𝛽 ≠ 𝛽.𝛼.
• ¿Tiene elemento neutro? Sí, 𝜆: 𝛼.𝜆 = 𝛼 = 𝜆.𝛼.
~~~~

## Página 10

[Ver página en el PDF](lf-p01-slides.pdf#page=10)

~~~~text
Estructura recursiva de las cadenas


• Si ﬁjamos un alfabeto Σ, todas las cadenas de Σ∗
  corresponden a uno de estos dos casos:
   1   𝜆, la cadena vacía.
   2   𝑥.𝛼, donde 𝑥 ∈ Σ y 𝛼 ∈ Σ∗ .
• Esto es útil para:
  • Deﬁnir funciones de manera recursiva.
  • Demostrar propiedades usando recursión
    estructural.
~~~~

## Página 11

[Ver página en el PDF](lf-p01-slides.pdf#page=11)

~~~~text
Longitud de una cadena



La longitud de una cadena, |•| : Σ∗ → ℕ, es la
cantidad de símbolos que contiene.

¿Cómo podemos deﬁnir la longitud de manera
recursiva?
                      |𝜆| = 0

                    |𝑥.𝛼| = 1 + |𝛼|
~~~~

## Página 12

[Ver página en el PDF](lf-p01-slides.pdf#page=12)

~~~~text
Cantidad de apariciones


Dado 𝑥 ∈ Σ, la cantidad de apariciones de 𝑥 en una
cadena, |•|𝑥 : Σ∗ → ℕ, es la cantidad de veces que 𝑥
aparece en la cadena.

Deﬁnición recursiva:
                       |𝜆|𝑥 = 0
                            ⎧
                            {1 + |𝛼|𝑥 si 𝑦 = 𝑥
                   |𝑦.𝛼|𝑥 = ⎨
                            { |𝛼|𝑥    si 𝑦 ≠ 𝑥
                            ⎩
~~~~

## Página 13

[Ver página en el PDF](lf-p01-slides.pdf#page=13)

~~~~text
Ejercicio 2




Sea Σ un alfabeto y 𝛼, 𝛽 ∈ Σ∗ . Demostrar que
                  |𝛼.𝛽| = |𝛼| + |𝛽|
~~~~

## Página 14

[Ver página en el PDF](lf-p01-slides.pdf#page=14)

~~~~text
Solución ej. 2

Demostramos por casos, haciendo inducción
estructural sobre 𝛼:
1   Si 𝛼 = 𝜆:
                |𝜆.𝛽| = |𝛽| = 0 + |𝛽| = |𝜆| + |𝛽|
2   Si 𝛼 = 𝑥.𝛼′ , suponemos que vale para 𝛼′ , y:
           |(𝑥.𝛼′ ).𝛽| = |𝑥.(𝛼′ .𝛽)|                  (def. 𝛼)
                       = 1 + |𝛼′ .𝛽|                 (def. |•|)
                       = 1 + |𝛼′ | + |𝛽|            (hip. ind.)
                       = |𝑥.𝛼′ | + |𝛽|               (def. |•|)
                       = |𝛼| + |𝛽|                    (def. 𝛼)
~~~~

## Página 15

[Ver página en el PDF](lf-p01-slides.pdf#page=15)

~~~~text
Potencia de cadenas

Dados 𝛼 ∈ Σ∗ y 𝑛 ∈ ℕ, la 𝑛-ésima potencia de 𝛼 es
una cadena
                        𝛼𝑛 ∈ Σ∗
que contiene a 𝛼 repetida 𝑛 veces.

¿Podemos deﬁnir la potencia de manera recursiva?
Sí, pero la recursión no es sobre 𝛼, sino sobre 𝑛:

                        𝛼0 = 𝜆
                     𝛼𝑛+1 = 𝛼.𝛼𝑛
~~~~

## Página 16

[Ver página en el PDF](lf-p01-slides.pdf#page=16)

~~~~text
Ejercicio 3




Sea Σ un alfabeto y 𝛼 ∈ Σ∗ . Demostrar que
                    |𝛼𝑛 | = 𝑛 ⋅ |𝛼|
~~~~

## Página 17

[Ver página en el PDF](lf-p01-slides.pdf#page=17)

~~~~text
Solución ej. 3

Demostramos por inducción en 𝑛:
1   Si 𝑛 = 0:
                  |𝛼0 | = |𝜆| = 0 = 0 ⋅ |𝛼|
2   Si 𝑛 = 𝑚 + 1, suponemos que vale para 𝑚 y:
       |𝛼𝑛 | = |𝛼𝑚+1 | = |𝛼.𝛼𝑚 |                  (def. 𝛼𝑛 )
                       = |𝛼| + |𝛼𝑚 |         (ej. anterior)
                       = |𝛼| + 𝑚 ⋅ |𝛼|           (hip. ind.)
                       = (1 + 𝑚) ⋅ |𝛼|    (factor común)
                       = 𝑛 ⋅ |𝛼|
~~~~

## Página 18

[Ver página en el PDF](lf-p01-slides.pdf#page=18)

~~~~text
Reversa


La reversa de una cadena, •r : Σ∗ → Σ∗ , es una
cadena que contiene los mismos símbolos que 𝛼,
pero en orden inverso.

Deﬁnición recursiva:
                       𝜆r = 𝜆
                        r
                   (𝑥.𝛼) = 𝛼r .𝑥

Intuitivamente, ¿qué propiedades sobre la reversa
será posible demostrar esta deﬁnición?
~~~~

## Página 19

[Ver página en el PDF](lf-p01-slides.pdf#page=19)

~~~~text
Lenguajes




Dado un alfabeto Σ, un lenguaje sobre Σ es un
conjunto de cadenas sobre Σ.

• En otras palabras, un lenguaje es cualquier
  subconjunto de Σ∗ .
• Los nombramos con letras latinas mayúsculas, salvo
  casos especiales. En general: ℒ, ℒ1 , ℒ2 , ….
~~~~

## Página 20

[Ver página en el PDF](lf-p01-slides.pdf#page=20)

~~~~text
Ejemplos de lenguajes
• Ejemplos sobre Σ = {𝑎, 𝑏, 𝑐}:
  • ℒ1 = {𝑎, 𝑎𝑎, 𝑎𝑏𝑎, 𝑏𝑐}
  • ℒ2 = Σ2 = {𝑎𝑎, 𝑎𝑏, 𝑎𝑐, 𝑏𝑎, 𝑏𝑏, 𝑏𝑐, 𝑐𝑎, 𝑐𝑏, 𝑐𝑐}
  • ℒ = ⋃2 Σ𝑖 = {𝜆, 𝑎, 𝑏, 𝑐, 𝑎𝑎, 𝑎𝑏, 𝑎𝑐,
     3   𝑖≥0
                    𝑏𝑎, 𝑏𝑏, 𝑏𝑐, 𝑐𝑎, 𝑐𝑏, 𝑐𝑐}
  • ℒ4 = Σ∗ = {𝜆, 𝑎, 𝑏, 𝑐, 𝑎𝑎, 𝑎𝑏, 𝑎𝑐, 𝑏𝑎, 𝑏𝑏, 𝑏𝑐,
                  𝑐𝑎, 𝑐𝑏, 𝑐𝑐, 𝑎𝑎𝑎, 𝑎𝑎𝑏, …}
  • ℒ5 = Σ0 = {𝜆} = Λ
  • ℒ6 = ⌀
  • ℒ7 = {𝛼 ∈ Σ∗ | |𝛼| es par}
  • ℒ8 = {𝛼 ∈ Σ∗ | 𝛼r = 𝛼}
~~~~

## Página 21

[Ver página en el PDF](lf-p01-slides.pdf#page=21)

~~~~text
Unión de lenguajes


Dados ℒ1 , ℒ2 ⊆ Σ∗ , su unión ℒ1 ∪ ℒ2 es el conjunto
de cadenas que pertenecen a ℒ1 o a ℒ2 .


       ℒ1 ∪ ℒ2 = {𝛼 ∈ Σ∗ | 𝛼 ∈ ℒ1 ∨ 𝛼 ∈ ℒ2 }

• Es la unión de conjuntos habitual.
• La única salvedad es que ambos lenguajes deben
  estar deﬁnidos sobre el mismo alfabeto.
• Su elemento neutro es el lenguaje vacío, ⌀.
~~~~

## Página 22

[Ver página en el PDF](lf-p01-slides.pdf#page=22)

~~~~text
Intersección de lenguajes



Dados ℒ1 , ℒ2 ⊆ Σ∗ , su intersección ℒ1 ∩ ℒ2 es el
conjunto de cadenas que pertenecen a ℒ1 y a ℒ2 .


      ℒ1 ∩ ℒ2 = {𝛼 ∈ Σ∗ | 𝛼 ∈ ℒ1 ∧ 𝛼 ∈ ℒ2 }

• Valen las mismas aclaraciones que para la unión.
• Su elemento neutro es el lenguaje de todas las
  cadenas, Σ∗ .
~~~~

## Página 23

[Ver página en el PDF](lf-p01-slides.pdf#page=23)

~~~~text
Complemento de un lenguaje



Dados ℒ ⊆ Σ∗ , su complemento ℒc es el conjunto de
cadenas sobre Σ que no pertenecen a ℒ.


                    ℒc = Σ∗ \ ℒ

• Es muy importante notar que el complemento de
  un lenguaje está deﬁnido sobre el mismo alfabeto.
~~~~

## Página 24

[Ver página en el PDF](lf-p01-slides.pdf#page=24)

~~~~text
Ejercicio 4




Sea
                 ℒ = {𝑎𝑛 | 𝑛 ≥ 3}
Calcular:
a. ℒc con Σ = {𝑎}
b. ℒc con Σ = {𝑎, 𝑏}
~~~~

## Página 25

[Ver página en el PDF](lf-p01-slides.pdf#page=25)

~~~~text
Solución ej. 4




a. ℒ𝑐 = {𝑎𝑚 | 𝑚 < 3} = {𝜆, 𝑎, 𝑎𝑎}
    c        𝑚                           ∗
b. ℒ = {𝑎 | 𝑚 < 3} ∪ {𝛼 ∈ {𝑎, 𝑏} | |𝛼|𝑏 ≥ 1}
        = {𝜆, 𝑎, 𝑎𝑎, 𝑏, 𝑎𝑏, 𝑏𝑎, 𝑏𝑏, 𝑎𝑎𝑏, 𝑎𝑏𝑎, 𝑎𝑏𝑏, …}
~~~~

## Página 26

[Ver página en el PDF](lf-p01-slides.pdf#page=26)

~~~~text
Concatenación de lenguajes


Dados ℒ1 , ℒ2 ∈ Σ∗ , su concatenación ℒ1 .ℒ2 es el
conjunto de cadenas que se obtiene concatenando
una cadena de ℒ1 con una de ℒ2 .


          ℒ1 .ℒ2 = {𝛼.𝛽 | 𝛼 ∈ ℒ1 ∧ 𝛽 ∈ ℒ2 }

• Es una especie de “producto cartesiano” de
  lenguajes.
• Si el contexto lo permite, escribimos ℒ1 ℒ2 .
~~~~

## Página 27

[Ver página en el PDF](lf-p01-slides.pdf#page=27)

~~~~text
Propiedades de la concatenación

• Al igual que la concatenación de cadenas, la
  concatenación de lenguajes:
  • es asociativa: (ℒ1 .ℒ2 ).ℒ3 = ℒ1 .(ℒ2 .ℒ3 ).
  • no es conmutativa: ℒ1 .ℒ2 ≠ ℒ2 .ℒ1 .
• ¿Existe un elemento neutro para la concatenación?
  Es decir, un lenguaje 𝒳 tal que para todo ℒ se
  cumpla 𝒳.ℒ = ℒ = ℒ.𝒳. Sí: es Λ.
• ¿Existe un elemento absorbente para la
  concatenación? Es decir, un lenguaje 𝒳 tal que para
  todo ℒ se cumpla 𝒳.ℒ = ⌀ = ℒ.𝒳. Sí: es ⌀.
~~~~

## Página 28

[Ver página en el PDF](lf-p01-slides.pdf#page=28)

~~~~text
Potencia de un lenguaje


Así como deﬁnimos la concatenación para lenguajes,
podemos pensar en las versiones análogas de otras
operaciones sobre cadenas.

Dado ℒ ⊆ Σ∗ , su 𝑛-ésima potencia ℒ𝑛 es el conjunto
de cadenas que se pueden obtener concatenando 𝑛
cadenas de ℒ.

               𝑛   Λ      si 𝑛 = 0
              ℒ ={
                   ℒ.ℒ𝑛−1 si 𝑛 > 0
~~~~

## Página 29

[Ver página en el PDF](lf-p01-slides.pdf#page=29)

~~~~text
Clausura de Kleene y clausura positiva


Dado ℒ ⊆ Σ∗ , su clausura de Kleene ℒ∗ es el
conjunto de cadenas que se pueden obtener
concatenando cero o más cadenas de ℒ.


Dado ℒ ⊆ Σ∗ , su clausura positiva ℒ+ es el conjunto
de cadenas que se pueden obtener concatenando
una o más cadenas de ℒ.


       ℒ∗ = ⋃ ℒ𝑖                 ℒ+ = ⋃ ℒ𝑖
            𝑖≥0                        𝑖≥1
~~~~

## Página 30

[Ver página en el PDF](lf-p01-slides.pdf#page=30)

~~~~text
Reverso de un lenguaje




Dado ℒ ⊆ Σ∗ , su reverso ℒr es el conjunto de las
reversas de las cadenas de ℒ.


                 ℒr = {𝛼r | 𝛼 ∈ ℒ}
~~~~

## Página 31

[Ver página en el PDF](lf-p01-slides.pdf#page=31)

~~~~text
Ejercicio 5

Sean Σ = {𝑎, 𝑏, 𝑐}, ℒ1 = {𝑎, 𝑎𝑎, 𝑏𝑎𝑏𝑎, 𝑎𝑏, 𝑐𝑎𝑏}, ℒ2 =
{𝜆, 𝑎, 𝑏}. Calcular:
a. ℒ1 ∪ ℒ2                            2
                             h. (ℒ2 )
b. ℒ1 ∩ ℒ2                            ∗
                              i. (ℒ2 )
c. ℒ1 ℒ2                              +
                              j. (ℒ2 )
d. ℒ1 ⌀
                             k. ℒ2 Σ∗
e. ℒ1 Λ                                    ∗
          c                   l. ℒ1 \ (ℒ2 )
f. (ℒ2 )                              r
          0                 m. (ℒ1 )
g. (ℒ1 )
~~~~

## Página 32

[Ver página en el PDF](lf-p01-slides.pdf#page=32)

~~~~text
Solución ej. 5 (1/2)


a. ℒ1 ∪ ℒ2 = {𝑎, 𝑎𝑎, 𝑏𝑎𝑏𝑎, 𝑎𝑏, 𝑐𝑎𝑏, 𝜆, 𝑏}
b. ℒ1 ∩ ℒ2 = {𝑎}
c. ℒ1 ℒ2 = {𝑎, 𝑎𝑎, 𝑏𝑎𝑏𝑎, 𝑎𝑏, 𝑐𝑎𝑏, 𝑎𝑎𝑎, 𝑏𝑎𝑏𝑎𝑎, 𝑎𝑏𝑎,
              𝑐𝑎𝑏𝑎, 𝑎𝑎𝑏, 𝑏𝑎𝑏𝑎𝑏, 𝑎𝑏𝑏, 𝑐𝑎𝑏𝑏}
d. ℒ1 ⌀ = ⌀
e. ℒ1 Λ = ℒ1
       c
f. (ℒ2 ) = {𝑐} ∪ ⋃𝑖≥2 Σ𝑖
       0
g. (ℒ1 ) = Λ
~~~~

## Página 33

[Ver página en el PDF](lf-p01-slides.pdf#page=33)

~~~~text
Solución ej. 5 (2/2)



        2
h. (ℒ2 ) = {𝜆, 𝑎, 𝑏, 𝑎𝑎, 𝑎𝑏, 𝑏𝑎, 𝑏𝑏}
        ∗         ∗
 i. (ℒ2 ) = {𝑎, 𝑏}
        +            ∗
 j. (ℒ2 ) = {𝑎, 𝑏}
k. ℒ2 Σ∗ = Σ∗
             ∗
 l. ℒ1 \ (ℒ2 ) = {𝑐𝑎𝑏}
        r
m. (ℒ1 ) = {𝑎, 𝑎𝑎, 𝑎𝑏𝑎𝑏, 𝑏𝑎, 𝑏𝑎𝑐}
~~~~

## Página 34

[Ver página en el PDF](lf-p01-slides.pdf#page=34)

~~~~text
Ejercicio 6

Sean ℒ, ℒ1 , ℒ2 lenguajes cualesquiera. Determinar
verdadero (demostrar) o falso (dar contraejemplo):
a. ℒ+ ⊆ ℒ∗                                (Verdadero)
b. ℒ+ ⊊ ℒ∗                                     (Falso)
c. Si ℒ1 ⊆ ℒ2 y 𝑛 ≥ 0, (ℒ1 )𝑛 ⊆ (ℒ2 )𝑛    (Verdadero)
                     ∗        ∗
d. Si ℒ1 ⊆ ℒ2 , (ℒ1 ) ⊆ (ℒ2 )             (Verdadero)
      ∗ ∗
e. (ℒ ) = ℒ∗                              (Verdadero)
             ∗         ∗        ∗
f. (ℒ1 ∪ ℒ2 ) = (ℒ1 ) ∪ (ℒ2 )                  (Falso)
      2 ∗
g. (ℒ ) = ℒ∗                                   (Falso)
      ∗ r      r ∗
h. (ℒ ) = (ℒ )                            (Verdadero)
~~~~

## Página 35

[Ver página en el PDF](lf-p01-slides.pdf#page=35)

~~~~text
Solución ej. 6 (1/3)

a. Verdadero. Por deﬁnición,
   ℒ∗ = ⋃𝑖≥0 ℒ𝑖 = ℒ0 ∪ ⋃𝑖≥1 ℒ𝑖 ⊇ ⋃𝑖≥1 ℒ𝑖 = ℒ+ .
b. Falso si 𝜆 ∈ ℒ. Por ejemplo, {𝜆, 𝑎}+ = {𝑎}∗ =
         ∗
   {𝜆, 𝑎} .
c. Verdadero. Por inducción en 𝑛:
                    0            0
   • si 𝑛 = 0, (ℒ1 ) = Λ = (ℒ2 ) .
   • si 𝑛 = 𝑚 + 1, sea 𝛼 ∈ (ℒ1 )𝑛 ; en tal caso 𝛼 = 𝛽𝛾
                            𝑚
     con 𝛽 ∈ ℒ1 y 𝛾 ∈ (ℒ1 ) . Entonces 𝛽 ∈ ℒ2 y, por
                                   𝑛−1
     hipótesis inductiva, 𝛾 ∈ (ℒ2 ) . Luego 𝛼 =
     𝛽𝛾 ∈ ℒ2 .(ℒ2 )𝑚 = (ℒ2 )𝑚+1 = (ℒ2 )𝑛 .
~~~~

## Página 36

[Ver página en el PDF](lf-p01-slides.pdf#page=36)

~~~~text
Solución ej. 6 (2/3)

                           ∗                   𝑛
d. Verdadero. Sea 𝛼 ∈ (ℒ1 ) . Entonces 𝛼 ∈ (ℒ1 ) para
   algún 𝑛 ≥ 0. Por el inciso anterior, 𝛼 ∈ (ℒ2 )𝑛 ⊆
        ∗
   (ℒ2 ) .
e. Verdadero. Probamos la doble inclusión:
                    ∗ ∗
   • ⊆: Sea 𝛼 ∈ (ℒ ) . Entonces 𝛼 = 𝛽1 …𝛽𝑛 , con cada
     𝛽𝑖 ∈ ℒ∗ . Cada 𝛽𝑖 ∈ ℒ𝑚𝑖 para algún 𝑚𝑖 ≥ 0.
     Luego 𝛼 ∈ ℒ𝑚1 …ℒ𝑚𝑛 = ℒ𝑚1 +…+𝑚𝑛 ⊆ ℒ∗ .
   • ⊇: Por deﬁnición ℒ ⊆ ℒ∗ . Entonces, por el inciso
     anterior, (ℒ)∗ ⊆ (ℒ∗ )∗ .
f. Falso. Tomando ℒ1 = {𝑎}, ℒ2 = {𝑏}, 𝑎𝑏 ∈
             ∗               ∗        ∗
   (ℒ1 ∪ ℒ2 ) pero 𝑎𝑏 ∉ (ℒ1 ) ∪ (ℒ2 )
~~~~

## Página 37

[Ver página en el PDF](lf-p01-slides.pdf#page=37)

~~~~text
Solución ej. 6 (3/3)


                               ∗            2 ∗
g. Falso. Tomando ℒ = {𝑎}, 𝑎 ∈ ℒ pero 𝑎 ∉ (ℒ ) .
                   ∗ r
h. Verdadero. 𝛼 ∈ (ℒ )
                sii 𝛼r ∈ ℒ∗
                sii 𝛼r ∈ ℒ𝑛 para algún 𝑛 ≥ 0
                sii 𝛼r = 𝛼1 …𝛼𝑛 con 𝛼𝑖 ∈ ℒ
                                  r
                sii 𝛼 = (𝛼1 …𝛼𝑛 )
                sii 𝛼 = 𝛼r𝑛 …𝛼r1
                           r 𝑛      r ∗
                sii 𝛼 ∈ (ℒ ) ⊆ (ℒ ) .
~~~~

## Página 38

[Ver página en el PDF](lf-p01-slides.pdf#page=38)

~~~~text
Preﬁjos, suﬁjos y subcadenas

Dado un lenguaje ℒ,
• el lenguaje de sus preﬁjos, Ini(ℒ), se obtiene
  quitando cero o más símbolos del ﬁnal de las
  cadenas de ℒ.
• el lenguaje de sus suﬁjos, Fin(ℒ), se obtiene
  quitando cero o más símbolos del principio de las
  cadenas de ℒ.
• el lenguaje de sus subcadenas, Sub(ℒ), se obtiene
  quitando cero o más símbolos del principio y del
  ﬁnal de las cadenas de ℒ.
~~~~

## Página 39

[Ver página en el PDF](lf-p01-slides.pdf#page=39)

~~~~text
Preﬁjos, suﬁjos y subcadenas




Formalmente,
• Ini(ℒ) = {𝛼 ∈ Σ∗ | ∃𝛽 ∈ Σ∗ t.q. 𝛼𝛽 ∈ ℒ}
• Fin(ℒ) = {𝛼 ∈ Σ∗ | ∃𝛽 ∈ Σ∗ t.q. 𝛽𝛼 ∈ ℒ}
• Sub(ℒ) = {𝛼 ∈ Σ∗ | ∃𝛽, 𝛾 ∈ Σ∗ t.q. 𝛽𝛼𝛾 ∈ ℒ}
~~~~

## Página 40

[Ver página en el PDF](lf-p01-slides.pdf#page=40)

~~~~text
Ejercicio 7

Considerar el siguiente lenguaje sobre Σ = {𝑎, 𝑏, 𝑐}:
                   ℒ = {𝑎𝑏𝑎, 𝑎𝑏𝑐}
a. Calcular Ini(ℒ), Fin(ℒ) y Sub(ℒ).
b. Realizar un diagrama de Euler para los lenguajes
   ℒ, Ini(ℒ), Fin(ℒ), Sub(ℒ) y Σ∗ .
  Dar una cadena de ejemplo para cada región del
  diagrama. Ubicar también la cadena 𝜆.
c. De las inclusiones visibles en el diagrama, ¿cuáles
   valen para cualquier lenguaje?
~~~~

## Página 41

[Ver página en el PDF](lf-p01-slides.pdf#page=41)

Viñeta humorística en inglés sobre si un diagrama rotulado como Venn debería llamarse diagrama de Euler. Un personaje protesta porque muchas cosas ya llevan el nombre de Euler.

## Página 42

[Ver página en el PDF](lf-p01-slides.pdf#page=42)

~~~~text
Solución ej. 7 (1/3)




a. • Ini(ℒ) = {𝜆, 𝑎, 𝑎𝑏, 𝑎𝑏𝑎, 𝑎𝑏𝑐}
  • Fin(ℒ) = {𝜆, 𝑎, 𝑏𝑎, 𝑎𝑏𝑎, 𝑐, 𝑏𝑐, 𝑎𝑏𝑐}
  • Sub(ℒ) = {𝜆, 𝑎, 𝑎𝑏, 𝑎𝑏𝑎, 𝑏, 𝑏𝑎, 𝑎𝑏𝑐, 𝑏𝑐, 𝑐}
~~~~

## Página 43

[Ver página en el PDF](lf-p01-slides.pdf#page=43)

~~~~text
Solución ej. 7 (2/3)

b.
     Σ∗
      𝑏𝑏                 Sub(ℒ)


                             ℒ
           Ini(ℒ)         𝑎𝑏𝑎         Fin(ℒ)

                    𝑎𝑏   𝑎       𝜆   𝑏𝑎


                             𝑏
~~~~

## Página 44

[Ver página en el PDF](lf-p01-slides.pdf#page=44)

~~~~text
Solución ej. 7 (3/3)



c. Todas las inclusiones valen en general. Es decir,
   para todo ℒ:
  • ℒ ⊆ Ini(ℒ) ⊆ Sub(ℒ) ⊆ Σ∗
  • ℒ ⊆ Fin(ℒ) ⊆ Sub(ℒ) ⊆ Σ∗
  Además, siempre que ℒ ≠ ⌀, vale que 𝜆 ∈
  Ini(ℒ) ∩ Fin(ℒ).
~~~~
