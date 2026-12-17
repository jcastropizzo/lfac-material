# Pumping para regulares — clase práctica — transcripción

[PDF original](clase_pumping%202024-2c.pdf) · [Resumen](clase_pumping%202024-2c.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=1)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad
    Lema de Pumping y propiedades de lenguajes regulares



                                DC-UBA


                   2do Cuatrimestre 2024




  (DC-UBA)       Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   1 / 25
~~~~

## Página 2

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=2)

~~~~text
Jerarquı́a de Chomsky




      (DC-UBA)    Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   2 / 25
~~~~

## Página 3

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=3)

~~~~text
Lenguajes regulares
En dónde estamos parados




     Formalismos para especificar lenguajes regulares
        ▶ Autómatas finitos (AFD, AFND, AFND-λ)
        ▶ Expresiones regulares (ER)
        ▶ Gramáticas regulares




     Equivalencias entre los formalismos
        ▶   AFD ⇐⇒ AFND-λ
        ▶   ER ⇐⇒ AF


     Propiedades de los lenguajes regulares




         (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   3 / 25
~~~~

## Página 4

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=4)

~~~~text
Lenguajes regulares
Propiedades




Sean L1 y L2 lenguajes regulares, L1 definido sobre el alfabeto Σ.
Los siguientes también son lenguajes regulares:

     Unión: L1 ∪ L2
     Concatenación: L1 L2
     Intersección: L1 ∩ L2
     Complemento: L1 c = Σ∗ \ L1
     Reversa: L1 r




         (DC-UBA)        Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   4 / 25
~~~~

## Página 5

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=5)

~~~~text
Lenguajes regulares
Más propiedades

Sean n ∈ N y L1 , ..., Ln lenguajes regulares, sea Lnr un lenguaje no-regular
    Unión finita: ni=1 Li es regular
                   S

    Intersección finita: ni=1 Li es regular
                           T

                            d
      Unión disjunta: L1 ∪ Lnr es no-regular

No existe propiedad para los siguientes casos:
      Unión infinita de lenguajes regulares
      Intersección infinita de lenguajes regulares
      Unión de lenguajes no-regulares
        ▶   Lnr ∪ Lnr es no-regular
        ▶   Lnr ∪ Lcnr es regular
      Intersección de lenguajes no-regulares


         (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   5 / 25
~~~~

## Página 6

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=6)

~~~~text
Lema de pumping

Sabemos probar que un lenguaje es regular.
Usamos el lema de pumping para probar que un lenguaje NO es regular.
Enunciado formal
L regular →
     ∃p > 0 (∀α ((α ∈ L ∧ |α| ≥ p) →
            ∃x∃y ∃z (α = xyz ∧ |xy | ≤ p ∧ |y | ≥ 1 ∧ ∀i ≥ 0 (xy i z ∈ L))))

En castellano
Sea L un lenguaje regular. Existe entonces una longitud mı́nima p tal que,
todas las cadenas α ∈ L que superan o igualan dicha longitud, pueden ser
escritas de la forma α = xyz donde

                   |xy | ≤ p             |y | ≥ 1            ∀i ≥ 0, xy i z ∈ L



        (DC-UBA)               Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   6 / 25
~~~~

## Página 7

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=7)

~~~~text
Lema de pumping
Un poco de teorı́a
      Al ser L regular, existe al menos un AFD de estados mı́nimos que lo
      reconoce. Tomemos p el número de estados de este autómata
      Todas las cadenas α ∈ L cuya longitud supera al tamaño del autómata
      (p) pasan por algún estado al menos dos veces (al menos un ciclo)
      Existe una descomposición xyz donde x es la parte de la cadena
      reconocida hasta el 1er estado que se repite, y es la parte de la cadena
      desde ese estado hasta la siguente vez que toca el estado, z es el resto




      Para cualquier repetición de y , la cadena resultante (xz, xyz, xyyz) va
      a continuar perteneciendo a L (pumping / bombeo)
          (DC-UBA)        Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   7 / 25
