# CFL: pumping, clausura y decisión — transcripción

[PDF original](clase-LC-clausura-decision.pdf) · [Resumen](clase-LC-clausura-decision.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=1)

~~~~text
  Lenguajes Formales, Auómatas y Computabilidad

                            Clase Teórica
                    Lenguajes libres de contexto,
   lema de pumping, propiedades de clausura, algoritmos de decisión



                     Segundo Cuatrimestre 2024



Bibliografía: Capítulos 6 y 7, Introduction to Automata Theory,
Languages and Computation, J. Hopcroft, R. Motwani, J. Ullman,
Second Edition, Addison Wesley, 2001.


                                 1 / 38
~~~~

## Página 2

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=2)

~~~~text
Gramáticas Libres de Contexto

   Recordemos la definición.
   Definición
   Una gramática G = hVN , VT , P, Si es libre de contexto si las
   producciones en P son de la forma
                                                               ∗
                 A → α, con A ∈ VN             y α ∈ (VN ∪ VT ) .


   Demostraremos que para cada gramática libre de contexto G hay un
   autómata de pila M que acepta el lenguaje generado por dicha gramática
   y viceversa.
   Dada una gramática libre de contexto G, se puede reconocer si una
   palabra pertenece a L(G) en tiempo del orden cúbico de la longitud de la
   palabra. En casos especiales (determinismo), se puede reconocer en
   tiempo lineal. Lo veremos próximamente.


                                      2 / 38
~~~~

## Página 3

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=3)

~~~~text
Lenguaje generado por una gramática
   Recordemos

   Definición (Derivación ⇒)
   Sea G = (VN , VT , P, S) una gramática.
   Si α, β, γ1 , γ2 ∈ (VN ∪ VT )∗ y α → β ∈ P entonces

                                    γ1 αγ2 ⇒ γ1 βγ2

   La relación ⇒ es un subconjunto (VN ∪ VT )∗ × (VN ∪ VT )∗ y significa derivar
   en un solo paso.
                 +     ∗
   Las relaciones ⇒ y ⇒ son la clausura transitiva y reflexo-transitiva
   respectivamente, (más de un paso de derivación, y cero o más pasos ).
                           ∗
   Si α ∈ (VN ∪ VT )∗ y S ⇒ α decimos que α es una forma sentencial de G.

   Definición (Lenguaje generado de una gramática G)
   Dada una gramática G = (VN , VT , P, S),
                                                      +
                               L(G) = {w ∈ T ∗ : S ⇒ w}

                                         3 / 38
~~~~

## Página 4

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=4)

~~~~text
Ejemplo

   Sea G = hVN , VT , P, Si la gramática libre de contexto tal que
   VN = {E}, VT = {+, ∗, id, (, )}, S = E y P tiene

                        E → E + E | E ∗ E | (E) | id

   En cada paso de la de la derivación debemos elegir qué símbolo
   no-terminal reescribiremos y luego debemos elegir una producción que
   tenga ese símbolo del lado izquierdo.
   Si elegimos el no-terminal más a la izquierda,
       ∗
   E ⇒ (id), porque E ⇒ (E) ⇒ (id)
      ∗
   E ⇒ (id + id) porque E ⇒ (E) ⇒ (E + E) ⇒ (id + E) ⇒ (id + id).

   Si elegimos el no terminal más a la derecha,
   E ⇒ (E) ⇒ (E + E) ⇒ (E + id) ⇒ (id + id).


                                      4 / 38
~~~~

## Página 5

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=5)

~~~~text
Lenguajes libres de contexto
   Son exactamente los lenguajes generados por las gramáticas libres de
   contexto G = (N, T, P, S), donde P tiene producciones de la forma
   A → α, α ∈ (V ∪ T )∗ .
   Son exactamente los lenguajes reconocibles por autómatas de pila.
   Se reconocen en tiempo cúbico en longitud entrada (algoritmo CYK).
   Formas normales
   Greibach A → aA1 ...An , n ≥ 0 (da origen a AP sin λ-transiciones)
   Chomsky A → a, A → BC
   Ejemplos
   L = {an bn : n ≥ 1},
   L = {an bn ck } ∪ {an bk ck }
   Contraejemplo
   L = {an bn an } (Lema de Pumping para libres de contexto)
   Nota: Aun no vimos fomas normales, ni algoritmo CYK, ni Lema de
   Pumping para libres de contexto
                                     5 / 38
