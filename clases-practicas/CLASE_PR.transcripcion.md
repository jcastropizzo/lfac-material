# Funciones primitivas recursivas — clase práctica — transcripción

[PDF original](CLASE_PR.pdf) · [Resumen](CLASE_PR.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](CLASE_PR.pdf#page=1)

~~~~text
Lenguajes Formales, Autómatas y
        Computabilidad
     Funciones primitivas recursivas


               Sabrina Silvero

         Departamento de Computación,
    Facultad de Ciencias Exactas y Naturales,
          Universidad de Buenos Aires


        Segundo cuatrimestre 2024
~~~~

## Página 2

[Ver página en el PDF](CLASE_PR.pdf#page=2)

~~~~text
Empecemos por el principio

   Una manera de formalizar la idea de función calculable de manera
   efectiva1 :
     • Empezar por funciones muy simples, efectivas intuitivamente
     • Si mezclamos de alguna manera efectiva dos o más funciones que
       ya eran efectivas, entonces obtenemos una función calculable de
       manera efectiva




     1 Llamaremos función efectiva cuando podamos programarla en una

   computadora.
~~~~

## Página 3

[Ver página en el PDF](CLASE_PR.pdf#page=3)

~~~~text
Empecemos por el principio

   Una manera de formalizar la idea de función calculable de manera
   efectiva1 :
     • Empezar por funciones muy simples, efectivas intuitivamente
     • Si mezclamos de alguna manera efectiva dos o más funciones que
       ya eran efectivas, entonces obtenemos una función calculable de
       manera efectiva

   Funciones iniciales
     • n(x) = 0
     • s(x) = x + 1
     • proyecciones: uni (x1 , . . . , xn ) = xi para i ∈ {1, ..., n}
   Hay infinitas funciones uni . Por lo tanto, hay infinitas funciones
   iniciales.


     1 Llamaremos función efectiva cuando podamos programarla en una

   computadora.
~~~~

## Página 4

[Ver página en el PDF](CLASE_PR.pdf#page=4)

~~~~text
Composición




   Definición

   Sea f : Nk → N y g1 , ..., gk : Nn → N. Sea h : Nn → N se obtiene a
   partir de f y g1 , ..., gk por composición si:
          h(x1 , ..., xn ) = f (g1 (x1 , ..., xn ), ..., gk (x1 , ..., xn ))
~~~~

## Página 5

[Ver página en el PDF](CLASE_PR.pdf#page=5)

~~~~text
A aplicar los conceptos aprendidos nomas :)
~~~~

## Página 6

[Ver página en el PDF](CLASE_PR.pdf#page=6)

~~~~text
Ejercicio 1


   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:

   a. uno : N → N, uno(x) = 1
~~~~

## Página 7

[Ver página en el PDF](CLASE_PR.pdf#page=7)

~~~~text
Ejercicio 1


   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:

   a. uno : N → N, uno(x) = 1

   Tomando en el esquema de composición:
     • k=n=1
     • f=s
     • g1 = n
   tenemos que
                          uno(x) = 1 = s(n(x))
   para todo x ∈ N.
~~~~

## Página 8

[Ver página en el PDF](CLASE_PR.pdf#page=8)

~~~~text
Ejercicio 1




   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:

   b. id : N → N, id(x) = x
~~~~

## Página 9

[Ver página en el PDF](CLASE_PR.pdf#page=9)

~~~~text
Ejercicio 1




   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:

   b. id : N → N, id(x) = x

   id es simplemente la proyección de una componente, es decir,

                            id(x) = x = u11 (x)
   x ∈ N.
~~~~

## Página 10

[Ver página en el PDF](CLASE_PR.pdf#page=10)

~~~~text
Ejercicio 1

   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:
~~~~

## Página 11

[Ver página en el PDF](CLASE_PR.pdf#page=11)

~~~~text
Ejercicio 1

   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:

   c. f1 ∶N2 → N, f1 (x, y) = f(y,x) donde f : N2 → N se puede obtener a
   partir de funciones inciales.
~~~~

## Página 12

[Ver página en el PDF](CLASE_PR.pdf#page=12)

~~~~text
Ejercicio 1

   Determinar si cada una de las siguientes funciones se pueden obtener
   por composición a partir de funciones iniciales:

   c. f1 ∶N2 → N, f1 (x, y) = f(y,x) donde f : N2 → N se puede obtener a
   partir de funciones inciales.

   Tomando en el esquema de composición:
     • k=n=2
     • g1 = u22
     • g2 = u21
   tenemos que,
                    f1 (x, y) = f (y, x) = f (g1 (x, y), g2 (x, y))
   ∀(x, y) ∈ N2 .
~~~~

## Página 13

[Ver página en el PDF](CLASE_PR.pdf#page=13)

~~~~text
Recursión primitiva



   Definición

   h : Nn+1 → N se obtiene a partir de g : Nn+2 → N y f : Nn → N por
   recursión primitiva si:
                 h(x1 , ..., xn , 0) = f (x1 , ..., xn )

         h(x1 , ..., xn ,t + 1) = g(h(x1 , ..., xn ,t), x1 , ..., xn ,t)


   Nota: En este contexto vamos a considerar que una función 0-aria es
   una constante.
~~~~

## Página 14

[Ver página en el PDF](CLASE_PR.pdf#page=14)

~~~~text
Funciones p.r.




   Una función es primitiva recursiva (p.r.) si se puede obtener a partir
   de las funciones iniciales por un número finito de aplicaciones de
   composición y recursión primitiva.
~~~~

## Página 15

[Ver página en el PDF](CLASE_PR.pdf#page=15)

~~~~text
Ejercicio 2


   ¿Cómo se comportan las siguientes funciones definidas por recursión
   primitiva a partir de f y g?

   a.
        • f=n=0
        • g = u22
        • h : N → N queda dada por:
                                h(0) = f = 0
                    h(t + 1) = g(h(t), t) = u22 (h(t), t) = t
~~~~

## Página 16

[Ver página en el PDF](CLASE_PR.pdf#page=16)

~~~~text
Ejercicio 2


   ¿Cómo se comportan las siguientes funciones definidas por recursión
   primitiva a partir de f y g?

   a.
        • f=n=0
        • g = u22
        • h : N → N queda dada por:
                                h(0) = f = 0
                    h(t + 1) = g(h(t), t) = u22 (h(t), t) = t
   Como el predecesor de naturales:
                                 h(x) = x - 1
~~~~

## Página 17

[Ver página en el PDF](CLASE_PR.pdf#page=17)

~~~~text
Ejercicio 2
   ¿Cómo se comportan las siguientes funciones definidas por recursión
   primitiva a partir de f y g?

   b.
        • n=1
        • f=s
        • g(x,y,z) = x + z
        • h : N2 → N queda dada por:
                             h(x1 , 0) = f (x1 ) = s(x1 )
                  h(x1 , t + 1) = g(h(x1 , t), x1 , t) = h(x1 , t) + t
~~~~

## Página 18

[Ver página en el PDF](CLASE_PR.pdf#page=18)

~~~~text
Ejercicio 2
   ¿Cómo se comportan las siguientes funciones definidas por recursión
   primitiva a partir de f y g?

   b.
        • n=1
        • f=s
        • g(x,y,z) = x + z
        • h : N2 → N queda dada por:
                             h(x1 , 0) = f (x1 ) = s(x1 )
                  h(x1 , t + 1) = g(h(x1 , t), x1 , t) = h(x1 , t) + t
   Notar que para todo x, y ∈ N


                                                  y
                             h(x, y) = (x + 1) + ∑(i − 1)
                                                 i=1
~~~~

## Página 19

[Ver página en el PDF](CLASE_PR.pdf#page=19)

~~~~text
Predicados primitivos recursivos


   Los predicados p.r. son simplemente funciones que toman valores
   entre 0 y 1.
     • 1 se interpreta como verdadero
     • 0 se interpreta como falso
~~~~

## Página 20

[Ver página en el PDF](CLASE_PR.pdf#page=20)

~~~~text
Predicados primitivos recursivos


   Los predicados p.r. son simplemente funciones que toman valores
   entre 0 y 1.
     • 1 se interpreta como verdadero
     • 0 se interpreta como falso

   Por ejemplo, el predicado x ≤ y es p.r. porque se puede definir como:
                                    α(x − y)
   Con α:
~~~~

## Página 21

[Ver página en el PDF](CLASE_PR.pdf#page=21)

~~~~text
Predicados primitivos recursivos



   Si p y q son predicados p.r. entonces ¬ p, p ∧ q y p ∨ q también son
                     predicados p.r.


   Demostración
~~~~

## Página 22

[Ver página en el PDF](CLASE_PR.pdf#page=22)

~~~~text
Definición por casos(2)



   Sean h, g : Nn → N funciones p.r. y sea p : Nn → {0, 1} un predicado
   p.r. La función:




   es p.r.

   Demostración
    f (x1 , ..., xn ) = g(x1 , ..., xn )p(x1 , ..., xn ) + h(x1 , ..., xn )¬(p(x1 , ..., xn ))
~~~~

## Página 23

[Ver página en el PDF](CLASE_PR.pdf#page=23)

~~~~text
¿Nos tomamos un break?
~~~~

## Página 24

[Ver página en el PDF](CLASE_PR.pdf#page=24)

~~~~text
Codificación de pares



   Definimos la función primitiva recursiva


                    ⟨x, y⟩ = 2x (2y + 1) − 1


   Proposición
   Hay una única solución (x, y) a la ecuación ⟨x, y⟩ = z.

   Demostración
     • x es el máximo número tal que 2x ∣(z + 1)
     • y = ((z + 1)/2x − 1)/2
~~~~

## Página 25

[Ver página en el PDF](CLASE_PR.pdf#page=25)

~~~~text
Observadores de pares


   Los observadores del par ⟨x, y⟩ = z son:
     • l(z) = x
     • r(z) = y

   Proposición
   Los observadores de pares son primitivas recursivas.

   Ejemplo:
     • ⟨2, 5⟩ = 22 (2.5 + 1) − 1 = 43
     • l(43) = 2
     • r(43) = 5
~~~~

## Página 26

[Ver página en el PDF](CLASE_PR.pdf#page=26)

~~~~text
Ejercicio 3




   Mostrar que la siguiente función es primitiva recursiva:
                                   f ib(0) = 0
                                   f ib(1) = 1
                       f ib(n + 2) = f ib(n + 1) + f ib(n)
~~~~

## Página 27

[Ver página en el PDF](CLASE_PR.pdf#page=27)

~~~~text
Ejercicio 3




   Mostrar que la siguiente función es primitiva recursiva:
                                   f ib(0) = 0
                                   f ib(1) = 1
                       f ib(n + 2) = f ib(n + 1) + f ib(n)
~~~~

## Página 28

[Ver página en el PDF](CLASE_PR.pdf#page=28)

~~~~text
Ejercicio 3




   Pistas:
     • Si sólo podemos acceder al ”valor anterior”, necesitarı́amos
        guardar en el ”valor anterior”, toda la información necesaria para
        generar el valor actual.
~~~~

## Página 29

[Ver página en el PDF](CLASE_PR.pdf#page=29)

~~~~text
Ejercicio 3




   Pistas:
     • Si sólo podemos acceder al ”valor anterior”, necesitarı́amos
        guardar en el ”valor anterior”, toda la información necesaria para
        generar el valor actual.
     • ¿Cómo podemos ”codificar” varios valores en uno sólo?
~~~~

## Página 30

[Ver página en el PDF](CLASE_PR.pdf#page=30)

~~~~text
Ejercicio 3




   Pistas:
     • Si sólo podemos acceder al ”valor anterior”, necesitarı́amos
        guardar en el ”valor anterior”, toda la información necesaria para
        generar el valor actual.
     • ¿Cómo podemos ”codificar” varios valores en uno sólo?
     • Quizás con una función auxiliar que guarde la información
       necesaria
~~~~

## Página 31

[Ver página en el PDF](CLASE_PR.pdf#page=31)

~~~~text
Ejercicio 3




   Solución:
     • Armar una auxiliar f ib′ que ”codifique” la información necesaria
       (los 2 pasos anteriores)
     • Probar que f ib′ es p.r.
     • Reescribir f ib como composición de funciones pr (usando f ib′ )
     • Probar que f ib es p.r.
~~~~

## Página 32

[Ver página en el PDF](CLASE_PR.pdf#page=32)

~~~~text
Ejercicio 3



   Sea f ib′ :
                      f ib′ (n) = ⟨f ib(n), f ib(n + 1)⟩

   Osea nos guardamos toda la información que necesitamos.
~~~~

## Página 33

[Ver página en el PDF](CLASE_PR.pdf#page=33)

~~~~text
Ejercicio 3



   Sea f ib′ :
                           f ib′ (n) = ⟨f ib(n), f ib(n + 1)⟩

   Osea nos guardamos toda la información que necesitamos.

   Y ahora veamos si f ib′ es primitiva recursiva.

   Analicemos primero el valor de la función en 0.


            f ib′ (0) = ⟨f ib(0), f ib(1)⟩ = ⟨0, 1⟩ (una constante, es p.r.)
~~~~

## Página 34

[Ver página en el PDF](CLASE_PR.pdf#page=34)

~~~~text
Ejercicio 3



   Veamos ahora cómo luce f ib′ para el caso t + 1.
~~~~

## Página 35

[Ver página en el PDF](CLASE_PR.pdf#page=35)

~~~~text
Ejercicio 3



   Veamos ahora cómo luce f ib′ para el caso t + 1.


       f ib′ (t + 1) = ⟨f ib(t + 1), f ib(t + 2)⟩ (por definición de f ib′ )
~~~~

## Página 36

[Ver página en el PDF](CLASE_PR.pdf#page=36)

~~~~text
Ejercicio 3



   Veamos ahora cómo luce f ib′ para el caso t + 1.


       f ib′ (t + 1) = ⟨f ib(t + 1), f ib(t + 2)⟩ (por definición de f ib′ )

        = ⟨f ib(t + 1), f ib(t + 1) + f ib(t)⟩ (por definición de f ib)
~~~~

## Página 37

[Ver página en el PDF](CLASE_PR.pdf#page=37)

~~~~text
Ejercicio 3



   Veamos ahora cómo luce f ib′ para el caso t + 1.


       f ib′ (t + 1) = ⟨f ib(t + 1), f ib(t + 2)⟩ (por definición de f ib′ )

        = ⟨f ib(t + 1), f ib(t + 1) + f ib(t)⟩ (por definición de f ib)

      = ⟨r(f ib′ (t)), r(f ib′ (t)) + l(f ib′ (t))⟩ (por definición de f ib′ )


   (composición, sumas, crear y observar tuplas y todo sobre f ib′ (t)).
~~~~

## Página 38

[Ver página en el PDF](CLASE_PR.pdf#page=38)

~~~~text
Ejercicio 3




   Sabemos que f ib′ es p.r.
~~~~

## Página 39

[Ver página en el PDF](CLASE_PR.pdf#page=39)

~~~~text
Ejercicio 3




   Sabemos que f ib′ es p.r.
     • Reescribimos f ib : f ib(n) = l(f ib′ (n))
~~~~

## Página 40

[Ver página en el PDF](CLASE_PR.pdf#page=40)

~~~~text
Ejercicio 3




   Sabemos que f ib′ es p.r.
     • Reescribimos f ib : f ib(n) = l(f ib′ (n))
     • f ib es composición de funciones p.r.
~~~~

## Página 41

[Ver página en el PDF](CLASE_PR.pdf#page=41)

~~~~text
Ejercicio 3




   Sabemos que f ib′ es p.r.
     • Reescribimos f ib : f ib(n) = l(f ib′ (n))
     • f ib es composición de funciones p.r.
     • Por lo tanto, f ib es p.r
~~~~

## Página 42

[Ver página en el PDF](CLASE_PR.pdf#page=42)

Ilustración de Squirtle con el texto «VAMO A BAJAR UN CAMBIO».

## Página 43

[Ver página en el PDF](CLASE_PR.pdf#page=43)

Fotografía de un peluche con el texto «O NO».

## Página 44

[Ver página en el PDF](CLASE_PR.pdf#page=44)

Ilustración de un lémur con el texto «TRANQUILOS / YA FALTA POCO».

## Página 45

[Ver página en el PDF](CLASE_PR.pdf#page=45)

~~~~text
Sumatorias y productorias
   Si f :Nn+1 → N son funciones p.r., entonces también lo son las
   siguientes funciones:

                                           y
                     g(y, x1 , ..., xn ) = ∑ f (t, x1 , ..., xn )
                                          t=0

                                           y
                     h(y, x1 , ..., xn ) = ∏ f (t, x1 , ..., xn )
                                          t=0
~~~~

## Página 46

[Ver página en el PDF](CLASE_PR.pdf#page=46)

~~~~text
Sumatorias y productorias
   Si f :Nn+1 → N son funciones p.r., entonces también lo son las
   siguientes funciones:

                                           y
                     g(y, x1 , ..., xn ) = ∑ f (t, x1 , ..., xn )
                                          t=0

                                           y
                     h(y, x1 , ..., xn ) = ∏ f (t, x1 , ..., xn )
                                          t=0




   Demostración
~~~~

## Página 47

[Ver página en el PDF](CLASE_PR.pdf#page=47)

~~~~text
Codificación de secuencias

   El número de Gödel de la secuencia
                                  a1 , ..., an
~~~~

## Página 48

[Ver página en el PDF](CLASE_PR.pdf#page=48)

~~~~text
Codificación de secuencias

   El número de Gödel de la secuencia
                                    a1 , ..., an

   es el número:


                                                n
                              [a1 , ..., an ] = ∏ pai i
                                               i=1

   donde pi es el i-ésimo primo (i ≥ 1).
~~~~

## Página 49

[Ver página en el PDF](CLASE_PR.pdf#page=49)

~~~~text
Codificación de secuencias

   El número de Gödel de la secuencia
                                    a1 , ..., an

   es el número:


                                                n
                              [a1 , ..., an ] = ∏ pai i
                                               i=1

   donde pi es el i-ésimo primo (i ≥ 1).

   Por ejemplo el número de Gödel de la secuencia

                                    1, 3, 3, 2, 2
   es
                    [1, 3, 3, 2, 2] = 21 33 53 72 112 = 40020750
~~~~

## Página 50

[Ver página en el PDF](CLASE_PR.pdf#page=50)

~~~~text
Propiedades de la codificación de secuencias

   Teorema
   Si [a1 , ..., an ] = [b1 , ..., bn ] entonces ai = bi para todo i{1, ..., n}.
~~~~

## Página 51

[Ver página en el PDF](CLASE_PR.pdf#page=51)

~~~~text
Propiedades de la codificación de secuencias

   Teorema
   Si [a1 , ..., an ] = [b1 , ..., bn ] entonces ai = bi para todo i{1, ..., n}.

   Demostración
   Por la factorización única en primos.
~~~~

## Página 52

[Ver página en el PDF](CLASE_PR.pdf#page=52)

~~~~text
Propiedades de la codificación de secuencias

   Teorema
   Si [a1 , ..., an ] = [b1 , ..., bn ] entonces ai = bi para todo i{1, ..., n}.

   Demostración
   Por la factorización única en primos.

   Observadores
   Los observadores de la secuencia x = [a1 , ..., an ] son:
     • x[i] = ai
     • ∣x∣ =longitud de x

   Ejemplos:
     • [1, 3, 3, 2, 2][2] = 3 = 40020750[2]
     • [1, 3, 3, 2, 2][6] = 0 = 40020750[6]
     • ∣[1, 3, 3, 2, 2]∣ = 5 = ∣40020750∣
~~~~

## Página 53

[Ver página en el PDF](CLASE_PR.pdf#page=53)

~~~~text
Ejercicio 488




   Sea f : N → N una función p.r. y P : N → {0, 1} un predicado p.r.
   Probar que mapf :N → N que interpreta la entrada como una lista
   (sin ceros al final) y devuelve la lista con el resultado de aplicar f a
   cada uno de sus elementos.

   Ejemplo, si doble(x) = 2x

                      mapdoble ([1, 2, 3, 5]) = [2, 4, 6, 10]
~~~~

## Página 54

[Ver página en el PDF](CLASE_PR.pdf#page=54)

~~~~text
Ejercicio 488




   Idea
   Desarmamos la lista, aplicamos f y construimos la lista de vuelta.
~~~~

## Página 55

[Ver página en el PDF](CLASE_PR.pdf#page=55)

~~~~text
Ejercicio 488




   Idea
   Desarmamos la lista, aplicamos f y construimos la lista de vuelta.
   Abusando de la notación,
                  mapf (l) = [f (l[1]), f (l[2]), ..., f (l[∣l∣])]
~~~~

## Página 56

[Ver página en el PDF](CLASE_PR.pdf#page=56)

~~~~text
Ejercicio 488




   Para formalizar mapf (l) = [f (l[1]), f (l[2]), ..., f (l[∣l∣])]. Basta
   escribirlo como:


                                            ∣l∣
                                                  f (l[i])
                               mapf (l) = ∏ pi
                                           i=1
~~~~

## Página 57

[Ver página en el PDF](CLASE_PR.pdf#page=57)

~~~~text
Lenguajes primitivos recursivos


   Con lo visto hoy podemos determinar también si un lenguaje es
   primitivo recursivo. Y diremos que es primitivo recursivo cuando la
   función caracterı́stica del lenguaje es primitiva recursiva.
~~~~

## Página 58

[Ver página en el PDF](CLASE_PR.pdf#page=58)

~~~~text
Lenguajes primitivos recursivos


   Con lo visto hoy podemos determinar también si un lenguaje es
   primitivo recursivo. Y diremos que es primitivo recursivo cuando la
   función caracterı́stica del lenguaje es primitiva recursiva.

   Ejemplos de lenguajes primitivos recursivos:
     • Lenguajes regulares
     • Lenguajes libres de contexto
~~~~

## Página 59

[Ver página en el PDF](CLASE_PR.pdf#page=59)

~~~~text
Lenguajes primitivos recursivos


   Con lo visto hoy podemos determinar también si un lenguaje es
   primitivo recursivo. Y diremos que es primitivo recursivo cuando la
   función caracterı́stica del lenguaje es primitiva recursiva.

   Ejemplos de lenguajes primitivos recursivos:
     • Lenguajes regulares
     • Lenguajes libres de contexto

   Ejemplos de lenguajes que no son primitivos recursivos:
     • Gramáticas sin restricciones
     • Otras, pues no todas las funciones computables son primitivas
       recursivas
~~~~

## Página 60

[Ver página en el PDF](CLASE_PR.pdf#page=60)

~~~~text
Bibliografı́a




     • Davis, Martin D. & Weyuker, Elaine J. (1983). Computability,
       Complexity, and Languages. Fundamentals of Theoretical
       Computer Science. Cap 3.
~~~~

## Página 61

[Ver página en el PDF](CLASE_PR.pdf#page=61)

Fotografía de una ardilla con el texto «CUANDO POR FIN TERMINAS».