~~~~

## Página 8

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=8)

~~~~text
Lema de pumping
Usos y no usos



Abuso de notación: llamaremos ”pumping” al consecuente del lema.

Si L es regular ⇒ L cumple ”pumping”
Si L NO cumple ”pumping” ⇒ L NO es regular (por contrarrecı́proco)


Entonces si probamos que un lenguaje no cumple ”pumping”, estamos
dando una demostración válida de que no es regular.
Vamos a usar el lema con esta intención.

La vuelta (L cumple ”pumping” ⇒ L es regular) NO es cierta (ver
ejercicio 2 de la práctica 5).



         (DC-UBA)     Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   8 / 25
~~~~

## Página 9

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=9)

~~~~text
Lema de pumping
Traduciendo y llegando a la técnica
L no cumple ”pumping” equivale a probar que la sig. fórmula es verdadera

∀p > 0 (∃α (α ∈ L ∧ |α| ≥ p ∧
           ∀x∀y ∀z (α = xyz ∧ |xy | ≤ p ∧ |y | ≥ 1 ∧ ∃i ≥ 0 (xy i z ∈
                                                                    / L))))


Para todo p > 0
    Existe α tal que α pertenece al lenguaje L, |α| ≥ p
        Para toda descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
            Existe un i ≥ 0 tal que xy i z ∈
                                           /L


   1   Me dan un p > 0
   2   Elijo una cadena α perteneciente a L con longitud mayor o igual a p
   3   Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
   4   Elijo un i mayor o igual a cero tal que xy i z no pertenezca a L
          (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   9 / 25
~~~~

## Página 10

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=10)

~~~~text
Lema de pumping
Atención, concentración


   1   Me dan un p > 0
   2   Elijo una cadena α perteneciente a L con longitud mayor o igual a p
   3   Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
   4   Elijo un i mayor o igual a cero tal que xy i z no pertenezca a L


De las cosas que me dan, no puedo asumir más de lo que se me dice.
De las cosas que elijo, puedo tomar las decisiones que crea convenientes.

Podemos tomar esto como una serie de pasos para probar que un lenguaje
no cumple ”pumping”, con el objetivo de demostrar que dicho lenguaje no
es regular. Piensenlo como una receta o un juego frente a un contrincante,
en el cual este realiza los pasos 1 y 3, y ustedes los pasos 2 y 4.


          (DC-UBA)          Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   10 / 25
~~~~

## Página 11

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=11)

~~~~text
Ejercicio
L1 = {an b n | n ≥ 1}


1) Me dan un p > 0
2) Elijo una cadena α perteneciente a L con longitud mayor o igual a p

Elijo α = ap b p , vale que α ∈ L1 y |α| ≥ p

3) Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1

Sin importar la descomposición dada, podemos asegurar que:
             x = ar (r ≥ 0) y = at (t ≥ 1) z = ap−r −t b p
pues |xy | ≤ p y los primeros p sı́mbolos de α son todas a’s.

4) Elijo un i mayor o igual a cero tal que xy i z no pertenezca a L

Elijo i = 0, de esta manera xy 0 z = xz = ar .ap−r −t b p = ap−t b p .
Como t ≥ 1 puedo asegurar que p − t ̸= p y por lo tanto xy 0 z ∈      / L1

          (DC-UBA)        Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   11 / 25
~~~~

## Página 12

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=12)

~~~~text
Ejercicio
L2 = {an b m | n ≤ m}

Repito los 3 primeros pasos del ejercicio anterior:

1) Me dan un p ≥ 0
2) Elijo α = ap b p , vale que α ∈ L2 y |α| ≥ p
3) Podemos asegurar que x = ar (r ≥ 0), y = at (t ≥ 1), z = ap−r −t b p

4) Elijo un i mayor o igual a cero tal que xy i z no pertenezca a L