~~~~

## Página 6

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=6)

~~~~text
Lema (“Pumping” para lenguajes libres de contexto.)
Para todo lenguaje L libre de contexto, existe n > 0 tal que
para toda cadena α en L con |α| ≥ n,
  I   Existe una descomposición de α en cadenas r, x, y, z, s, es decir
      α = rxyzs.
  I   |xyz| ≤ n.
  I   |xz| ≥ 1.
  I   Para todo i ≥ 0, la cadena rxi yz i s pertenece a L.




                                     6 / 38
~~~~

## Página 7

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=7)

~~~~text
Ejemplo
El lenguaje L = {am bm cm : m ≥ 1} no es libre de contexto.

Demostración. Asumamos que L es libre de contexto.
Sea n dado por el Lema de Pumping y sea α = an bn cn .
La longitud n no puede incluir al mismo tiempo aes y cs.
Por el Lema de Pumping, debe haber cadenas donde
(1) aes y bs se repitan, y c permanecen igual, o bien
(2) bs y cs se repitan y las aes permanecen igual.
Pero tales cadenas no están en L.
Llegamos a esta imposibilidad porque asumimos que L era libre de
contexto. Concluimos que no lo es.




                                   7 / 38
~~~~

## Página 8

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=8)

~~~~text
Ejemplo
El lenguaje L = {ww : w ∈ {a, b}∗ } no es libre de contexto.
Demostración. Asumamos que sí.
Sea n dado por el Lema de Pumping, y sea α = an bn an bn .
La longitud n no puede incluir las aes en la primera mitad y las aes en la
segunda mitad, Lo mismo ocurre para las bs.
Por el Lema de Pumping, hay palabrasen L donde a y b se repiten en una
mitad, pero no en la otra. Pero por la definición de L esto es imposible.
Llegamos a esta imposibilidad porque asumimos L es libre de contexto.
Concluimos que no lo es.




                                   8 / 38
~~~~

## Página 9

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=9)

~~~~text
Ejemplo
                    2
El lenguaje L = {am : m ≥ 0} no es libre de contexto.
Demostración. Asumamos que sí.
                                              2
Sean n dado por el Lema de Pumping. Sea α = an .
La cadena de longitud inmediatamente mayor que la de α en L tiene
longitud (n + 1)2 . Por el Lema de Pumping la cantidad de aes a ser
repetidas puede ser menor o igual que n. Dado que

                           n2 + n < (n + 1)2 ,

hay palabras en L cuya longitud no es un cuadrado perfecto.
Por la definición de L esto es imposible. La imposibilidad provino de
suponer que L es libre de contexto. Concluimos que no lo es.




                                   9 / 38
~~~~

## Página 10

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=10)

~~~~text
Para la demostración de Lema de Pumping para lenguajes libres de
contexto usaremos gramáticas libres de contexto.

Definición (Árbol de derivación)
Sea G = hVN , VT , P, Si una gramática libre de contexto y sea α ∈ VT∗ .
Un árbol de derivación para α en G es tal que
 1. la etiqueta de la raiz es el símbolo distinguido S.
 2. cada vértice posee una etiqueta que pertenece al conjunto
    VN ∪ VT ∪ {λ}.
 3. si un vértice es interior, su etiqueta debe pertenecer a VN .
 4. si un vértice n posee la etiqueta A y sus hijos n1 , . . . , nk poseen
    etiquetas X1 , . . . , Xk respectivamente, entonces A → X1 , . . . , Xk
    debe ser una producción de P .
 5. si un vértice posee la etiqueta λ, entonces es una hoja y es el único
    hijo de su padre.



                                    10 / 38
~~~~

## Página 11

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=11)

