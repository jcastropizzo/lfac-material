# Pumping, clausura y decisión de regulares — transcripción

[PDF original](clasepumping.pdf) · [Resumen](clasepumping.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clasepumping.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

       Lema de ”Pumping” y Propiedades de Lenguajes Regulares



                     Segundo Cuatrimestre 2024



Bibliografía: Capítulo 4, Introduction to Automata Theory, Languages
and Computation, J. Hopcroft, R. Motwani, J. Ullman, Second Edition,
Addison Wesley, 2001.



                                 1 / 31
~~~~

## Página 2

[Ver página en el PDF](clasepumping.pdf#page=2)

~~~~text
Lema (”Pumping”, Scott & Rabin 1959, Bar Hillel, Perles & Shamir 1961)
Sea L un lenguaje regular. Existe una longitud n tal que
para toda z ∈ L con |z| ≥ n existe u, v, w ∈ Σ∗ tales que

                               z = uvw,

                               |uv| ≤ n,
                                |v| ≥ 1,
                          ∀i ≥ 0, uv i w ∈ L.




                                  2 / 31
~~~~

## Página 3

[Ver página en el PDF](clasepumping.pdf#page=3)

~~~~text
Ejemplo
L = {ak bk : k ≥ 0} sobre Σ = {a, b} no es regular.

Demostración.
Supongamos L es regular. Sea n la constante del Lema de Pumping.
Sea z = an bn . Por el Lema de Pumping, hay una descomposicion
z = uvw con |uv| ≤ n y |v| ≥ 1 tal que uv i w en L, para i ≥ 0.
Usando que |uv| ≤ n, concluimos que v consiste solamente de aes.
Más aún, como |v| ≥ 1, v contiene al menos una a.
Ahora bombeamos v y obtenemos uv 2 w.
Por Lema de Pumping, uv 2 w está en L.
Pero uv 2 w tiene más aes que bs, entonces no está en L.
Llegamos a una contradicción que provino de asumir que L es regular.
Por lo tanto, L no es regular.



                                  3 / 31
~~~~

## Página 4

[Ver página en el PDF](clasepumping.pdf#page=4)

~~~~text
Ejemplo
       2
L = {0k : k ≥ 1} sobre Σ = {0} no es regular.

Demostración.
Supongamos L es regular. Sea n la constante del Lema de Pumping.
           2
Sea z = 0n . Por el Lema de Pumping, hay una descomposición z = uvw
con |uv| ≤ n y |v| ≥ 1 tal que uv i w en L, para i ≥ 0.
Entonces v = 0m para algun valor de m entre 1 y n.
                                 2
Por el Lema de Pumping, uw = 0n −m está en L.
Dado que 1 ≤ m < n + 1, y asumiendo que n ≥ 2


  n2 − m > n2 − (n + 1) ≥ n2 − (2n − 1) = n2 − 2n + 1 = (n − 1)2

Entonces n2 − m no es cuadrado perfecto y por lo tanto uw no está en L
.
La contradicción que provino de asumir que L es regular.
Por lo tanto, L no es regular.

                                 4 / 31
~~~~

## Página 5

[Ver página en el PDF](clasepumping.pdf#page=5)

~~~~text
Ejemplo
L = {w : w tiene la misma cantidad de 0s que de 1s} no es regular.

Demostración.
Supongamos L es regular. Sea n la constante del Lema de Pumping.
Sea z = 0n 1n . Por el Lema de Pumping, hay una descomposición
z = uvw con |uv| ≤ n y |v| ≥ 1 tal que uv i w en L, para i ≥ 0.
Entonces v tiene exclusivamente 0s.
Luego, uw tiene distinta cantidad de 0s que de 1s.
Por lo tanto, uw no está en L.
La contradicción que provino de asumir que L es regular.




                                 5 / 31
~~~~

## Página 6

[Ver página en el PDF](clasepumping.pdf#page=6)

~~~~text
Definición (Configuración instantánea de un AFD)
Sea AF D M = (Q, Σ, δ, q0 , F ). Una conficuración insnatánea es un par
(q, α) en Q × Σ∗ donde q es el estado en el que está el autómata y α es
la cadena de entrada aún no consumida.

Definición (Transición entre configuraciones instantáneas `)
Llamamos transición a la siguiente relación sobre Q × Σ∗ :
    (q, α) ` (p, β) si (δ (q, a) = p ∧ α = aβ).

                                    ∗
De lo anterior tenemos que (q, αβ) ` (p, β) si y sólo si δ(q, α) = p se
puede pasar del estado q al estado p consumiendo la cadena α.




                                   6 / 31
~~~~

## Página 7

[Ver página en el PDF](clasepumping.pdf#page=7)

~~~~text
Lema
Sea el AFD M = (Q, Σ, δ, q0 , F ) Para todo q ∈ Q y α, β ∈ Σ∗ ,
                       ∗                               ∗
            si (q, αβ) ` (q, β) entonces ∀i ≥ 0, q, αi β ` (q, β) .


Demostración.
Queremos probar, q ∈ Q y α, β ∈ Σ∗ :
           ∗                                ∗
Si (q, αβ) ` (q, β) entonces ∀i ≥ 0, q, αi β ` (q, β).
                                                         ∗
Fijemos α ∈ Σ∗ y q ∈ Q. Asumamos ∀β ∈ Σ∗ , (q, αβ) ` (q, β).
Demostración por inducción en i.
                          0
Caso base (i = 0) q, α0 β ` (q, β)
Caso inductivo. Supongamos que vale para i, es decir,
           ∗                         ∗
Si (q, αβ) ` (q, β) entonces q, αi β ` (q, β).
Veamos que vale para i + 1.
                            q, αi+1 β = q, ααi β
                                                
 Por definición,
                                        ∗
                            q, ααi β ` q, αi β ,
                                              
 Asumimos,
                                     ∗
                            q, αi β ` (q, β) .
                                   
 Por hipótesis inductiva,
                                      ∗
 Por lo tanto,              q, αi+1 β ` (q, β) .
                                       7 / 31
~~~~

## Página 8

[Ver página en el PDF](clasepumping.pdf#page=8)

~~~~text
Demostración del Lema de Pumping




   Sea AFD M tal que L (M ) = L. Sea n su cantidad de estados. Sea z
   una cadena de longitud m ≥ n, z = a1 · · · am ,.
   Para aceptar z usamos m transiciones , por lo tanto m + 1 estados.
   (estado inicial, estado luego de consumir el primer símbolo, estado luego
   de consumir el segundo símbolo, etc). Como m + 1 > n, para aceptar z
   el autóma pasa DOS ó más veces por un mismo estado.




                                      8 / 31
~~~~

## Página 9

[Ver página en el PDF](clasepumping.pdf#page=9)

~~~~text
Sea q`0 , q`1 , · · · , q`m , con q`0 = q0 y q`m un estado final, la sucesión de
estados desde q0 hasta aceptar z.




Existen existen j y k mínimos tales que q`j = q`k con 0 ≤ j < k ≤ n.
El máximo valor posible de k es n. porque M tiene n estados distintos,
entonces al recorrerlo, antes de que se repita tenemos q`0 , q`1 ,... q`n−1 ,
pero necesiariamente q`n será repetido.
Esto determina z en tres cadenas u, v y w tales que
                          
                             a1 · · · aj si j > 0
                     u=
                                 λ       si j = 0
                      v = aj+1 · · · ak
                          
                             ak+1 · · · am      si k < m
                      w=
                                    λ           si k = m.

                                       9 / 31
~~~~

## Página 10

[Ver página en el PDF](clasepumping.pdf#page=10)

~~~~text
Entonces,
                                   |uv| ≤ n
                                   |v| ≥ 1
                   ∗         ∗           ∗
y       (q0 , uvw) ` q`j , vw ` (q`k , w) ` (q`m , λ) .
Pero, como q`j = q`k ,
                                      ∗
                           q`j , v i w ` q`j , w = (q`k , w) .
                                                
               ∀i ≥ 0,
Por lo tanto, uv i w ∈ L, ∀i ≥ 0
2.




                                    10 / 31
~~~~

## Página 11

[Ver página en el PDF](clasepumping.pdf#page=11)

~~~~text
Decidir Verdadero o Falso



   Sea AFD M =< Q, Σ, δ, q0 , F >, con |Q| = n.
    1. L(M ) es no vacío si y solo si existe w en Σ∗ tal que
       b 0 , w) ∈ F y |w| < n.
       δ(q
       Es verdadero

    2. L(M ) es infinito si y solo si existe w en Σ∗ tal que
       b 0 , w) ∈ F y n ≤ |w| < 2n.
       δ(q
       Es Verdadero
   Veamos la demostración de las afirmaciones.




                                     11 / 31
~~~~

## Página 12

[Ver página en el PDF](clasepumping.pdf#page=12)

~~~~text
Demostración.
1. Debemos ver que L(M ) es no vacío si y solo si existe w en Σ∗ tal que
δ(q0 , w) ∈ F y |w| < n, donde n = |Q|.
b

⇒). Supongamos L(M ) es no vacío. Sabemos que es regular.
Sea z en L(M ) de longitud mayor o igual a n y supongamos que no hay
ninguna más corta en L(M ).
El Lema de Pumping garantiza que hay u, v, w apropiados tal que
|v| ≥ 1, z = uvw y ∀i ≥ 0, uv i w en L(M ).
Entonces uw está en L(M ). Pero uw es más corta que z, lo que
contradice nuestra suposición de que z era la más corta.
Concluimos que en L(M ) hay cadenas más cortas que n.
⇐). Es obvio que L es no vacío.




                                  12 / 31
~~~~

## Página 13

[Ver página en el PDF](clasepumping.pdf#page=13)

~~~~text
2. Debemos ver que L(M ) es infinito si y solo si existe w en Σ∗ tal que
b 0 , w) ∈ F y n ≤ |w| < 2n, donde n = |Q|.
δ(q
⇒). Supongamos L(M ) es infinito.
Supongamos que no hay ninguna cadena en L(M ) de longitud entre n y
2n − 1.
Sin pérdida de generalidad, sea z en L(M ) de longitud 2n
(si la longitd es otra aplica el mismo argumento, usandolo tantas veces
como haga falta hasta llegar a la contradicción buscada).
Por Lema de Pumping, hay u, v, w tal que z = uvw, con
|uv| ≤ n, |v| ≥ 1 y ∀i ≥ 0 uv i w está en L(M ). Entonces uw ∈ L(M ).
Como |uvw| = 2n y 1 ≤ |v| ≤ n tenemos n ≤ |uw| ≤ 2n − 1,
contradiciendo que no había ninguna en L(M ) de esta longitud.
⇐). Supongamos z pertenece a L(M ) y n ≤ |z| < 2n.
Por el Lema de Pumping z = uvw y para todo i ≥ 0, uv i w esta en
L(M ). Luego L(M ) es infinito.



                                  13 / 31
~~~~

## Página 14

[Ver página en el PDF](clasepumping.pdf#page=14)

~~~~text
Teorema
El conjunto de lenguajes regulares incluido en Σ∗ es cerrado respecto de
la unión.




                                  14 / 31
~~~~

## Página 15

[Ver página en el PDF](clasepumping.pdf#page=15)

~~~~text
Demostración.
Sean L1 y L2 lenguajes regulares. Debemos pobar que L1 ∪ L2 es un
lenguaje regular.
Sean M1 =< Q1 , Σ, δ1 , q1 , F1 > y M2 =< Q2 , Σ, δ2 , q2 , F2 >, donde
Q1 ∩ Q2 = ∅ tales que L1 = L (M1 ) y L2 = L (M2 ).
Definimos M =< Q1 ∪ Q2 ∪ {q0 } , Σ, δ, q0 , F >, con {q0 } ∩ Q1 = ∅ y
{q0 } ∩ Q2 = ∅, donde
  I   q0 es un nuevo estado.
  I   si λ ∈
           / L1 y λ ∈
                    / L2 F = F1 ∪ F2 . Sino, F = F1 ∪ F2 ∪ {q0 }.
  I   δ (q0 , a) = δ (q1 , a) ∪ δ (q2 , a).
  I   ∀q ∈ Q1 , ∀a ∈ Σ, δ (q, a) = δ1 (q, a).
  I   ∀q ∈ Q2 , ∀a ∈ Σ, δ (q, a) = δ2 (q, a).
El autómata M así construido es no-determinístico.
Se demuestra por inducción en el largo i ≥ 1 de la cadena w:
           i
(q0 , w) ` (q, λ)         si y solo si
          M
                                                              
                               i                         i
          q ∈ Q1 ∧ (q1 , w) ` (q, λ) ∨ q ∈ Q2 ∧ (q2 , w) ` (q, λ) .
                             M1                         M2

                                          15 / 31
~~~~

## Página 16

[Ver página en el PDF](clasepumping.pdf#page=16)

~~~~text
Teorema
El conjunto de lenguajes regulares incluido en Σ∗ es cerrado respecto de
la concatenación.




                                  16 / 31
~~~~

## Página 17

[Ver página en el PDF](clasepumping.pdf#page=17)

~~~~text
Teorema
El conjunto de lenguajes regulares incluido en Σ∗ es cerrado respecto de
la complemento.

Demostración.
Sea L ⊆ ∆∗ regular, con ∆ ⊆ Σ.
Sea M =< Q, ∆, δ, q0 , F > tal que L = L(M ).
El AFD M 0 =< Q, ∆, δ, q0 , Q − F > acepta ∆∗ − L (M ).
Es decir, L (M 0 ) = ∆∗ − L (M ).
En caso de que ∆ = Σ, L (M ) = L (M 0 ),
por lo tanto es regular.
En caso de que ∆ ⊂ Σ, L (M ) = L (M 0 ) ∪ Σ∗ (Σ − ∆) Σ∗ ,
que es la unión de dos lenguajes regulares y por lo tanto regular.




                                   17 / 31
~~~~

## Página 18

[Ver página en el PDF](clasepumping.pdf#page=18)

~~~~text
Teorema
El conjunto de lenguajes regulares incluido en Σ∗ es cerrado respecto de
la intersección.

Demostración.
Sean L1 y L2 regulares.

                     L1 ∩ L2 = L1 ∩ L2 = L1 ∪ L2 .

Dado que los lenguajes regulares están cerrdos por unión y complemento,
concluimos que L1 ∩ L2 es regular.




                                  18 / 31
~~~~

## Página 19

[Ver página en el PDF](clasepumping.pdf#page=19)

~~~~text
Una demostración alternativa de que ell conjunto de lenguajes regulares
está cerrado por intersección.

Demostración.
Dados M1 y M2 AFDs, definiremos M 0 tal que
L (M 0 ) = L (M1 ) ∩ L (M2 ).
        0
Sea M =< Q0 , Σ, δ 0 , q00 , F 0 > con
  I   Q0 = Q1 × Q2
  I   δ 0 ((q, r) , a) = (δ1 (q, a) , δ2 (r, a)) para q ∈ Q1 y r ∈ Q2
  I   q00 = (q01 , q02 )
  I   F 0 = F1 × F2
entonces
                0
         α ∈ L(M ) ⇔ δb0 ((q01 , q02 ) , α) ∈ F 0
                                                   
                   ⇔   δb1 (q01 , α) , δb2 (q02 , α) ∈ F1 × F2
                                                            
                   ⇔   δb1 (q01 , α) ∈ F1 ∧ δb2 (q02 , α) ∈ F2
                           ⇔ α ∈ L (M1 ) ∧ α ∈ L (M2 ) .


                                       19 / 31
~~~~

## Página 20

[Ver página en el PDF](clasepumping.pdf#page=20)

~~~~text
De los teoremas anteriores podemos afirmar:

El conjunto de los lenguajes regulares incluidos en Σ∗ es un álgebra
Booleana de conjuntos.




                                  20 / 31
~~~~

## Página 21

[Ver página en el PDF](clasepumping.pdf#page=21)

~~~~text
Teorema
La unión finita y la intersección finita de lenguajes regulares dan por
resultado un leguaje regular.

Demostración.
Debemos ver que
                      n
                      [                                n
                                                       \
            ∀n ∈ N,         Li es regular, y ∀n ∈ N,         Li es regular.
                      i=1                              i=1

Por inducción en n.
                                  0
                                  S
  I   Caso base n = 0:                 Li = ∅ es regular.
                                 i=1
  I   Caso inductivo:
                                 n
                                 S
      Supongamos que para n > 0,   Li es regular. Veamos que vale
                                          i=1
      para n + 1.
      n+1
       S        n
                S
          Li =    Li ∪ Ln+1 es regular, por ser la union de dos regulares.
      i=1       i=1

La demostración para ∩ es similar.
                                          21 / 31
~~~~

## Página 22

[Ver página en el PDF](clasepumping.pdf#page=22)

~~~~text
Observación
Los lenguajes regulares no están clausurados por unión infinita.

Demostración.
Damos un contraejemplo.                     
Para cada i ≥ 1 sea el lenguaje regular Li = ai bi .
                                                                        ∞
                                                                        S
Si los lenguajes regulares estuvieran clausurados por unión infinita,         Li
                                                                        i=1
debería ser regular.
                  ∞
                  [            ∞
                               [  i i
                                  a b = ak bk : k ∈ N
                                       
                        Li =
                  i=1          i=1

Usando el el Lema de Pumping se demuestra que no es regular.




                                     22 / 31
~~~~

## Página 23

[Ver página en el PDF](clasepumping.pdf#page=23)

~~~~text
Teorema
Todo lenguaje finito es regular.

Demostración.
Sea L un lenguaje finito, con n cadenas, L = {α1 , α2 , . . . , αn }.
Para cada i = 1, 2, . . . n, sea Li = {αi }.
              Sn
Entonces L =      {αi }.
               i=1
Como cada {αi } es regular, entonces L también lo es.




                                     23 / 31
~~~~

## Página 24

[Ver página en el PDF](clasepumping.pdf#page=24)

~~~~text
Definición
Un conjunto A de números naturales es decidible si hay un algoritmo que
para cualquier número natural responde si pertenece o no al conjunto A.

La definición de decidibilidad se extiende a otros conjuntos que los
naturales, y a otros problemas que la pertenecia. En cada caso significa la
existencia de un algoritmos que resuelve la pregunta por sí o por no.




                                   24 / 31
~~~~

## Página 25

[Ver página en el PDF](clasepumping.pdf#page=25)

~~~~text
Sea L un lenguaje regular sobre Σ. Decidir cuales de los siguientes
problemas sobre lenguajes regulares son decidibles.
 1. (Pertenencia) Para toda α ∈ Σ∗ , ¿pertenece α a L?
    Sí es decidible

 2. (Finitud) ¿es L finito?
    Sí es decidible

 3. (Vacuidad)¿es L vacío?
    Sí es decidible

 4. (Equivalencia) Dados los lenguajes regulares L1 y L2 ,
    ¿son L1 y L2 equivalentes?
    Sí es decidible

Demostremos estas afirmaciones.


                                  25 / 31
~~~~

## Página 26

[Ver página en el PDF](clasepumping.pdf#page=26)

~~~~text
Demostración
1. Pertenencia: Dado el lenguaje regular L,
- se construye su AFD M tal que L (M ) = L.
- si α es aceptada, entonces pertenece a L y sino no.




                                  26 / 31
~~~~

## Página 27

[Ver página en el PDF](clasepumping.pdf#page=27)

~~~~text
2. Finitud:
Sea |Q| = n.
L es finito si y solo si ninguna palabra de longitud entre n y 2n − 1.
(izquierda a derecha) Supongamos L es finito pero tiene una palabra de
longitud entre n y 2n − 1. Lema de Pumping también L tiene infinitas de
longitud mayor que n. Contradicción.
(derecha a izquierda) Supongamos L no tiene ninguna palabra de
longitud entre n y 2n − 1 pero es infinito. Sea z la palabra en L más
corta de longitud mayor o igual que 2n. El lema de Pumping afirma que
existe una palabra más corta que z que está en L:
Hay una factorización z = uvw con |uv| ≤ n, |v| ≥ 1 y tenemos que uw
está en L. Dado que |v| ≥ 1 y |uv| ≤ n

                   |z| − n ≤ |uw| = |z| − |v| ≤ |z| − 1

Si |z| = 2n, |uw| es entre n y 2n − 1 contradiciendo la suposición.
Si |z| > 2n, |uw| es estrictamente menor que |z|. O bien |uw| es entre n
y 2n − 1 y llegamos a contradicción, o bien |uw| es mayor o igual que 2n
contradiciendo que z era la más corta de longitud mayor o igual que 2n.
2
                                   27 / 31
~~~~

## Página 28

[Ver página en el PDF](clasepumping.pdf#page=28)

~~~~text
3. Vacuidad: Dado el lenguaje regular L,
- se construye su AFD M tal que L (M ) = L
- se determina el conjunto A de estados alcanzables.
- si F ∩ A = ∅ entonces el lenguaje L es vacío y sino no.




                                  28 / 31
~~~~

## Página 29

[Ver página en el PDF](clasepumping.pdf#page=29)

~~~~text
4. Equivalencia: Dados los lenguajes regulares L1 y L2 , aceptados por los
autómatas M1 y M2 respectivamente, si el lenguaje regular
                                           
                          L1 ∩ L2 ∪ L1 ∩ L2
es vacío entonces L1 y L2 son equivalentes, sino no lo son.




                                  29 / 31
~~~~

## Página 30

[Ver página en el PDF](clasepumping.pdf#page=30)

~~~~text
Ejercicios

     1. Demostrar que los siguientes lenguajes no son regulares
        L = {ai bj : i 6= j}
        La = {xay : x ∈ Σ∗ , y ∈ Σ∗ , |x| = |y|}, donde a es un elemento
        prefijado de Σ.
     2. Sea L un lenguaje regular, y sea n la constante del Lema de
        Pumping para L. Indicar Verdadero o Falso y justificar.
          I Para cada cadena z en L, con |z| ≥ n, la descomposición de z en
            uvw, con |v| ≥ 1 y |uv| ≤ n, es única.
          I Cada cadena z en L, con |z| ≥ n, es de la forma uv i w para algún

            u, v, w, con |v| ≥ 1 y |uv| ≤ n y algun i.
          I Hay lenguajes no regulares que satisfacen la condición afirmada en el

            Lema de Pumping.
     3. Indicar Verdadero o Falso y justificar:
        Sean L1 y L2 lenguajes sobre el alfabeto Σ, tal que L1 ∪ L2 es
        regular. Entonces, tanto L1 como L2 son regulares.


                                       30 / 31
~~~~

## Página 31

[Ver página en el PDF](clasepumping.pdf#page=31)

~~~~text
Ejercicios



     4. Sea C el mínimimo conjunto que contiene a todos los lenguajes
        finitos, y está cerrada por unión finita, intersección, complemento y
        concatenación. ¿ Cuál es la relación entre C y el conjunto de todos
        los lenguajes regulares?
     5. Dar un algoritmo de decisión que determine si el lenguaje aceptado
        por un autómata finito es el conjunto de todas las cadenas del
        alfabeto.
     6. Dar un algoritmo de decisión que determine si el lenguaje aceptado
        por un autómata finito es cofinito.




                                      31 / 31
~~~~