En este caso no puedo elegir i = 0 porque xy 0 z = xz ∈ L2 .
Pero si tomo i = 2 tengo β = xy 2 z = xyyz = ar at at ap−r −t b p = ap+t b p .
Como t ≥ 1 vale que |β|a = p + t > p = |β|b y por lo tanto xy 2 z ∈   / L2 .

Podrı́a haber elegido también i = 3 (o cualquier i ≥ 2), pero con
encontrar uno sólo alcanza.
i = 1 nunca es una opción porque xy 1 z = xyz = α ∈ L.

          (DC-UBA)       Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   12 / 25
~~~~

## Página 13

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=13)

~~~~text
Ejercicio
L3 = {(ab)n (cd)n | n ≥ 1}


Hay veces que es necesario (o conveniente) partir en casos. Hay que tener
cuidado en cubrir todos los casos y para cada uno hacer la demostración.

1) Me dan un p ≥ 0
2) Elijo α = (ab)p (cd)p , vale que α ∈ L3 y |α| ≥ p
3) Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1

Existen 4 casos para y :
   1   Empieza con a, termina con a
   2   Empieza con a, termina con b
   3   Empieza con b, termina con a
   4   Empieza con b, termina con b



          (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   13 / 25
~~~~

## Página 14

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=14)

~~~~text
Ejercicio
L3 = {(ab)n (cd)n | n ≥ 1}

   1   Empieza con a, termina con a
       Tenemos x = (ab)∗ , y = (ab)∗ a, z = b(ab)∗ (cd)p
       Tomamos i = 2, en xyyz vamos a tener 2 a’s seguidas.
   2   Empieza con a, termina con b
       Tenemos x = (ab)∗ , y = (ab)+ , z = (ab)∗ (cd)p
       Tomamos i = 0, en xz vamos a tener menos (ab) que (cd).
   3   Empieza con b, termina con a
       Tenemos x = (ab)∗ a, y = (ba)+ , z = b(ab)∗ (cd)p
       Tomamos i = 0, en xz vamos a tener menos (ab) que (cd).
   4   Empieza con b, termina con b
       Tenemos x = (ab)∗ a, y = b(ab)+ , z = (ab)∗ (cd)p
       Tomamos i = 2, en xyyz vamos a tener 2 b’s seguidas.

          (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   14 / 25
~~~~

## Página 15

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=15)

~~~~text
Ejercicio
L3 = {(ab)n (cd)n | n ≥ 1}



En este caso también podriamos haber hecho lo siguiente:

1) Me dan un p ≥ 0
2) Elijo α = (ab)p (cd)p , vale que α ∈ L3 y |α| ≥ p
3) Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1

Es condición necesaria para que β ∈ L3 que |β|a = |β|b = |β|c = |β|d = n.
Sabemos que y solo puede contener a’s y b’s (pero nunca c’s o d’s).

Si tomamos i = 0 entonces xz tendra al menos una a o una b menos, y
por lo tanto la condición necesaria no se cumplirá. Algo similar sucede si
tomamos i = 2, en este caso tendremos al menos una a o una b más.



          (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   15 / 25
~~~~

## Página 16

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=16)

~~~~text
Ejercicio
L4 = {0m 1n | m > n ∨ m es par }




Este es el ejercicio de la práctica. El inciso a pide mostrar que L4 cumple
el consecuente de pumping. Sin embargo, L4 NO es regular (recuerden que
no vale la vuelta de la implicancia). Por lo tanto, vamos a tener que
recurrir a alguna(s) propiedad(es) para hacer la demostración.




         (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   16 / 25
~~~~

## Página 17

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=17)