~~~~text
Ejemplo de un árbol de derivación
   Sea G = hVN , VT , P, Si gramática libre de contexto dada por:
                              E →E+T |T
                              T →T ∗F |F
                            F → id | const | (E)
   Este es un árbol de derivación para id + id ∗ id en G (y es único):




                                     11 / 38
~~~~

## Página 12

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=12)

~~~~text
Definición
Dada una gramática hVN , VT , P, Si y dados X ∈ VT o X ∈ VN .
Llamamos camino de X en un árbol T (A), con A ∈ VN , a la secuencia
A, X1 , . . . , Xk , X tque corresponde a las etiquetas de los vértices de la
rama del árbol. Una hoja de un árbol T (A), es un símbolo t ∈ VT para el
cual hay un camino que empieza en A y termina en t.

Definición
La altura de T (A) es

      máx {|α| : αx es un camino de x y x es una hoja de T (A)}




                                    12 / 38
~~~~

## Página 13

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=13)

~~~~text
Consideremos este árbol de derivación para id + id ∗ id en la gramática G
de uno de los ejemplos.




Altura de T (E) = máx {|α| : αx es un camino de x y x es una hoja de T (A)}
Por lo tanto, la altura de T (E) es 4.


                                  13 / 38
~~~~

## Página 14

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=14)

~~~~text
Observación
Sea G = hVN , VT , P, Si una gramática libre de contexto con P 6= ∅, sea
α ∈ (VN ∪ VT )∗ y sea T (S) un árbol de derivación para α en G cuya
altura designaremos h. Sea

  a = máx {k : (k = |β|, A → β ∈ P, β 6= λ) o (k = 1, A → λ ∈ P )} .

Entonces ah ≥ |α|.




                                  14 / 38
~~~~

## Página 15

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=15)

~~~~text
Demostración. Por inducción en h.
Caso base, h = 0. El único árbol de derivación posible es el símbolo
distinguido S, cuya altura es 0. Por lo tanto ah = a0 = 1 = |S|.
Caso inductivo. Sea γ la base del árbol T (S) para la altura h.
Asumamos HI: ah ≥ |γ|.
Sea α la base de T (S) para la altura h + 1.




Luego a |γ| ≥ |α|.
Pero, por H.I. ah ≥ |γ|, entonces ah+1 = aah ≥ a |γ| ≥ |α|.
2
                                  15 / 38
~~~~

## Página 16

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=16)

~~~~text
Recodemos el enunciado del Lema de Pumping que debemos demostrar.

Lema (“Pumping” para lenguajes libres de contexto.)
Para todo lenguaje L libre de contexto, existe n > 0 tal que
para toda cadena α en L con |α| ≥ n,
  I   Existe una descomposición de α en cadenas r, x, y, z, s, es decir
      α = rxyzs.
  I   |xyz| ≤ n.
  I   |xz| ≥ 1.
  I   Para todo i ≥ 0, la cadena rxi yz i s pertenece a L.




                                    16 / 38
~~~~

## Página 17

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=17)

~~~~text
Demostración del Lema de Pumping para Libres de Contexto.
Sea G = hVN , VT , P, Si una gramática libre de contexto tal que
L = L (G). Sea
a = máx {2} ∪ {|β| : A → β ∈ P, A ∈ VN , β ∈ (VN ∪ VT )∗ }
                                                              


Tomemos   n = a|V |+1.   N
Sea α una cadena en L tal que |α| ≥ n.
Sea T (S) un árbol de derivación para α en G, de altura mínima.
Por el Lema anterior, ah ≥ |α|.
Por lo tanto, ah ≥ |α| ≥ n = a|VN |+1 .
Luego, h ≥ |VN | + 1.
Como h ≥ |VN | + 1, hay un camino a terminales de α de longitud mayor
o igual a |VN | + 1.
Como la cantidad de símbolos no terminales es |VN |, entonces en ese
camino existe un no-terminal repetido. Llamémoslo A.




                                  17 / 38
~~~~

## Página 18

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=18)

~~~~text
Recorriendo dicho camino en forma ascendente consideremos la primera y
la segunda aparición de A, como se ve en la figura.




