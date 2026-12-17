# Autómatas de pila y gramáticas libres de contexto — transcripción

[PDF original](clase-AP-GLC.pdf) · [Resumen](clase-AP-GLC.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](clase-AP-GLC.pdf#page=1)

~~~~text
                      Lenguajes Formales

                            Clase Teórica
           Autómatas de pila y gramáticas libres de contexto



                     Segundo Cuatrimestre 2024




Bibliografía: Capítulos 6 y 7, Introduction to Automata Theory,
Languages and Computation, J. Hopcroft, R. Motwani, J. Ullman,
Second Edition, Addison Wesley, 2001.


                                 1 / 32
~~~~

## Página 2

[Ver página en el PDF](clase-AP-GLC.pdf#page=2)

~~~~text
Ejemplo
Autómata de pila que acepta L = {ωω R : α ∈ Σ∗ }:

                             M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩

 Q = {q0 , q1 , q2 , q3 },    Σ = {a, b},         Γ = {Z0 , A, B},   F = {q0 , q3 }



                              a, A|AA
                              b, A|BA
                              a, B|AB                   a, A|λ
                              b, B|BB                   b, B|λ


        q0                        q1                      q2                   q3
               a, Z0 |AZ0                 λ, A|A                 λ, Z0 |Z0
               b, Z0 |BZ0                 λ, B|B



                                         2 / 32
~~~~

## Página 3

[Ver página en el PDF](clase-AP-GLC.pdf#page=3)

~~~~text
Definición (Oettinger 1961, Schutzenberger 1963)
Un autómata de pila está definido por

                       M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩

donde:
 ▶ Q es el conjunto de estados
 ▶ Σ es el alfabeto de entrada
 ▶ Γ es el alfabeto de la pila
 ▶ q0 ∈ Q es el estado inicial
 ▶ Z0 ∈ Γ es la configuración inicial de la pila
 ▶ F ∈ Q es el conjunto de estados finales
 ▶ δ : Q × (Σ ∪ {λ}) × Γ → P (Q × Γ∗ ) es la función de transición:

               δ (q, x, Z) = {(p1 , γ1 ), (p2 , γ2 ), . . . , (pm , γm )}



                                      3 / 32
~~~~

## Página 4

[Ver página en el PDF](clase-AP-GLC.pdf#page=4)

~~~~text
La interpretación de δ(q, x, Z) = {(p1 , γ1 ), (p2 , γ2 ), . . . , (pn , γn )}, con
q, p1 , . . . , pn ∈ Q, x ∈ (Σ ∪ {λ}), Z ∈ Γ, y γi ∈ Γ∗ es la siguiente.
Cuando el estado del autómata es q, el símbolo que la cabeza lectora
está inspeccionando en ese momento es x, y en el tope de la pila nos
encontramos el símbolo Z, se realizan las siguientes acciones:

  1. Si x ∈ Σ, es decir no es la cadena vacía, la cabeza lectora avanza
     una posición para inspeccionar el siguiente símbolo.
  2. Se elimina el símbolo Z de la pila del autómata.
  3. Se selecciona un par (pi , γi ) entre los existentes en la definición de
     δ(q, x, Z).
  4. Se apila la cadena γi = c1 c2 . . . ck , con ci ∈ Γ en la pila del
     autómata, quedando el símbolo c1 en el tope de la pila.
  5. Se cambia el control del autómata al estado pi .



                                         4 / 32
~~~~

## Página 5

[Ver página en el PDF](clase-AP-GLC.pdf#page=5)

~~~~text
Ejemplo
Autómata de pila que acepta L = {an bn : n ≥ 1}:

                          M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩

    Q = {q0 , q1 , q2 , q3 },     Σ = {a, b},        Γ = {Z0 , I},   F = {q3 }



                                a, I|II                 b, I|λ


       q0                         q1                      q2                     q3
              a, Z0 |IZ0                    b, I|λ               λ, Z0 |Z0




                                          5 / 32
~~~~

## Página 6

[Ver página en el PDF](clase-AP-GLC.pdf#page=6)

~~~~text
Autómatas de pila determinísticos




   Definición
   Un autómata de pila M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩ es determinístico si para
   todo q ∈ Q, x ∈ Σ, Z ∈ Γ, se cumplen:
    1. #δ (q, x, Z) ≤ 1
    2. #δ (q, λ, Z) ≤ 1
    3. si #δ (q, λ, Z) = 1 entonces #δ (q, x, Z) = 0




                                       6 / 32
~~~~

## Página 7

[Ver página en el PDF](clase-AP-GLC.pdf#page=7)

~~~~text
Teorema
No es cierto que para cada autómata de pila no determinístico existe otro
determinístico que reconoce el mismo lenguaje.

Demostración. L = {ωω R } es aceptado por un AP, pero no es aceptado
por ningún AP determinístico
(ver Hopcroft, Motwani Ulman (2001), página 249).

Intuición: Tomando Σ = {0, 1}.

 ▶ Supongamos que el autómata ve n 0s; irá apilando algún símbolo
   para llevar la cuenta de los 0s.
 ▶ Si luego ve 110n , para validar la cantidad de 0s, debería desapilar los
   símbolos (y si la cadena termina acá, aceptar, tomando ω = 0n 1).
 ▶ Si después de esto vuelve a ver 0n 110n , debería aceptar (tomando
   ω = 0n 110n )...
 ▶ Pero si ve 0m 110m con m ̸= n, debería rechazar. Sin embargo, al
   estar la pila vacía, es imposible distinguir entre n y m.

                                   7 / 32
~~~~

## Página 8

[Ver página en el PDF](clase-AP-GLC.pdf#page=8)

~~~~text
Sea un autómata de pila M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩.

Definición (Configuración de un autómata de pila)
Es una tripla (q, ω, γ) ∈ Q × Σ∗ × Γ∗ donde:
 ▶ q ∈ Q es el estado actual,
 ▶ ω ∈ Σ∗ es la parte de la cadena de entrada que falta procesar,
 ▶ γ ∈ Γ∗ es el contenido de la pila.
La configuración inicial del autómata para la cadena ω0 es (q0 , ω0 , Z0 ).

Definición (Cambio de configuración ⊢)
Para todo x ∈ Σ, ω ∈ Σ∗ , Z ∈ Γ, γ, π ∈ Γ∗ , q, q ′ ∈ Q
 ▶ (q, xω, Zπ) ⊢ (q ′ , ω, γπ) si (q ′ , γ) ∈ δ (q, x, Z).
 ▶ (q, ω, Zπ) ⊢ (q ′ , ω, γπ) si (q ′ , γ) ∈ δ (q, λ, Z).




                                     8 / 32
~~~~

## Página 9

[Ver página en el PDF](clase-AP-GLC.pdf#page=9)

~~~~text
Definición (Lenguaje reconocido)
Sea un autómata de pila M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩.
El lenguaje reconocido por M por estado final es
                                                                
                                                     ∗
                      ∗                ∗
     L (M ) = ω ∈ Σ : ∃(p ∈ F, γ ∈ Γ ) (q0 , ω, Z0 ) ⊢ (p, λ, γ)

El lenguaje reconocido por M por pila vacía es
                                                            
                                                  ∗
        Lλ (M ) = ω ∈ Σ∗ : ∃(p ∈ Q) (q0 , ω, Z0 ) ⊢ (p, λ, λ)




                                    9 / 32
~~~~

## Página 10

[Ver página en el PDF](clase-AP-GLC.pdf#page=10)

~~~~text
Ejemplo
Sea un AP M = ⟨Q, Σ, Γ, δ, q0 , Z0 , ∅⟩, donde Q = {q0 , q1 , q2 },
Σ = {a, b}, Γ = {Z0 , I}, y δ está dada por el siguiente dibujo:


                                      a, I|II              b, I|λ


                  q0                     q1                  q2
                          a, Z0 |I               b, I|λ



Notar que δ(q0 , a, Z0 ) = {(q1 , I)}, por lo tanto en la transición de q0 a
q1 el símbolo Z0 fue removido de la pila.
El lenguaje reconocido por M por pila vacía es

                         Lλ (M ) = {an bn : n ≥ 1}


                                     10 / 32
~~~~

## Página 11

[Ver página en el PDF](clase-AP-GLC.pdf#page=11)

~~~~text
Ejemplo
El siguiente autómata de pila M es determinístico

                     a, Z0 |A
                     b, Z0 |B
                    a, A|AA
                    b, A|BA
                    a, B|AB                     a, A|λ
                    b, B|BB                     b, B|λ


                       q0                           q1
                                  #, Z0 |λ
                                  #, A|A
                                  #, B|B

                                                ∗
                 Lλ (M ) = ω#ω R : ω ∈ (Σ \ {#})
                          



                                 11 / 32
~~~~

## Página 12

[Ver página en el PDF](clase-AP-GLC.pdf#page=12)

~~~~text
Teorema
Para cada AP M existe un AP M ′ tal que

                        L (M ) = Lλ (M ′ ) .




                               12 / 32
~~~~

## Página 13

[Ver página en el PDF](clase-AP-GLC.pdf#page=13)

~~~~text
Demostración. Sea AP M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩. Definimos

              M ′ = ⟨Q ∪ {qλ , q0′ } , Σ, Γ ∪ {X0 } , δ ′ , q0′ , X0 , ∅⟩




 1. δ ′ (q0′ , λ, X0 ) = {(q0 , Z0 X0 )}
    (M ′ entra al estado inicial de M con Z0 X0 en la pila, así evita pila vacía).
 2. ∀(q ∈ Q, x ∈ Σ ∪ {λ} , Z ∈ Γ),            δ ′ (q, x, Z) = δ (q, x, Z).
    (M ′ simula M ).
 3. ∀(q ∈ F, Z ∈ Γ ∪ {X0 }),       (qλ , λ) ∈ δ ′ (q, λ, Z)
 4. ∀(Z ∈ Γ ∪ {X0 }), (qλ , λ) ∈ δ ′ (qλ , λ, Z).
    (Si M entra en un estado final, M ′ debe ir a vaciar la pila).
                                           13 / 32
~~~~

## Página 14

[Ver página en el PDF](clase-AP-GLC.pdf#page=14)

~~~~text
Veamos que L (M ) ⊆ Lλ (M ′ ).
                                            ∗
Si ω ∈ L (M ) entonces (q0 , ω, Z0 ) ⊢ (q, λ, γ), con q ∈ F , γ ∈ Γ∗ .
                                        M

Por definición de δ , δ (q0′ , λ, X0 ) = {(q0 , Z0 X0 )}, entonces
                    ′   ′


                        (q0′ , ω, X0 ) ⊢′ (q0 , ω, Z0 X0 ) .
                                        M


Por definición de δ ′ , ∀(q ∈ Q, x ∈ Σ ∪ {λ} , Z ∈ Γ), δ ′ (q, x, Z) = δ (q, x, Z),
                                                ∗
                             (q0 , ω, Z0 ) ⊢′ (q, λ, γ) .
                                            M

                                                    ∗
Entonces (q0′ , ω, X0 ) ⊢′ (q0 , ω, Z0 X0 ) ⊢′ (q, λ, γX0 ).
                        M                           M
                    ′
Por definición de δ , ∀(q ∈ F, Z ∈ Γ ∪ {X0 }),
             (qλ , λ) ∈ δ ′ (q, λ, Z)    y          (qλ , λ) ∈ δ ′ (qλ , λ, Z) .

                         ∗                                                     ∗
Entonces (q, λ, γX0 ) ⊢′ (qλ , λ, λ). Por lo tanto, (q0′ , ω, X0 ) ⊢′ (qλ , λ, λ).
                        M                                                     M
                                                                    ′
Concluimos que, si ω ∈ L (M ) entonces ω ∈ Lλ (M ).
                                        14 / 32
~~~~

## Página 15

[Ver página en el PDF](clase-AP-GLC.pdf#page=15)

~~~~text
Veamos que Lλ (M ′ ) ⊆ L (M ).
Si ω ∈ Lλ (M ′ ), entonces existe la secuencia
                                             ∗              ∗
        (q0′ , ω, X0 ) ⊢′ (q0 , ω, Z0 X0 ) ⊢′ (q, λ, γX0 ) ⊢′ (qλ , λ, λ) ,
                       M                   M               M
                          |               {z            }
                                         A


Pero la transición en A implica
                                         ∗
                            (q0 , ω, Z0 ) ⊢ (q, λ, γ) .
                                         M


Por lo tanto, si ω ∈ Lλ (M ′ ) entonces ω ∈ L (M ).




                                      15 / 32
~~~~

## Página 16

[Ver página en el PDF](clase-AP-GLC.pdf#page=16)

~~~~text
Teorema (Chomsky 1962, Evey 1963)
Para cada AP M ′ = ⟨Q′ , Σ, Γ′ , δ ′ , q0′ , X0 , ∅⟩ existe un AP
M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩ tal que

                              L (M ) = Lλ (M ′ ) .




                                      16 / 32
~~~~

## Página 17

[Ver página en el PDF](clase-AP-GLC.pdf#page=17)

~~~~text
Demostración. Sea AP M ′ = ⟨Q′ , Σ, Γ′ , δ ′ , q0′ , X0 , ∅⟩.
Definimos M = ⟨Q′ ∪ {q0 , qf } , Σ, Γ′ ∪ {Z0 } , δ, q0 , Z0 , {qf }⟩ donde




 ▶ δ (q0 , λ, Z0 ) = {(q0′ , X0 Z0 )},
   así desde un principio M simula M ′ , con X0 Z0 en la pila.
 ▶ ∀(q ∈ Q′ , x ∈ Σ ∪ {λ} , Z ∈ Γ′ ), δ (q, x, Z) = δ ′ (q, x, Z)
   así M simula M ′ .
 ▶ ∀(q ∈ Q′ ), (qf , λ) ∈ δ (q, λ, Z0 )
   así cuando se vacía la pila simulada de M ′ , M salta al estado final qf .
                                     17 / 32
~~~~

## Página 18

[Ver página en el PDF](clase-AP-GLC.pdf#page=18)

~~~~text
Nos queda por argumentar que ω ∈ Lλ (M ′ ) si y solo si ω ∈ L (M ).
                                                    ∗
 ▶ Si ω ∈ Lλ (M ′ ) entonces (q0′ , ω, X0 ) ⊢ (q, λ, λ).
                                                    M′
    La definición de M asegura
                                                ∗            ∗
            (q0 , ω, Z0 ) ⊢ (q0′ , ω, X0 Z0 ) ⊢ (q, λ, Z0 ) ⊢ (qf , λ, λ) ,
                         M                      M           M

    y por lo tanto ω ∈ L (M ).

 ▶ Si ω ∈ L (M ) entonces
                                                ∗           ∗
            (q0 , ω, Z0 ) ⊢ (q0′ , ω, X0 Z0 ) ⊢ (q, λ, Z0 ) ⊢ (qf , λ, λ) ,
                         M                      M           M

    pero por definición de M ,
                          ∗                                         ∗
         (q0′ , ω, X0 Z0 ) ⊢ (q, λ, Z0 ) si y solo si (q0′ , ω, X0 ) ⊢′ (q, λ, λ).
                         M                                         M
                                ∗
    Concluimos (q0′ , ω, X0 ) ⊢′ (q, λ, λ), y por lo tanto ω ∈ Lλ (M ′ ).
                               M



                                      18 / 32
~~~~

## Página 19

[Ver página en el PDF](clase-AP-GLC.pdf#page=19)

~~~~text
Ejercicios

     1. Indicar verdadeo o falso y justificar: Si M = ⟨Q, Σ, Γ, δ, q0 , Z0 , ∅⟩ es un
        autómata de pila entonces cada palabra ω ∈ Lλ (M ) es reconocida por M
        en a lo sumo |ω| ∗ #Q ∗ #Γ transiciones; es decir, existe
                                                                    n
        n ≤ |ω| ∗ #Q ∗ #Γ, existe p ∈ Q, tal que (q0 , ω, Z0 ) ⊢ (p, λ, λ).
                                                                    M

     2. Dado un autómata finito M = ⟨Q, Σ, δ, q0 , F ⟩ dar un autómata de pila
        M ′ = ⟨Q′ , Σ, Γ′ , δ ′ , q0′ , Z0′ , ∅⟩ tal que L(M ) = Lλ (M ′ )
     3. Consideremos la demostración del Teorema que afirma que para cada
        autómata M = ⟨Q, Σ, Γ, δ, q0 , Z0 , F ⟩ existe M ′ tal que
        L (M ) = Lλ (M ′ ). ¿Si M es determinístico, el autómata M ′ construido
        en la demostración también lo es?
     4. Consideremos la demostración del Teorema que afirma que dado
        M ′ = ⟨Q′ , Σ, Γ′ , δ ′ , q0′ , X0 , ∅⟩ existe M tal que Lλ (M ′ ) = L (M ). ¿Si
        M ′ es determinístico, el autómata M construido en la demostración
        también lo es?


                                            19 / 32
~~~~

## Página 20

[Ver página en el PDF](clase-AP-GLC.pdf#page=20)

~~~~text
Gramáticas libres de contexto

   Recordemos la definición.
   Definición
   Una gramática G = ⟨VN , VT , P, S⟩ es libre de contexto si las
   producciones en P son de la forma
                                                            ∗
                  A → α, con A ∈ VN y α ∈ (VN ∪ VT ) .


   Demostraremos que para cada gramática libre de contexto G hay un
   autómata de pila M que acepta el lenguaje generado por dicha gramática
   y viceversa.
   Dada una gramática libre de contexto G, se puede reconocer si una
   palabra pertenece a L(G) en tiempo del orden cúbico de la longitud de la
   palabra. En casos especiales (determinismo), se puede reconocer en
   tiempo lineal. Lo veremos próximamente.

                                     20 / 32
~~~~

## Página 21

[Ver página en el PDF](clase-AP-GLC.pdf#page=21)

~~~~text
Lenguaje generado por una gramática
   Definición (Derivación ⇒)
   Sea G = (VN , VT , P, S) una gramática.
                                ∗
   Si α, β, γ1 , γ2 ∈ (VN ∪ VT ) y α → β ∈ P entonces

                               γ1 αγ2 ⇒ γ1 βγ2
                                                     ∗        ∗
   La relación ⇒ es un subconjunto de (VN ∪ VT ) × (VN ∪ VT ) y significa
   derivar en un solo paso.
                 +    ∗
   Las relaciones ⇒ y ⇒ son la clausura transitiva y reflexo-transitiva
   respectivamente (uno o más pasos de derivación, y cero o más pasos).
                          ∗
   Si α ∈ (VN ∪ VT )∗ y S ⇒ α decimos que α es una forma sentencial de G.
   Definición (Lenguaje generado por una gramática G)
   Dada una gramática G = (VN , VT , P, S),
                                                 +
                          L(G) = {ω ∈ VT∗ : S ⇒ ω}

                                    21 / 32
~~~~

## Página 22

[Ver página en el PDF](clase-AP-GLC.pdf#page=22)

~~~~text
Ejemplo
   Sea G = ⟨VN , VT , P, S⟩ la gramática libre de contexto tal que
   VN = {E}, VT = {+, ∗, id, (, )}, S = E y P tiene

                        E → E + E | E ∗ E | (E) | id

   En cada paso de la derivación debemos elegir qué símbolo no terminal
   reescribiremos y luego debemos elegir una producción que tenga ese
   símbolo del lado izquierdo.

   Si elegimos el no terminal más a la izquierda,
      ∗
   E ⇒ (id), porque E ⇒ (E) ⇒ (id)
      ∗
   E ⇒ (id + id), porque E ⇒ (E) ⇒ (E + E) ⇒ (id + E) ⇒ (id + id).

   Si elegimos el no terminal más a la derecha,
   E ⇒ (E) ⇒ (E + E) ⇒ (E + id) ⇒ (id + id).
                                     22 / 32
~~~~

## Página 23

[Ver página en el PDF](clase-AP-GLC.pdf#page=23)

~~~~text
Un autómata de pila para esta gramática libre de contexto

   Ejemplo
   Sea G = ⟨VN , VT , P, S⟩ la gramática libre de contexto tal que VN = {E},
   VT = {+, ∗, id, (, )}, S = E y P tiene E → E + E | E ∗ E | (E) | id
   Sea M = ⟨{q0 }, VT , VN ∪ VT , δ, q0 , S, ∅⟩.

                     λ, E | E + E;     λ, E | E ∗ E;       λ, E | (E);      λ, E | id
            q0
                     +, + | λ;   ∗, ∗ | λ;   id, id | λ;    (, ( | λ;    ), ) | λ

   Si en el tope de la pila hay un símbolo no terminal, el autómata M lo
   reemplazará en la pila por el lado derecho de alguna producción.
   Si en el tope de la pila hay un símbolo terminal el autómata M constatará
   que es igual al próximo símbolo en la cadena de entrada y lo desapilará.
   Este autómata acepta L(G) por pila vacía.

                                        23 / 32
~~~~

## Página 24

[Ver página en el PDF](clase-AP-GLC.pdf#page=24)

~~~~text
Teorema (Chomsky 1962, Evey 1963)
Para cada gramática G libre de contexto existe un autómata de pila M
tal que
                           L (G) = Lλ (M ) .


Demostración del Teorema. Sea GLC G = ⟨VN , VT , P, S⟩. Definimos el
AP
                M = ⟨{q} , VT , VN ∪ VT , δ, q, S, ∅⟩

                                                            ∗
donde δ : Q × (VT ∪ {λ}) × (VN ∪ VT ) → P Q × (VN ∪ VT )         es tal que

 ▶ si (A → α) ∈ P , entonces (q, α) ∈ δ (q, λ, A).
 ▶ ∀(x ∈ VT ), δ (q, x, x) = {(q, λ)}.

Queremos ver que

                   +                         ∗
               S ⇒ ω si y solo si (q, ω, S) ⊢ (q, λ, λ) .
                                             M



                                  24 / 32
~~~~

## Página 25

[Ver página en el PDF](clase-AP-GLC.pdf#page=25)

~~~~text
Lema
                             ∗                                  ∗
∀(A ∈ VN , ω ∈ VT∗ ), A ⇒ ω si y solo si (q, ω, A) ⊢ (q, λ, λ).
                                                               M

Demostración. Por inducción en m, la cantidad de pasos de la derivación.
                                1
  ▶ Caso base, m = 1. Tenemos A ⇒ ω para ω = x1 . . . xk , con k ≥ 0, si y
                                                                    k
     solo si (q, x1 . . . xk , A) ⊢ (q, x1 . . . xk , x1 . . . xk ) ⊢ (q, λ, λ).
                                 M                                  M
  ▶ Caso inductivo, m > 1.
                                     j                                      ∗
     HI: Para todo j < m, A ⇒ ω si y solo si (q, ω, A) ⊢ (q, λ, λ).
                                                                            M
                                            m
     Por definición de derivación, A ⇒ ω si y solo si A → X1 . . . Xk está en P
                             m
     tal que para cada i, Xi ⇒i ωi , para algún mi < m y ω1 . . . ωk = ω.
     Por def. de M , (A → X1 . . . Xk ) ∈ P sii (q, ω, A) ⊢ (q, ω, X1 . . . Xk ).
                                                                        M
                                                                                ∗
     Si Xi ∈ VN , entonces por hipótesis inductiva, (q, ωi , Xi ) ⊢ (q, λ, λ).
                                                                                M
     Si Xi ∈ VT , entonces ωi = Xi y por def. de M , (q, ωi , Xi ) ⊢ (q, λ, λ).
                                                                                    M
     Por lo tanto,
                                                      ∗                                 ∗
     (q, ω, A) ⊢ (q, ω1 . . . ωk , X1 . . . Xk ) ⊢ (q, ω2 . . . ωk , X2 . . . Xk ) ⊢ . . .
                 M                                    M                                 M
                 ∗                   ∗
                 ⊢ (q, ωk , Xk ) ⊢ (q, λ, λ) .
                 M                  M
                                            25 / 32
~~~~

## Página 26

[Ver página en el PDF](clase-AP-GLC.pdf#page=26)

~~~~text
Continuación demostración del Teorema.
El Lema dice que para cualquier A en VN , ω ∈ VT∗

                  ∗                              ∗
               A⇒ω      si y solo si   (q, ω, A) ⊢ (q, λ, λ) .
                                                 M


Luego, para cualquier ω ∈ VT∗ ,

                  +                              +
               S⇒ω      si y solo si   (q, ω, S) ⊢ (q, λ, λ) .
                                                 M

por lo tanto L (G) = Lλ (M ).




                                   26 / 32
~~~~

## Página 27

[Ver página en el PDF](clase-AP-GLC.pdf#page=27)

~~~~text
Teorema (Chomsky 1962, Evey 1963)
Si M es un autómata de pila, entonces Lλ (M ) es libre de contexto.

Demostración del Teorema. Dado AP M = (Q, Σ, Γ, δ, q0 , Z0 , ∅) definimos
G = ⟨VN , VT , P, S⟩ donde S es un símbolo nuevo,
VN = {[q, Z, p] : q ∈ Q, Z ∈ Γ, p ∈ Q} ∪ {S}, VT = Σ y P :

  ▶ S → [q0 , Z0 , q] en P , para cada q en Q.
  ▶ [q, Z, q1 ] → x en P si y solo si (q1 , λ) ∈ δ(q, x, Z).
  ▶ [q, Z, q1 ] → λ en P si y solo si (q1 , λ) ∈ δ(q, λ, Z).
  ▶ Para cada q, q1 , q2 , . . . , qm+1 ∈ Q, x ∈ Σ y Z, Y1 , . . . , Ym ∈ Γ,
       ▶ [q, Z, qm+1 ] → x[q1 , Y1 , q2 ] . . . [qm , Ym , qm+1 ] en P si y solo si
         (q1 , Y1 . . . Ym ) ∈ δ(q, x, Z).
       ▶ [q, Z, qm+1 ] → [q1 , Y1 , q2 ] . . . [qm , Ym , qm+1 ] en P si y solo si
           (q1 , Y1 . . . Ym ) ∈ δ(q, λ, Z).

(G es tal que su derivación más a la izquierda es una simulación de M ).


                                           27 / 32
~~~~

## Página 28

[Ver página en el PDF](clase-AP-GLC.pdf#page=28)

~~~~text
Lema
Para todo q ∈ Q, Z ∈ Γ, p ∈ Q,
                     ∗                                     ∗
           (q, ω, Z) ⊢ (p, λ, λ)   si y solo si   [q, Z, p] ⇒ ω.
                    M                                     G




                                   28 / 32
~~~~

## Página 29

[Ver página en el PDF](clase-AP-GLC.pdf#page=29)

~~~~text
Demostración del Lema.
Veamos primero de autómata M a gramática G.
Veamos por inducción que para todo i ≥ 1,
                             i                                   ∗
            Si (q, ω, Z) ⊢ (p, λ, λ)           entonces [q, Z, p] ⇒ ω.
                            M                                    G

Escribimos x para denotar un símbolo de Σ o λ.
                                           1
 ▶ Caso i = 1. Tenemos (q, x, Z) ⊢ (p, λ, λ). Entonces,
                                           M
    (p, λ) ∈ δ(q, x, Z).
    Y por definición de G, [q, Z, p] → x. Por lo tanto, [q, Z, p] ⇒ x.
                                                                         G
                                                                     i
 ▶ Caso i > 1. Tenemos ω = xω ′ con ω ′ ∈ Σ∗ , (q, ω, Z) ⊢ (p, λ, λ)
                                                                     M
    Existen Y1 , .., Yn en Γ tales que
                                               i−1
    (q, xω ′ , Z) ⊢ (q1 , ω ′ , Y1 , . . . , Yn ) ⊢ (p, λ, λ).
                  M                            M
    Necesariamente ω ′ se descompone como ω ′ = ω1′ . . . ωn′ , tales que
    para 1 ≤ j ≤ n, ω1 . . . ωj hacen que Yj quede en el tope de pila.
                                         29 / 32
~~~~

## Página 30

[Ver página en el PDF](clase-AP-GLC.pdf#page=30)

~~~~text
Existen q2 , . . . , qn+1 tales que, para 1 ≤ j ≤ n,
                        ki
ki < i,   (qj , ωj′ , Yj ) ⊢ (qj+1 , λ, λ).
                        M
Por hipótesis inductiva, para cada 1 ≤ j ≤ n,
                       ki                                                   ∗
       si (qj , ωj′ , Yj ) ⊢ (qj+1 , λ, λ) entonces [qj , Yj , qj+1 ] ⇒ ωj′ .
                       M                                                    G

Pero en G tenemos la producción
                [q, Z, qn+1 ] → x[q1 , Y1 , q2 ] . . . [qn , Yn , qn+1 ].
                                                   ∗
Usando que para cada j, [qj , Yj , qj+1 ] ⇒ ωj′ , obtenemos
                                               G
                                    ∗
                    [q, Z, qn+1 ] ⇒ xω1′ . . . ωn′ = xω ′ = ω.
                                         30 / 32
~~~~

## Página 31

[Ver página en el PDF](clase-AP-GLC.pdf#page=31)

~~~~text
Veamos ahora de gramática G a autómata M .
Veamos por inducción sobre i que para todo i ≥ 1,
                               i                                 ∗
               Si [q, Z, p] ⇒ ω entonces (q, ω, Z) ⊢ (p, λ, λ) .
                               G                                M

Escribimos x para denotar un símbolo de Σ o λ.
                            1
 ▶ Para i = 1. Si [q, Z, p] ⇒ x, entonces [q, Z, p] → x es producción de G y
                                   G
    por definición de M , (p, λ) ∈ δ(q, x, Z).
                            i                                                           i−1
 ▶ Para i > 1. Si [q, Z, p] ⇒ ω,           [q, Z, p] ⇒ x[q1 , Y1 , q2 ] . . . [qn , Yn , p] ⇒ ω.
                                   G                  G                                  G
    Descomponemos ω como ω = xω1 . . . ωn tal que para cada 1 ≤ j ≤ n,
                                                                        k
    cada derivación toma menos de i pasos: [qj , Yj , qj+1 ] ⇒i ωj , con ki < i.
                                                                         G
                                                                             ∗
    Por hipótesis inductiva, para cada 1 ≤ j ≤ n, (qj , ωj , Yj ) ⊢ (qj+1 , λ, λ).
                                                                             M
                                              ∗
    Entonces (qj , ωj , Yj Yj+1 . . . Yn ) ⊢ (qj+1 , λ, Yj+1 . . . Yn ).
                                              M
    Partimos de [q, Z, p] ⇒ x[q1 , Y1 , q2 ] . . . [qn , Yn , p].
                               G
    Por definicion de M , (q, x, Z) ⊢ (q1 , λ, Y1 . . . Yn ).
                                          M
    Llamando p al qn+1 , obtenemos
                                                            ∗
    (q, xy1 . . . yn , Z) ⊢ (q1 , y1 . . . yn , Y1 . . . Yn ) ⊢ (p, λ, λ).
                         M                                 M
                                            31 / 32
~~~~

## Página 32

[Ver página en el PDF](clase-AP-GLC.pdf#page=32)

~~~~text
Continuación demostración del Teorema.
Por el Lema, para todo q ∈ Q, Z ∈ Γ, p ∈ Q,
                         ∗                                                ∗
             (q, ω, Z) ⊢ (p, λ, λ)          si y solo si       [q, Z, p] ⇒ ω.
                         M                                               G


Tomando q = q0 y Z = Z0 ,
                     ∗                                                   ∗
        (q0 , ω, Z0 ) ⊢ (p, λ, λ)       si y solo si         [q0 , Z0 , p] ⇒ ω.
                    M                                                    G


Por la definición de G, S → [q0 , Z0 , p] está en P , entonces,
                             ∗                                      ∗
            (q0 , ω, Z0 ) ⊢ (p, λ, λ)         si y solo si       S ⇒ ω.
                             M                                      G


O, lo que es lo mismo

                ω ∈ Lλ (M )          si y solo si          ω ∈ L (G) .


                                        32 / 32
~~~~