~~~~text
Ejercicio
L4a = {0m 1n | m > n ∧ m es impar }
Probemos primero el inciso a, tenemos que mostrar que existe un p tal que
para toda cadena del lenguaje que cumple |α| ≥ p existe una
descomposición xyz con |xy | ≤ p y |y | ≥ 1 tal que que ∀i ∈ N, xy i z ∈ L4
Tomemos p = 2, veamos los casos que cumplen las cadena α ∈ L4 de
largo 2 o más:
   1   α = 1k , dado que α ∈ L4 entonces |α4 | es par. Tomamos y = 11 y es
       trivial ver que xy i z ∈ L4 para todo i
   2   α = 02k 1l , procedemos de manera similar, tomando y = 00, al
       bombear la cantidad de 0s seguirá siendo par
   3   α = 02k+1 1l , con k > 0 dado que α ∈ L4 y |α| ≥ 2|, entonces
       sabemos que 2k + 1 > l, tomamos x = λ, y = 0. Ahora tenemos que
       ver que ∀i vale que xy i z ∈ L4 , tenemos 2 casos:
         ▶ i = 0, entonces |xy 0 z|0 = |α|0 − 1, es decir que es par y por lo tanto
           xy 0 z ∈ L4
         ▶ i ≥ 1, para todo i vamos a estar agregando 0s pero no 1s, por lo tanto

           va a seguir valiendo la propiedad de m > n y la cadena va a estar en L4
          (DC-UBA)          Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   17 / 25
~~~~

## Página 18

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=18)

~~~~text
Ejercicio
L4a = {0m 1n | m > n ∧ m es impar }



Probemos ahora que L4 es no-regular.
Importante: es cierto que {0m 1n | m > n} es no-regular y
{0m 1n | m es par } es regular, pero la unión NO es disjunta
(contraejemplo: α = 001), por lo tanto no se puede usar esa propiedad.

Planteamos L4a = {0m 1n | m > n ∧ m es impar}, L4b = {0m 1n | m es par}:
                           d
      Vale que L4 = L4a ∪ L4b
      Es fácil ver que L4b es regular (con la ER (00)∗ 1∗ )
      Si probamos que L4a no es regular, podemos usar la propiedad de
      union disjunta para demostrar que L4 tampoco es regular




         (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   18 / 25
~~~~

## Página 19

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=19)

~~~~text
Ejercicio
L4a = {0m 1n | m > n ∧ m es impar }

Tener un AND (∧) es más fácil que un OR (∨) ya que podemos elegir α
acordemente y luego ver que xy i z rompa al menos una de las condiciones
(en un OR deberı́amos romper todas las condiciones).

   1   Me dan un p ≥ 0
   2   Elijo α = 02p+1 12p , vale que α ∈ L4a y |α| ≥ p
   3   Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
       Sabemos que x = 0r , y = 0t (t ≥ 1), z = 02p+1−r −t 12p
   4   No vamos a poder romper la imparidad, pero sı́ la otra condición.
       Tomando i = 0 tenemos xy 0 z = xz = 0r 02p+1−r −t 12p = 02p+1−t 12p
       y luego t ≥ 1 ⇒ 2p + 1 − t ≤ 2p ⇒ xy 0 z ∈
                                                / L4a

Por lo tanto L4a no es regular y entonces L4 tampoco lo es

          (DC-UBA)          Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   19 / 25
~~~~

## Página 20

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=20)

~~~~text
Ejercicio
L4 = {0m 1n | m > n ∨ m es par }


Otra alternativa es utilizar la propiedad del complemento.

Importante: L4 c ̸= {0m 1n | m ≤ n ∧ m es impar } (pensar en β = 10)

No hace falta (y suele generar problemas) escribir L4 c . Si buscan a L en

   1   Me dan un p > 0
   2   Elijo una cadena α perteneciente a L con longitud mayor o igual a p
   3   Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
   4   Elijo un i mayor o igual a cero tal que xy i z no pertenezca a L

verán que todas las menciones son sobre la pertenencia,
y sabemos que α ∈ L ⇐⇒ α ∈    / Lc .


          (DC-UBA)          Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   20 / 25