La segunda aparición de A da lugar a la cadena xyz.
La altura del árbol generado por esta segunda aparición T (A) es menor o
igual que |VN | + 1, por lo tanto,
                         |xyz| ≤ a|VN |+1 = n
Notar que x y z no pueden ser simultáneamente nulas, ya que sino el
árbol de derivación para α no sería18 /
                                    de38altura mínima.
~~~~

## Página 19

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=19)

~~~~text
Luego, existen cadenas r, x, y, z, s ∈ VT∗ tales que
α = rxyzs, |xyz| ≤ n, |xz| ≥ 1, y
                         ∗       ∗             ∗
                      S ⇒ rAs ⇒ rxAzs ⇒ rxyzs.
                          ∗                    ∗
Por lo tanto tenemos A ⇒ y y también A ⇒ xAz.

                                     19 / 38
~~~~

## Página 20

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=20)

~~~~text
Demostremos que ∀i ≥ 0, rxi yz i s ∈ L, por inducción en i.
                                       ∗           ∗
Caso Base, i = 0. Tenemos que S ⇒ rAs ⇒ rys. Por lo tanto,
rys = rx0 yz 0 s está en L.
Caso inductivo, i ≥ 0. Asumamos HI: rxi yz i s ∈ L.
Veamos que se cumple para i + 1. Sabemos que
                              ∗                ∗
                           S ⇒ rxi Az i s ⇒ rxi yz i s.

Pero también se tiene que cumplir que
          ∗            ∗                   ∗
       S ⇒ rxi Az i s ⇒ rxi xAzz i s ⇒ rxi xyzz i s = rxi+1 yz i+1 s.

Por lo tanto rxi+1 yz i+1 s está en L. 2




                                      20 / 38
~~~~

## Página 21

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=21)

~~~~text
Algoritmos de decisión




   Teorema
   Hay un algoritmo para decidir si un lenguaje libre de contexto es vacío.
   Sea n la constante del Lema de Pumping. L es vacío si y solo si ninguna
   palabra de longitud menor que n pertenece a L. (Si hubiera una de
   longitud n o más, por el Lema de Pumping también habría una de
   longitud menor que n.)




                                      21 / 38
~~~~

## Página 22

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=22)

~~~~text
¿Qué hace este algoritmo?




   Input G = (N, T, P, S) libre de contexto
   N0 = ∅
   repetir
           i=i+1
           Ni = {A : A → α ∈ P, α ∈ (Ni−1 ∪ T )∗ } ∪ Ni−1
   hasta que Ni = Ni−1
   Si S ∈ Ni , output sí.




                                   22 / 38
~~~~

## Página 23

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=23)

~~~~text
Algoritmos de decisión




   Teorema
   Hay un algoritmo para decidir si un lenguaje libres de contexto es finito.




                                      23 / 38
~~~~

## Página 24

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=24)

~~~~text
Demostración
   Sea n la constante del Lema de Pumping. L es finito si y solo si ninguna
   palabra de longitud entre n y 2n − 1.
   (izquierda a derecha) Supongamos L es finito pero tiene una palabra de
   longitud entre n y 2n − 1. Lema de Pumping también L tiene infinitas de
   longitud mayor que n. Contradicción.
   (derecha a izquierda) Supongamos L no tiene ninguna palabra de
   longitud entre n y 2n − 1 pero es infinito. Sea w la palabra en L más
   corta de longitud mayor o igual que 2n. El lema de Pumping afirma que
   existe una palabra más corta que w que está en L:
   Hay una factorización w = rxyzs con |xyz| ≤ n, |xz| ≥ 1 y tenemos que
   rx0 yz 0 s = rys está en L. Dado que |xz| ≥ 1 y |xyz| ≤ n

                    |w| − n ≤ |rys| = |w| − |xz| ≤ |w| − 1

   Si |w| = 2n, |rys| es entre n y 2n − 1 contradiciendo la suposición.
   Si |w| > 2n, |rys| es estrictamente menor que w. O bien |rys| es entre n
   y 2n − 1 y llegamos a contradicción, o bien |rys| es mayor o igual que 2n
   contradiciendo que w era la más corta de longitud mayor o igual que 2n.
   2
                                     24 / 38
~~~~

