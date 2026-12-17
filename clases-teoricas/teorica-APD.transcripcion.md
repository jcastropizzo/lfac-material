# Autómatas de pila determinísticos y gramáticas LR — transcripción

[PDF original](teorica-APD.pdf) · [Resumen](teorica-APD.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](teorica-APD.pdf#page=1)

~~~~text
  Lenguajes Formales, Autómatas y Computabilidad

            Autómatas de Pila Determinísticos y Gramáticas LR



                          Segundo Cuatrimestre 2024


Bibliografía para esta clase:
A. V. Aho, J. D. Ullman, The Theory of Parsing, Translation, and Compiling, Vol. 1 y
2, Parsing. Prentice Hall, 1972.
Capítulo 2.6
https://www-2.dc.uba.ar/staff/becher/Aho-Ullman-Parsing-V1.pdf
https://www-2.dc.uba.ar/staff/becher/Aho-Ullman-Parsing-V2.pdf
John Hopcroft & Jeffrey Ullma, Introduction to Automata Theory, Languages and
Computation, Addison Wesley, 1979
https://www-2.dc.uba.ar/staff/becher/hopcroft.djvu
Capítulo 10

                                                                                       1 / 37
~~~~

## Página 2

[Ver página en el PDF](teorica-APD.pdf#page=2)

~~~~text
Autómatas de pila determinísticos


   Recordemos
   Definición (Autómata de Pila determinístico, página 184 Aho Vol1)
   Un autómata de pila P = hQ, Σ, Γ, δ, q0 , Z0 , F i, con

                     δ : Q × (Σ ∪ {λ}) × Γ → P(Q × Γ∗ )

   es determinístico si para cada a ∈ Σ, q ∈ Q y Z ∈ Γ se cumple que
        δ(q, a, Z) contiene a lo sumo un elemento y δ(q, λ, Z) = ∅
        ó
        δ(q, a, Z) = ∅ y δ(q, λ, Z) tiene a lo sumo un elemento.




                                                                       2 / 37
~~~~

## Página 3

[Ver página en el PDF](teorica-APD.pdf#page=3)

~~~~text
Ejemplo
El siguiente autómata de pila M es determinístico




                                   ∗
L (M ) = α − αR : α ∈ (Σ \ {0 −0 }) .
        
                                                    3 / 37
~~~~

## Página 4

[Ver página en el PDF](teorica-APD.pdf#page=4)

~~~~text
Teorema
No es cierto que para cada autómata de pila no determinístico existe otro
determinístico que reconoce el mismo lenguaje.
Es decir, hay lenguajes libres de contexto que no son aceptados por
ningún autómata de pila determinístico.
Demostración. L = {wwR } es aceptado por AP no-determinístico pero
no es aceptado por ningun AP determinístico ver Hopcroft, Motwani
Ulman (2001) página 249:




0n 110n aceptado.
0n 110n 0m 110m , aceptado solamente si m = n. Pero la pila ya está vacía!   4 / 37
~~~~

## Página 5

[Ver página en el PDF](teorica-APD.pdf#page=5)

~~~~text
Lenguaje Determinístico
   Recordemos
   Definición (Lenguaje libre de contexto determinístico)
   Un lenguaje L es libre de contexto determinístico si existe un autómata
   de pila determinístico (APD) M tal que L = L(M ).
   Se reconocen en tiempo lineal.
   Son exactamente som lenguajes LR(k) para k ≥ 1.
   Ejemplos
   L = {an bn }
   L = {ai bi aj : i, j ≥ 1}
   Contraejemplos
   L0 = {ai bi ci : i ≥ 1} no es libre de contexto (lema de Pumping)

   L1 = {ai bj aj : i 6= j} no es libre de contexto (Lema de Ogden)

   L2 = {ai bj aj : i 6= j} ∪ {ai bi aj : i 6= j} no es libre de contexto

   L3 = {ai bi aj : i, j ≥ 1} ∪ {ai bj aj : i, j ≥ 1} libre de contexto no determinístico
                                                                                   5 / 37
~~~~

## Página 6

[Ver página en el PDF](teorica-APD.pdf#page=6)

~~~~text
Teorema
El complemento de un lenguaje libre de contexto determinìstico es otro
lenguaje libre de contexto determinístico.




                                                                         6 / 37
~~~~

## Página 7

[Ver página en el PDF](teorica-APD.pdf#page=7)

~~~~text
Idea ingenua para la demostración, que no funciona.
   Dado APD M definir APD M 0 , donde los estados finales pasen a ser
   no-finales y viceversa. El lenguaje aceptado porM 0 no necesarimente es el
   complemento del lenguaje aceptado por M .
    1. M puede no consumir totalmente la cadena de entrada
       porque M alcanza una configuración desde la cual ninguna
       transición es posible.
       ó
       porque M entra en un ciclo infinito de transiciones-λ
       En ambos casos la cadena no consumida es rechazada por ambos
       autómatas.
    2. El autómata M consume toda la cadena de entrada, pero hay
       alguna cadena que, luego de consumida, deja al autómata en una
       configuración tal que éste pueda hacer transiciones λ pasando por
       estados finales y no-finales. El lenguaje aceptado por M 0 no es el
       complemento del lenguaje aceptado por M .

                                                                                7 / 37
~~~~

## Página 8

[Ver página en el PDF](teorica-APD.pdf#page=8)

~~~~text
Configuraciones ciclantes

   Es posible que un autómata de pila determinístico realice una cantidad
   infinita de λ-movimientos desde alguna configuración, es decir,
   movimientos que no leen de la cinta de entrada.

   Definición (Configuracion ciclante, Aho Ullman vol 1 pagina 187)
   Sea P = hQ, Σ, Γ, δ, q0 , Z0 , F i un autómata de pila determinístico.
   Una configuración (q, w, α), con |α| ≥ 1, cicla si

                    (q, w, α) ` (p1 , w, β1 ) ` (p2 , w, β2 ) ` . . .

   con |βi | ≥ |α| para todo i.
   Así, una configuración cicla si P realiza un número infinito de
   movimientos sin leer ningún símbolo de la entrada y el tamaño de la pila
   es de tamaño mayor of igual que |α|. La pila puede crecer
   indefinidamente o ciclar entre distintas cadenas.


                                                                              8 / 37
~~~~

## Página 9

[Ver página en el PDF](teorica-APD.pdf#page=9)

~~~~text
APD sin ciclos




   Teorema (APD sin ciclos- Teorema 2.22 Aho Ullman vol 1, pagina 207)
   Para todo APD P hay otro APD P 0 tal que L(P ) = L(P 0 ) y P 0 no tiene
   configuraciones ciclantes.




                                                                             9 / 37
~~~~

## Página 10

[Ver página en el PDF](teorica-APD.pdf#page=10)

~~~~text
Demostración del Teorema APD sin ciclos




   Lema (Lema 2.20 de Aho y Ullman vol 1 (pagina 172))
                                                            n
   Sea P = (Q, Σ, Γ, δ, q0 , Z0 , F ) un APD. Si (q, w, A) ` (q 0 , λ, λ) entonces
                                            n
   para toda A ∈ Γ y α ∈ Γ∗ (q, w, Aα) ` (q 0 , λ, α).
   2




                                                                                     10 / 37
~~~~

## Página 11

[Ver página en el PDF](teorica-APD.pdf#page=11)

~~~~text
Detección de configuraciones ciclantes APD

   Dado APD P = (Q, Σ, δ, Γ, q0 , Z0 , F ), la función de transición es una
   función parcial δ : Q × (Σ ∪ {λ}) × Γ → Q × Γ∗
   La máxima cantidad de transiciones que P puede hacer sin leer de la
   entrada y sin repetir el estado ni el tope de la pila es |Q| × |Γ|.
   En cada transición se escriben en la pila a lo sumo ` símbolos de Γ.
   La cantidad máxima de configuraciones distintas sin leer la entrada
   contando la pila entera es:

        |Q| × (la cantidad de posibles pilas de longitud hasta |Q|`|Γ|)
                           |Q|`|Γ|
                            X                     |Γ|`|Q||Γ|+1 − 1
                     |Q|             |Γ|i = |Q|                    .
                            i=0
                                                       Γ−1

   Este es el máximo de transiciones-λ que P puede hacer sin ciclar.


                                                                              11 / 37
~~~~

## Página 12

[Ver página en el PDF](teorica-APD.pdf#page=12)

~~~~text
APD que leen toda la entrada




   Definition
   Un APD P = (Q, Σ, Γ, δ, q0 , Z0 , F ) es continuo si para todo w ∈ Σ∗
                                                  ∗
   extiste p ∈ Q y α ∈ Γ∗ tales que (q0 , w, Z0 ) ` (p, λ, α).
   Es decir, APD P es continuo si lee toda la cadena de entrada.




                                                                           12 / 37
~~~~

## Página 13

[Ver página en el PDF](teorica-APD.pdf#page=13)

~~~~text
Lema
Para todo APD existe otro equivalente y continuo.

Demostración.
Sea P = (Q, Σ, Γ, δ, q0 , Z0 , F ) un APD. Construimos APD P 0 equivalente para
que en cualquier configuración donde quede entrada por leer, haya un próximo
movimiento.
Algoritmo 2.16 , Aho Ullman vol 1, pag 187
 C1    = {(q, Z)|    (q, λ, Z) es una configuración ciclante y no existe g en F
                                                              ∗
                     para ningun α ∈ Γ∗ tal que (q, λ, Z) ` (g, λ, α)}
 C2    = {(q, Z)|    (q, λ, Z) es una configuracion ciclante y hay un g ∈ F y
                                                  ∗
                     α ∈ Γ∗ tales que (q, λ, Z) ` (g, λ, α)}
Supongamos P siempre tiene una próxima transición.
Sea P 0 = (Q ∪ {f, t}, Σ, Γ, δ 0 , q0 , Z0 , F ∪ {f }) donde f y t son nuevos.
La función δ 0 : Q × (Σ ∪ {λ}) × Γ → Q × Γ∗ se define así:
Para todo (q, Z) 6∈ (C1 ∪ C2 ), δ 0 (q, λ, Z) = δ(q, λ, Z).
Para todo (q, Z) en C1 , δ 0 (q, λ, Z) = (t, Z).
Para todo (q, Z) en C2 , δ 0 (q, λ, Z) = (f, Z).
Para todo a ∈ Σ y Z ∈ Γ, δ 0 (f, a, Z) = (t, Z) y δ 0 (t, a, Z) = (t, Z).

                                                                                  13 / 37
~~~~

## Página 14

[Ver página en el PDF](teorica-APD.pdf#page=14)

~~~~text
Demostración del Teorema
   Sea APD P = hQ, Σ, Γ, δ, q0 , Z0 , F i, continuo.
   Definimos P 0 = hQ0 , Σ, Γ, δ 0 , q00 , Z0 , F 0 i un APD donde

                        Q0 = {[q, k] : q ∈ Q y k = 0, 1, 2} ,

   El propósito de k es indicar si entre transiciones con consumo de entrada
   en P pasó o no por un estado final.

                                    
                                        [q0 , 0]   si q0 6∈ F
                            q00 =
                                        [q0 , 1]   si q0 ∈ F

                                F 0 = {[q, 2] : q ∈ Q}
   0 indica que P no paso por F
   1 indicaque P sí paso por F
   2 indica que P no pasó por F y P va a seguir leyendo.
   Para todo q ∈ Q, [q, 2] es estado final al que llega P 0 antes de que P lea
   un nuevo simbolo.
                                                                                 14 / 37
~~~~

## Página 15

[Ver página en el PDF](teorica-APD.pdf#page=15)

~~~~text
La función de transición δ 0 : Q × (Σ ∪ {λ}) × Γ → Q × Γ∗ se define así:

• Si P lee desde q símbolo a, δ(q, λ, Z) = ∅ y δ (q, a, Z) = (p, γ)
entonces
δ 0 ([q, 0], λ, Z) = ([q, 2], Z)
 P 0 acepta la entrada antes de leer a porque P no la aceptó,
                                      
 0                  0                   ([p, 0], γ), si p 6∈ F
δ ([q, 1], a, Z) = δ ([q, 2], a, Z) =
                                        ([p, 1], γ), si p ∈ F
• Si P no lee desde q símbolo a, δ (q, λ, Z) = (p, γ) y δ(q, a, Z) = ∅
entonces
δ 0 ([q, 1] , λ, Z) = 
                      ([p, 1], γ)
                         ([p, 0], γ), si p 6∈ F
δ 0 ([q, 0] , λ, Z) =
                         ([p, 1], γ), si p ∈ F
Para terminar la demostración debemos ver que para toda w ∈ Σ∗ ,
δ(q0 , w, Z0 ) ∈ F si y solo si δ 0 (q00 , w, Z0 ) 6∈ F 0 .


                                                                           15 / 37
~~~~

## Página 16

[Ver página en el PDF](teorica-APD.pdf#page=16)

~~~~text
16 / 37
~~~~

## Página 17

[Ver página en el PDF](teorica-APD.pdf#page=17)

~~~~text
Supongamos w = a1 . . . an ∈ Σ+ , δ(q0 , w, Z0 ) ∈ F . Llamemos qi0 = q0 .
                          +                           +                   +
(qi0 , a1 . . . an , Z0 ) ` (qi1 , a2 . . . an , α1 ) ` (qin−1 , an , αn−1 ` (qin , λ, αn ).
                          P                           P                   P
Hay dos posibilidades:
O bien qin ∈ F
                                        +
O bien qin 6∈ F y qin , λ, αn ) ` (qim , λ, αm ) ` (q, λ, α),                 q ∈ F.
                                        P                    P
Por lo tanto
                                +                                   +
([qi0 , j0 ], a1 . . . an , Z0 ) `0 ([qi1 , j1 ], a2 . . . an , α1 ) `0
                                P                                   P
                                 +
([qin−1 , jn−1 ], an , αn−1 `0 ([qin , jn ], λ, αn ).
                                 P
Si qin ∈ F , jn = 1 por lo tanto δ 0 ([q0 , j0 ], w, Z0 ) 6∈ F 0 .
                                       +
Si qin 6∈ F , ([qin , jn ], λ, αn ) ` ([qim , jm ], λ, αm ), qm ∈ F .
Dado que qm ∈ F , i = 1,por lo tanto δ 0 ([q0 , j0 ], w, Z0 ) 6∈ F 0 .
Para terminar la prueba hay que mostrar que :
si δ(q0 , w, Z0 ) 6∈ F entonces δ 0 (q00 , w, Z0 ) ∈ F 0 .
Para eso veremos que despues de leer toda la entrada P llega a un estado
p no final, y eso have que P 0 llegue a [p, 0] y a [p, 2], que es final. Si P
sigue con transiciones λ que lo llevan a q no final, P 0 irá a estado [q, 0] y
[q, 2] que es final.
2
                                                                                               17 / 37
~~~~

## Página 18

[Ver página en el PDF](teorica-APD.pdf#page=18)

~~~~text
Propiedades de clausura
lenguajes libres de contexto determinísticos


   Están clausurados por
   Complemento (L) ( dimos un automata de pila deterministico)
   Interseccion con lenguaje regular (autómata para lenguaje intersección)
   Concatenación de L deterministico seguido de lenguaje regular (automata).


   pre(L): subconjunto de cadenas de L con un prefijo propio en L
   M in(L) cadenas de L no tienen un prefijo propio en L.
   M ax(L) cadenas de L que no son un prefijo de una cadena más larga en L




                                                                             18 / 37
~~~~

## Página 19

[Ver página en el PDF](teorica-APD.pdf#page=19)

~~~~text
Propiedades de clausura de lenguajes deterministicos




  No están clausurados por
  interseccion
  union
  reversa
  concatenacion
  clausura de Kleene




                                                       19 / 37
~~~~

## Página 20

[Ver página en el PDF](teorica-APD.pdf#page=20)

~~~~text
Lenguajes determinísticos no están clausurados por Intersección




    L1 = {ai bi cj : i, j ≥ 0} es LC deterministico
    L2 = {ai bj cj : i, j ≥ 0} es LC deterministico
    L1 ∩ L2 = {an bn cn : n ≥ 0} no es libre de contexto (Pumping)




                                                                     20 / 37
~~~~

## Página 21

[Ver página en el PDF](teorica-APD.pdf#page=21)

~~~~text
Lenguajes determinísticos no están clausurados por union




   Sabemos que están clasurados por complemento.
   Si estuvieran clasurados por unión, también lo estarían por intersección
   porque

                              L1 ∩ L2 = L1 ∩ L1
   Y ya demostramos que no estan clasurados por intersección.




                                                                              21 / 37
~~~~

## Página 22

[Ver página en el PDF](teorica-APD.pdf#page=22)

~~~~text
Lenguajes determinísticos no están cerrados por reversa


    L = {cai bi aj : i, j ≥ 1} ∪ {c2 ai bj aj : i, j ≥ 1} es LC deterministico




    Supongamos
    LR = {aj bj ai c2 : i, j ≥ 1} ∪ {aj bi ai c : i, j ≥ 1} es LC deterministico.
    Quitar las c’s del final debería dejar un lenguaje determinístico.
    Sin embargo,
    LR = {aj bj ai : i, j ≥ 1} ∪ {aj bi ai : i, j ≥ 1} es LC no deterministico.


                                                                                    22 / 37
~~~~

## Página 23

[Ver página en el PDF](teorica-APD.pdf#page=23)

~~~~text
Lenguajes determinísticos no están cerrados por concatenación



   Sea R = {c, c2 }.
   Sea L = {cai bi aj : i, j ≥ 1} ∪ {ai bj aj : i, j ≥ 1} (es LC determinístico)
   RL ∩ c2 a∗ b∗ c∗ = c2 L0 , con L0 = {ai bi aj : i, j ≥ 1} ∪ {ai bj aj : i, j ≥ 1}.
   debería ser LC-determinístico,
   porque interseccion de LC-determinístico y regular es LC-determinístico.
   Y tambien L0 deberia ser LC-determinístico porque quitar dos transiciones
   iniciales no afectaría.
   Sin embargo, sabemos que L0 es LC-no-determinístico.
   ¡Atención!
   Si L es LC-deterministico y R es regular entonces LR es LC-deterministico.




                                                                                        23 / 37
~~~~

## Página 24

[Ver página en el PDF](teorica-APD.pdf#page=24)

~~~~text
Lenguajes determinísticos no están cerrados por clausura Kleene




   Sea L = {ai bi aj : i, j ≥ 1} ∪ {cai bj aj : i, j ≥ 1} ∪ {c}, que es
   LC-determinístico.
   Entonces
   L∗ ∩ c2 a+ b+ a+ = c2 ({ai bi aj : i, j ≥ 1} ∪ {ai bj aj : i, j ≥ 1}).
   Si L∗ fuera LC-deterministico tambien lo sería
   {ai bi aj : i, j ≥ 1} ∪ {ai bj aj : i, j ≥ 1}.
   Pero no lo es.




                                                                            24 / 37
~~~~

## Página 25

[Ver página en el PDF](teorica-APD.pdf#page=25)

~~~~text
Decisión sobre lenguajes determinísticos
   Sea L determinístico.
   Hay algoritmos para :
   L = ∅? (igual que caso no determinístico)
   L finito? (pumping)
   L infinito? (pumping)
   L cofinito? (pumping sobre L complemento)
   L = Σ∗ ? (L = ∅ ?)
   L1 = L2 ? Géraud Sénizergues, 2002 Gödel Prize , for proving in 1997
   that equivalence of deterministic pushdown automata is decidable
   w ∈ L? en tiempo lineal en la longitud de w (algoritmo LR).
   L es regular? R. Steans. A Regularity Test for Pushdown Machines. Information and
   Control 11, 323-340,1967
   L = R?
   L⊆R?
   No hay algoritmos para:
   L1 ⊆ L2 ?
   L1 ∩ L2 = ∅?
                                                                                       25 / 37
~~~~

## Página 26

[Ver página en el PDF](teorica-APD.pdf#page=26)

~~~~text
Libre de contexto Determinístico implica No Ambiguo
   Recordemos
   Definición
   Para todo A ∈ VN , α1 , α2 ∈ (VT ∪ VN )∗ ,
     I   α1 Aα2 ⇒ α1 α0 α2 es una drivación más a la izquierda si
                 L
         A → α0 ∈ P y α1 ∈ VT∗ .
     I   α1 Aα2 ⇒ α1 α0 α2 es una derivación más a la derecha si
                 R
         A → α0 ∈ P y α2 ∈ VT∗ .

   Definición (Gramáticas ambiguas)
   Una gramática libre de contexto G es ambigua si existe α ∈ L (G) con
   más de una derivación más a la izquierda.
   Los lenguajes determinísticos libres de contexto admiten una gramática
   libre de contexto no ambigua.
   Y hay una clase importante de lenguajes no determinísticos libres de
   contexto que también admiten una gramática libre de contexto no
   ambigua.
                                                                            26 / 37
~~~~

## Página 27

[Ver página en el PDF](teorica-APD.pdf#page=27)

~~~~text
Gramáticas LR(k)

  Las gramáticas LR(k), con k un número entero mayor o igual que 0, son
  gramáticas libres de contexto no ambiguas para las cuales dada una
  expresión del lenguaje se puede encontrar su derivación más a la derecha
  de manera “bottom-up”, de modo tal que en cada paso de la derivación
  está determinada por los símbolos ya leídos de la cadena de entrada y k
  símbolos más. De esta forma, cada paso de la derivación se resuelve
  esencialmente en tiempo constante.
  La definición de gramática LR(k)se debe a Knuth (1965). Luego la
  técnica fue mejorada por muchos otros entre ellos De Remer (1969),
  Karenjack (196), Aho Ullman (1971).
  El concepto LR(k) se extendio a gramáticas sensitivas al contexto
  Walters (1970).
  Los lenguajes LR(k) son exactamete los lenguajes reconocidos por
  autómatas de pila determinísticos.


                                                                             27 / 37
~~~~

## Página 28

[Ver página en el PDF](teorica-APD.pdf#page=28)

~~~~text
Gramáticas LR(k)


  Sea G = (T, N, P, S) libre de contexto y no ambigua. Consideremos la
  gramática extendida G0 = (T, N ∪ {S 0 }, P ∪ {S 0 → S}, S 0 ).
  Sea w una cadena de L(G). Dado que G es no ambigua hay una única
  secuencia de formas sentenciales α0 , α1 , . . . αm tal que

       S 0 = α0 ,   αi ⇒αi+1 , para i = 0, 1, . . . , m − 1, y   αm = w,
                       R

  donde S 0 es un nuevo símbolo de inicio y las derivaciones en G0 .
  El parsing a derecha de w es la secuencia de las m producciones usadas
  en la derivación de w. Las gramáticas LR(k) aseguran que αi es
  determinable teniendo en cuenta los k símbolos más del input w que los
  ya leídos.




                                                                           28 / 37
~~~~

## Página 29

[Ver página en el PDF](teorica-APD.pdf#page=29)

~~~~text
Gramáticas LR(k)

  Definición (Gramática LR(k))
  Dada una gramática libre de contexto G = (N, T, P, S) definimos la
  gramática aumentada G0 = (N ∪ {S 0 }, T, P ∪ {S 0 → S}, S 0 ).
  La gramática G es LR(k), con k ≥ 0, si estas tres condiciones
                              ∗
                           S 0 ⇒ αAz... ⇒ αβz...
                               R          R
                             0 ∗
                           S ⇒ γBz.... ⇒ αβz...
                              R           R
                           |z| = k
                         ó
                              ∗
                           S 0 ⇒ αAz ⇒ αβz
                               R      R
                             0 ∗
                           S ⇒ γBz ⇒ αβz
                              R       R
                           |z| < k

  implican α = γ, A = B.
                                                                       29 / 37
~~~~

## Página 30

[Ver página en el PDF](teorica-APD.pdf#page=30)

~~~~text
Ejemplo: gramática no LR(0) , sí LR(1)



                               S0   →   S
                                S   →   Sa | a

  Este par de derivaciones muetran que G no es LR(0)
                         ∗
                      S0 ⇒ S0 ⇒ S
                         R     R
                       0 ∗
                      S ⇒ S ⇒ Sa
                         R     R




                                                       30 / 37
~~~~

## Página 31

[Ver página en el PDF](teorica-APD.pdf#page=31)

~~~~text
Para decidir si la gramática G cumple la definición de LR(1) debemos
considerar todo par de derivaciones de uno o más pasos. Hay 3 casos.
Primer Caso. Supongamos ` > 0 Consideremos este par de derivaciones
                        ∗
                     S0 ⇒ S    ⇒a
                        R      R
                      0 ∗
                     S ⇒ Sa` ⇒ aa`
                        R      R

La única asignación posible para considerar la definición LR(1) es:

                      α = γ = λ, A = B = S, β = a,

No hay z de longitud 1 coincidente, por lo tanto no hay que verificar la condición.
Concluimos que este par de derivaciones es consistente con la definición de LR(1).




                                                                                31 / 37
~~~~

## Página 32

[Ver página en el PDF](teorica-APD.pdf#page=32)

~~~~text
Segundo Caso. Consideremos este par de derivaciones, para j > 0, ` > 0,
                       ∗
                   S 0 ⇒ Saj      ⇒ aaj
                       R          R
                     0 ∗    j+`
                   S ⇒ Sa         ⇒ aaj+`
                      R           R

Se cumple la condición de LR(1) para z = a,

                      α = γ = λ, A = B = S, β = a,

Concluimos que este par de derivaciones es consistente con la definición de LR(1).


Tercer Caso. Consideremos este par de derivaciones,
                                       ∗
                                   S 0 ⇒ S 0 ⇒S
                                        R   R
                                      0 ∗
                                   S ⇒ S⇒Sa
                                       R    R

No hay z de longitud 1 coincidente, por lo tanto no hay que verificar la condición.
Concluimos que este par de derivaciones es consistente con la definición de LR(1).


De los tres casos concluímos que la gramática G es LR(1).

                                                                                32 / 37
~~~~

## Página 33

[Ver página en el PDF](teorica-APD.pdf#page=33)

~~~~text
Ejemplo de gramática que no es LR(k) para ningun k



                                 S       →   Ab| Bc
                                A        →   Aa| λ
                                B        →   Ba| λ

   Observemos que para todo k ≥ 0 tenemos
                                     ∗
                                S 0 ⇒ Aak b⇒ ak b
                                   R          R
                                 0 ∗
                                S ⇒ Bak c⇒ ak c
                                     R        R


   Tenemos que para z = ak y β = λ no se cumple la condición porque A 6= B.
   Notar que G no es LL(k) para ningun k porque es recursiva a izquierda.
   Sin embargo L(G) = a∗ b|a∗ c es regular por lo tanto admite una gramática LL
   y también admite una gramática LR.



                                                                                  33 / 37
~~~~

## Página 34

[Ver página en el PDF](teorica-APD.pdf#page=34)

~~~~text
Las gramáticas LR son no ambiguas

   Teorema
   Toda gramática LR es no ambigua.
   Demostración. Supongamos una gramática LR(k) que es ambigua.
   Entonces hay una cadena w y dos derivaciones

                          S⇒α1 ⇒α2 . . . ⇒αn ⇒w
                            R     R       R    R
                          S⇒β1 ⇒β2 . . . ⇒βm ⇒w
                             R    R       R    R

   Consideremos el menor i tal que αn−i 6= βm−i . Sea y = αn−(i−1) .
                                      ∗
                                 S ⇒ αn−i ⇒y
                                   R      R
                                   ∗
                                 S ⇒ βm−i ⇒y
                                   R      R

   Sea z ∈ T ∗ el sufijo más largo de αn−i (solamente símbolos terminales)
   que también es sufijo de y (puede ser vacío). Dado que αn−i 6= βm−i es
   imposible que la gramática sea LR(k). 
                                                                             34 / 37
~~~~

## Página 35

[Ver página en el PDF](teorica-APD.pdf#page=35)

~~~~text
Lenguajes LR


  Teorema (Theorem 8.16 Aho Ulman vol 2)
  Para toda gramática G que es LR(k), k ≥ 0, hay una gramática G0 que
  es LR(1) tal que L(G0 ) = L(G).

  Teorema (Theorem 8.10 junto con 8.16 Aho Ullman vol 2)
  Los lenguajes libres de contexto reconocibles por autómatas de pila
  determinísticos coinciden con los lenguajes LR(1).
  Notar que una de las implicaciones resulta de que el algoritmo de parsing
  LR(1) se implementa en un autómata de pila determinístico.

  Teorema (Theorem 8.1 Aho Ulman vol 2)
  Toda gramatica LL(k) sin producciones inutiles es LR(k).



                                                                              35 / 37
~~~~

## Página 36

[Ver página en el PDF](teorica-APD.pdf#page=36)

~~~~text
Autómata de Pila Enriquecidos




   Autómatas con un contador.
   Son autómatas donde el alfabeto de pila tiene exactamente dos símbolos:
   Z0 y I. en cada transición pueden revisr si el contador es Z0 , o no, y
   pueden incrementar o decrementarlo.
   Los lenguajes reconocidos por auómatas contadores incluyen a todos los
   lenguajes regulares pero son un subconjunto propio de los lenguajes
   reconocidos por autótas de pila.




                                                                             36 / 37
~~~~

## Página 37

[Ver página en el PDF](teorica-APD.pdf#page=37)

~~~~text
Autómata de Pila Enriquecidos


   Los autómatas de pila de dos vías, tienen una pila, control finito y una
   cinta cuya cabeza puede moverse en ambas direcciones (Aho, Hopcroft,
   Ullman 1968, and Gray, Harrison, Ibarra 1967). Estos autómatas tiene
   menos poder computacional que una máquina de Turing.
   Los autómatas con dos o más pilas son equivalentes a una máquina de
   Turing (Aho Ullman Teoremas 8.13, 8.14 y 8.15 ).
   Los autómatas con tres contadores son equivalentes a una máquina de
   Turing (Aho Ullman Teoremas 8.13, 8.14 y 8.15 ).
   Los autómatas con dos contadores son equivalentes a una máquina de
   Turing (Aho Ullman Teoremas 8.13, 8.14 y 8.15 ).
   Los autómatas con una cola son equivalentes a autómatas con sos pilas,
   por lo tanto, equivalentes a una máquina de Turing (Bisbay 1959 ).



                                                                              37 / 37
~~~~