~~~~

## Página 21

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=21)

~~~~text
Ejercicio
L4 c siendo L4 = {0m 1n | m > n ∨ m es par }




   1   Me dan un p ≥ 0
   2   Elijo α = 02p+1 12p+1 , vale que α ∈ L4 c (pues α ∈
                                                         / L4 ) y |α| ≥ p
   3   Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
       Sabemos que x = 0r , y = 0t (t ≥ 1), z = 02p+1−r −t 12p+1
   4   Tomando i = 2 tenemos xy 2 z = xyyz = 02p+1+t 12p+1
                                                          / L4 c
       t ≥ 1 ⇒ 2p + 1 + t > 2p + 1 ⇒ xy 2 z ∈ L4 ⇒ xy 2 z ∈

Por lo tanto L4 c no es regular y entonces L4 tampoco lo es




          (DC-UBA)           Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   21 / 25
~~~~

## Página 22

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=22)

~~~~text
Ejercicio
L5 = {an b m | n ̸= m}



Partir de una cadena α ∈ L5 y luego encontrar un i tal que xy i z ∈/ L5
parece algo complicado (es posible, pero involucra utilizar cosas raras
como la función factorial p!).

Es mucho más fácil partir de algo igual y luego llegar a algo distinto!
Para esto podemos usar nuevamente la propiedad del complemento.

Recuerden que intentar escribir L5 c puede ser más dañino que beneficioso.
Sin embargo, en este caso pueden usar exactamente la misma
demostración que hicimos para L1 = {an b n | n ≥ 1} para mostrar que L5 c
no es regular. Luego, por la propiedad, L5 tampoco es regular.




          (DC-UBA)       Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   22 / 25
~~~~

## Página 23

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=23)

~~~~text
Ejercicio
L6 = {ac | c es cuadrado perfecto}

Un número cuadrado perfecto es un número entero que es el cuadrado de
algún otro. Algunas cadenas que pertenecen a L6 son a4 , a9 , a16 .

   1   Me dan un p ≥ 0
                     2
   2   Elijo α = ap , vale que α ∈ L5 y |α| ≥ p
   3   Me dan una descomposición α = xyz con |xy | ≤ p y |y | ≥ 1
   4   Con i = 2 vale lo siguiente:
                                                                                       2
         ▶   |xy 2 z| = |xyz| + |y | ≤ p 2 + p < p 2 + 2p + 1 = (p + 1)
         ▶   |xy 2 z| = |xyz| + |y | > |xyz| = p 2 pues |y | ≥ 1
                                                         2
         ▶   Por lo tanto p 2 < |xy 2 z| < (p + 1)
         ▶   |xy 2 z| no puede ser entonces un cuadrado perfecto, es decir xy 2 z ∈
                                                                                  / L6

          (DC-UBA)            Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   23 / 25
~~~~

## Página 24

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=24)

~~~~text
Para tener en cuenta

   Tratar de entender cual es el lenguaje, para elegir la cadena
   adecuadamente.
   Si con la cadena elegida no se encuentra ningún i, volver hacia atras y
   elegir otra α.
   Pueden haber más de una cadena y mas de un i que sirvan como
   elección para hacer verdadera la fórmula. Alcanza con encontrar uno.
   No podemos asumir nada sobre la descomposición más allá de
   |xy | ≤ p y |y | ≥ 1.
   Recordar que no vale la vuelta: que cumpla ”pumping” no implica
   que el lenguaje sea regular.
   Podemos utilizar las propiedades de los lenguajes regulares vistas para
   facilitar nuestra prueba.



      (DC-UBA)        Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   24 / 25
~~~~

## Página 25

[Ver página en el PDF](clase_pumping%202024-2c.pdf#page=25)

~~~~text
           ¿Preguntas?




(DC-UBA)   Lenguajes Formales, Autómatas y Computabilidad   2do Cuatrimestre 2024   25 / 25
~~~~