## Página 25

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=25)

~~~~text
Algoritmos de decisión




   Teorema
   Hay un algoritmo para decidir la pertenecia de una palabra a un lenguaje
   libre de contexto.
   Demostración: Algoritmo de parsing CYK o Earley (en una próxima
   clase).




                                     25 / 38
~~~~

## Página 26

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=26)

~~~~text
Cota en la cantidad de pasos en una derivación

                                                                          +
   Una gramática no es recursiva a izquierda si no tiene derivaciones A ⇒ Aα,
                                                                          L
   para ningún α ∈ (VN ∪ VT )∗ .

   Lema (Lema 4.1 Aho-Ullman vol. 1)
   Sea G = (N, T, P, S) libre de contexto y no recursiva a izquierda. Existe una
                            i
   constante c tal que si A ⇒ wBα y entonces i ≤ c|w|+2 .
                            L

   Se puede demostrar un resultado mucho más ajustado, con i lineal en n, pero
   la misma constante.
   En particular, el resultado anterior vale para w igual a la cadena vacía. Así
   obtenemos el resultado que necesitamos para la demostración del teorema.

   Corolario
   Sea G libre de contexto y no recursiva. Existe una constante c tal que para
                                         i
   todo par de no terminales A, B, si A ⇒ Bα entonces i ≤ c2 .
                                          L




                                         26 / 38
~~~~

## Página 27

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=27)

~~~~text
Demostración del lema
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
                                           27 / 38
~~~~

## Página 28

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=28)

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



                                   28 / 38
~~~~

## Página 29

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=29)

~~~~text
Propiedades de Clausura




   Teorema
   Los lenguajes libres de contexto están cerrados por unión, concatenación,
   reversa y clausura de Kleene.
   No están cerrados por intersección, diferencia, complemento.
   Sin embargo la intersección de libre de contexto con regular es libre de
   contexto.




                                      29 / 38
~~~~

## Página 30

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=30)

~~~~text
Demostración del teorema

   union (gramática)
       Supongamos G1 = (N1 , T1 , P1 , S1 ) y G2 = (N2 , T2 , P2 , S2 ).
       Definimos G = (N1 ∪ N2 ∪ {S}, T1 ∪ T2 , P, S) donde
       P = P1 ∪ P2 ∪ {S → S1 |S2 }
   concatenacion (gramática)
       Supongamos G1 = (N1 , T1 , P1 , S1 ) y G2 = (N2 , T2 , P2 , S2 ).
       Definimos G = (N1 ∪ N2 ∪ {S}, T1 ∪ T2 , P, S) donde
       P = P1 ∪ P2 ∪ {S → S1 S2 }
   clausura Kleene (gramática)
       Supongamos G = (N, T, P, S)
       Definimos G0 = (N ∪ {S 0 }, T, P 0 , S 0 ) donde
       P 0 = P ∪ {S 0 → SS 0 |λ}
   interseccion con lenguaje regular (autómata de pila para lenguaje intersección)


                                       30 / 38
~~~~

## Página 31

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=31)

~~~~text
Demostración del teorema



   reversa (gramática invertiendo cuerpo gramática)
       Supongamos G = (V, T, P, S) es libre de contexto, L = L(G).
       Construimos G0 = (V, T, P 0 , S) para LR así:
       Para cada producción X → α en P ponemos X → αR en P 0 .
       Supongamos P tiene S → uXv y X → α.
       Entonces P 0 tiene S → v R XuR y X → αR .
       Luego S ⇒ uαv y S ⇒0 v R αR uR .
                G           G
       Dado que v R αR uR = (uαv)R , tenemos S ⇒0 (uαv)R .
                                                 G




                                    31 / 38
~~~~

## Página 32

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=32)

~~~~text
Demostración del teorema


   No están clausurados por :
   intersección
        Sean los lenguajes libres de contexto
        L1 = {ai bj cj } y L2 = {ai bi cj } .
        Notemos que L1 ∩ L2 = {ai bi ci } no es libre de contexto.
   complemento
       Supongamos que el complemento fuera libre de contexto.
       Entonces
       L1 ∩ L2 = L1 ∪ L2 sería libre de contexto.
   diferencia
        Si lo fuera entonces Σ∗ − L deberia ser libre de contexto
   2



                                      32 / 38
~~~~

## Página 33

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=33)

~~~~text
Definición (Gramáticas ambiguas)
Una gramática libre de contexto G es ambigua si existe α ∈ L (G) con
más de una derivación más a la izquierda.




                                 33 / 38
~~~~

## Página 34

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=34)

~~~~text
Ejemplo
Dada la gramática G = h{E} , {+, ∗, id, const} , P, Ei con

                        P ={     E → E + E,
                                 E → E ∗ E,
                                 E → id,
                                 E → const},

Para G podemos dar dos árboles de derivación distintos para id + id *
id:




                                 34 / 38
~~~~

## Página 35

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=35)

~~~~text
Definición
Un lenguaje libre de contexto es inherentemente ambiguo si solamente
admite gramáticas ambiguas.

Ejemplo
Este lenguaje es libre de contexto es inherentemente ambiguo:

             {an bm cm dn |n, m > 0} ∪ {an bn cm dm |n, m > 0}.

Es libre de contexto porque es la unión de dos conjuntos que lo son.
Hopcroft y Ullman (1979) mostraron que no hay forma de derivar de
manera no ambigua las cadenas de la intersección de ambos lenguajes, es
decir del conjunto
                           {an bn cn dn |n > 0},
(además este conjunto intersección no es libre de contexto).



                                   35 / 38
~~~~

## Página 36

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=36)

~~~~text
El problema de si una gramática es inherentemente ambigua es
indecidible. Es equivalente al problema de correspondencia de Post.
Dadas dos listas de palabras sobre un alfabeto (con al menos dos
símbolos) α1 , . . . , αN y β1 , . . . , βN decidir si hay una secuencia de índices
(ik )1≤k≤K con K ≥ 1 y 1 ≤ ik ≤ N tal que αi1 . . . αiK = βi1 . . . βiK .
Ejemplo
α1 = a, α2 = ab, α3 = bba
β1 = baa, β2 = aa, β3 = bb.
Solución= (3, 2, 3, 1) porque
α3 α2 α3 α1 = bba + ab + bba + a = bbaabbbaa = bb + aa + bb + baa = β3 β2 β3 β1 .




                                       36 / 38
~~~~

## Página 37

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=37)

~~~~text
Resumen: Decisión de lenguajes libres de contexto


   Sea G gramática libre de contexto y sea L = L(G).
   Hay algoritmos para :
   L = ∅?
   L finito?
   L infinito?
   w ∈ L? en tiempo cúbico en la longitud de w (algoritmo CYK).
   No hay algoritmos para:
   L es regular?
   G libre de contexto es ambigua?
   L1 = L2 ?
   L = Σ∗ ?
   L1 ⊆ L2 ?
   L1 ∩ L2 = ∅?



                                     37 / 38
~~~~

## Página 38

[Ver página en el PDF](clase-LC-clausura-decision.pdf#page=38)

~~~~text
Preguntas

    1. Sea L un lenguaje. Si todas las palabras de L validan el Lema de
       Pumping para lenguajes libres de contexto, ¿Podemos concluir que
       L es un lenguaje libre contexto?
    2. Sea L un lenguaje regular. Demostrar que todas las palabras de L
       validan el Lema de Pumping para lenguajes libres de contexto.
    3. Mostrar que L = {ap : p es número primo} no es libre de contexto.
       Ayuda: . Asumir L es libre de contexto, y n es la longitud dada por
       el Lema de Pumping. Sea m el primer primo mayor o igual que n,
       considerar α = am y bombear m + 1 veces.
    4. Demostrar que un lenguaje regular intersección un lenguaje libre de
       contexto es libre de contexto. Ayuda: Definir el autómata de pila que
       lo reconoce.
    5. Demostrar que hay lenguajes que pueden ser reconocidos con un
       autómata con dos pilas pero no pueden ser reconocidos con un
       autómata con una sola pila. Ayuda: los ejemplos en esta clase.


                                    38 / 38
~~~~
