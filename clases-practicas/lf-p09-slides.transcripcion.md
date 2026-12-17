# Límites de la computabilidad — clase práctica — transcripción

[PDF original](lf-p09-slides.pdf) · [Resumen](lf-p09-slides.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-p09-slides.pdf#page=1)

~~~~text
Límites de la computabilidad
 No computabilidad y cómo demostrarla


       Departamento de Computación
               FCEyN, UBA


       6 de noviembre de 2024
~~~~

## Página 2

[Ver página en el PDF](lf-p09-slides.pdf#page=2)

~~~~text
¿Todo es computable?




● No todas los lenguajes son computables.
● Hoy veremos técnicas para demostrar que lenguaje
  no computable no es computable.
~~~~

## Página 3

[Ver página en el PDF](lf-p09-slides.pdf#page=3)

~~~~text
Diagonalización




● Técnica para demostrar por absurdo que lenguaje
  no es computable (computable a secas y/o
  parcialmente computable).
● Idea: asumir que es computable y generar una
  función computable que falle sobre una entrada
  particular.
~~~~

## Página 4

[Ver página en el PDF](lf-p09-slides.pdf#page=4)

~~~~text
Ejemplo: HALT no es computable



Sea HALT = {⟨#(𝑀 ), 𝜔⟩ | 𝑀 (𝜔) ↓}.

Teorema: HALT no es computable.

Demostrémoslo por absurdo usando diagonalización.
Asumamos que HALT es computable.
Consideramos el programa 𝑃 :
        while HALT(𝑋, 𝑋) ≠ 0 do { pass }
~~~~

## Página 5

[Ver página en el PDF](lf-p09-slides.pdf#page=5)

~~~~text
Ejemplo: HALT no es computable



La función computada por 𝑃 es total, ya que HALT
es computable:

          (𝑛)  ↑      si HALT(𝑥, 𝑥) = 1
         Ψ𝑃 = {
               0      si no

Supongamos #(𝑃 ) = 𝑘
¿Qué pasa con ⟨𝑘, 𝑘⟩? ¿⟨𝑘, 𝑘⟩ ∈ HALT?
~~~~

## Página 6

[Ver página en el PDF](lf-p09-slides.pdf#page=6)

~~~~text
Ejemplo: HALT no es computable



⟨𝑘, 𝑘⟩ ∈ HALT
    (1)
 ⟺ Φ𝑘 (𝑘) ↓ (por definición de HALT)
 ⟺ HALT(𝑘, 𝑘) = 1 (por definición de función
 característica de HALT)
    (1)
 ⟺ Φ𝑘 (𝑘) ↑ (por definición de 𝑃 )
 ⟺ HALT(𝑘, 𝑘) = 0 (por definición de función
 característica de HALT)
~~~~

## Página 7

[Ver página en el PDF](lf-p09-slides.pdf#page=7)

~~~~text
Otro ejemplo de diagonalización

Consideremos 𝑋 ⊆ Σ∗ ,

     𝑋 = {⟨#(𝑀 ), 𝜔⟩ | 𝑀 (𝜔) ↓ y 𝑀 (𝜔) = 𝜔𝑟 }

Lema: 𝑋 no es computable.

Demostrémoslo por absurdo usando diagonalización.
Supongamos que 𝑋 es computable, sea P un
programa tal que:
● 𝑃 (𝑥) ↓ ∀𝑥
  (cada 𝑥 codifica una tupla ⟨#(𝑀 ), 𝜔⟩)
● 𝑃 (𝑥) = 1 si 𝑥 ∈ 𝑋 (esto es, si 𝑀 (𝜔) = 𝜔𝑟 )
● 𝑃 (𝑥) = 0 si 𝑥 ∉ 𝑋
~~~~

## Página 8

[Ver página en el PDF](lf-p09-slides.pdf#page=8)

~~~~text
Otro ejemplo de diagonalización



Consideremos el programa 𝐷:
            if 𝑃 (⟨𝑋1 , 𝑋1 ⟩) = 1 then {
              𝑌 = (𝑋1 + 1)𝑟
            } else {
                        𝑟
              𝑌 = (𝑋1 )
            }
¿Qué pasa con 𝐷(#(𝐷))?
~~~~

## Página 9

[Ver página en el PDF](lf-p09-slides.pdf#page=9)

~~~~text
Otro ejemplo de diagonalización




𝐷(#(𝐷)) = (#(𝐷))𝑟
  ⟺ 𝑃 (⟨#(𝐷), #(𝐷)⟩) = 0 (por definición de 𝐷)
  ⟺ ⟨#(𝐷), #(𝐷)⟩ ∉ 𝑋 (𝑃 es un programa que
  computa la función característica de 𝑋 )
  ⟺ 𝐷(#(𝐷)) ≠ (#(𝐷))𝑟 (porque 𝐷(#𝐷) ↓)
¡Absurdo!
~~~~

## Página 10

[Ver página en el PDF](lf-p09-slides.pdf#page=10)

~~~~text
Reducciones



Técnica para demostrar que un lenguaje no es
computable, utilizando otro lenguaje que sepamos que
no es computable.

Reducciones: Sea 𝐴, 𝐵 ⊆ Σ∗ . Decimos que 𝐴 se
reduce a 𝐵 sii existe una función 𝑓 : Σ∗ → Σ∗ total
computable tal que ∀𝜔 ∈ Σ∗ , 𝜔 ∈ 𝐴 ⟺ 𝑓(𝜔) ∈ 𝐵.
Notación: 𝐴 ≤ 𝐵
~~~~

## Página 11

[Ver página en el PDF](lf-p09-slides.pdf#page=11)

~~~~text
Lenguajes computables, c.e. y co-c.e.



Consideremos un alfabeto Σ, y un lenguaje ℒ ⊆ Σ∗ .
Decimos que ℒ es un lenguaje computable si,
considerando una codificación de cadenas Σ∗ → ℕ
(por ejemplo, la función 𝜌Σ definida en el ejercicio 13
de la práctica 7), su predicado característico

             1 si la cadena codificada por 𝑥 ∈ ℒ
  𝑝ℒ (𝑥) = {
             0 si no

es computable.
~~~~

## Página 12

[Ver página en el PDF](lf-p09-slides.pdf#page=12)

~~~~text
Lenguajes computables, c.e. y co-c.e.




Si su predicado característico es parcialmente
computable, decimos que ℒ es un lenguaje
computablemente enumerable (c.e.).
Si el predicado característico del complemento del
lenguaje ℒ, notado ℒ𝑐 , es parcialmente computable,
entonces decimos que ℒ es co-c.e.
~~~~

## Página 13

[Ver página en el PDF](lf-p09-slides.pdf#page=13)

~~~~text
Reducciones y computabilidad



Si 𝐴 ≤ 𝐵, entonces
● 𝐵 es computable ⇒ 𝐴 es computable
● 𝐵 es c.e. ⇒ 𝐴 es c.e.
Corolario: Si 𝐴 ≤ 𝐵:
● 𝐴 no computable ⇒ 𝐵 no es computable
● 𝐴 no c.e. ⇒ 𝐵 no es c.e.
~~~~

## Página 14

[Ver página en el PDF](lf-p09-slides.pdf#page=14)

~~~~text
Pasos para usar reducibilidad


Para mostrar que 𝐵 no es computable usando
reducción:
1   Elegir un 𝐴 no computable conveniente
2   Mostrar que existe una función 𝑓 que efectivamente
    reduce 𝐴 en 𝐵
3   Mostrar que dicha 𝑓 es computable
3   Explicitar qué lema o corolario se usa para llegar al
    absurdo.
~~~~

## Página 15

[Ver página en el PDF](lf-p09-slides.pdf#page=15)

~~~~text
Ejemplo: TOT no es computable




Sea TOT = {#(𝑀 ) | ∀𝜔 ∈ Σ∗ , 𝑀 (𝜔) ↓}.

Lema: El lenguaje TOT no es computable.

Lo vamos a demostrar reduciendo HALT a TOT.
Por el corolario anterior, resulta TOT no computable.
~~~~

## Página 16

[Ver página en el PDF](lf-p09-slides.pdf#page=16)

~~~~text
Ejemplo: TOT no es computable

Veamos que HALT ≤ TOT.
Construyamos 𝑓 : Σ∗ → Σ∗ tal que para todo 𝑀 , 𝜔,
⟨#(𝑀 ), 𝜔⟩ ∈ HALT ⟺ 𝑓(⟨#(𝑀 ), 𝜔⟩) ∈ TOT
Proponemos

              𝑓(#(𝑀 ), 𝜔) = #(𝑀𝜔 ),

donde 𝑀𝜔 (𝑥) = #𝑀𝜔 (la función constante que
devuelve la codificación de #(𝑀𝜔 )).
𝑓 es computable porque vimos que codificar un
programa es computable.
~~~~

## Página 17

[Ver página en el PDF](lf-p09-slides.pdf#page=17)

~~~~text
Ejemplo: TOT no es computable



Veamos que ⟨#(𝑀 ), 𝜔⟩ ∈ HALT ⟺
𝑓(⟨#(𝑀 ), 𝜔⟩) ∈ TOT.
⟨#(𝑀 ), 𝜔⟩ ∈ HALT
 ⟺ 𝑀 (𝜔) ↓
 ⟺ 𝑀𝜔 (𝑥) ↓ ∀𝑥 ∈ Σ∗
 ⟺ #(𝑀𝜔 ) ∈ TOT
~~~~

## Página 18

[Ver página en el PDF](lf-p09-slides.pdf#page=18)

~~~~text
Ejemplo: EQ no es computable

EQ = {⟨#(𝑀 ), #(𝑁 )⟩ | ∀𝜔 ∈ Σ∗ , 𝑀 (𝜔) ↓⇔ 𝑁 (𝜔) ↓}.

 Lema: EQ no es computable.

Vamos a demostrarlo reduciendo TOT a EQ. Ya
vimos que TOT no es computable.
Proponemos la siguiente 𝑓 : Σ∗ → Σ∗
𝑓(#(𝑀 )) = ⟨#(𝑀 ), #(id)⟩.
Notar que un programa que computa id es:
                     𝑌 = 𝑋1
~~~~

## Página 19

[Ver página en el PDF](lf-p09-slides.pdf#page=19)

~~~~text
Ejemplo: EQ no es computable


𝑓 es computable ya que es composición de funciones
computables, tupla y codificación de programas.
Veamos que ⟨#(𝑀 ), 𝜔⟩ ∈ HALT ⟺ 𝑓(#(𝑀 )) ∈
TOT.
#(𝑀 ) ∈ TOT
  ⟺ 𝑀 (𝑥) ↓ ∀𝑥 ∈ Σ∗
  ⟺ (𝑀 (𝑥) ↓⇔ id(𝑥) ↓)∀𝑥 ∈ Σ∗ (pues id(𝑥) ↓ ∀𝑥)
  ⟺ ⟨#(𝑀 ), #(id)⟩ ∈ EQ
~~~~

## Página 20

[Ver página en el PDF](lf-p09-slides.pdf#page=20)

~~~~text
Aún hay más
~~~~

## Página 21

[Ver página en el PDF](lf-p09-slides.pdf#page=21)

~~~~text
Aún hay más



Observación:
HALT ≤ TOT ≤ EQ

Lema: EQ no es c.e.

Idea de demo: Sé que el complemento de HALT no
es c.e., voy a demostrar que EQ tampoco es c.e.
reduciendo el complemento de HALT a EQ.
~~~~

## Página 22

[Ver página en el PDF](lf-p09-slides.pdf#page=22)

~~~~text
Aún hay más



Tomando 𝑓 : Σ∗ → Σ∗
𝑓(𝑀 , 𝜔) = ⟨#(𝑀𝜔 ), 𝜍⟩ = ⟨#(𝑀𝜔 ), 𝜍⟩, donde 𝑀𝜔 es
el programa que siempre devuelve 𝑀 (𝜔) y 𝜍 es un
programa que se cuelga para toda entrada.
                𝑀𝜔 :      𝑌 = 𝑀 (𝜔)
               𝜍:      while true do {
                         pass
                       }
~~~~

## Página 23

[Ver página en el PDF](lf-p09-slides.pdf#page=23)

~~~~text
Aún hay más

𝑓 es computable total porque es composición de tupla
y codificación de programas.
Veamos que esta función efectivamente reduce
HALT𝑐 a EQ.
⟨#(𝑀 ), 𝜔⟩ ∈ HALT𝑐
  ⟺ 𝑀 (𝜔) ↑
  ⟺ 𝑀𝜔 (𝑥) ↑ ∀𝑥 ∈ Σ∗ (por definición de 𝑀𝜔 )
  ⟺ (𝑀𝜔 (𝑥) ↑⇔ 𝜍(𝑥) ↑)∀𝑥 ∈ Σ∗
  (ya que 𝜍 ↑ (𝑥)∀𝑥)
~~~~

## Página 24

[Ver página en el PDF](lf-p09-slides.pdf#page=24)

~~~~text
Aún hay más




  ⟺ (𝑀𝜔 (𝑥) ↓⇔ 𝜍(𝑥) ↓)∀𝑥 ∈ Σ∗
  ⟺ ⟨#(𝑀𝜔 ), 𝜍⟩ ∈ EQ
  ⟺ 𝑓(𝑀 , 𝜔) ∈ EQ (por definición de 𝑓 )
Conseguimos demostrar que ⟨#(𝑀 ), 𝜔⟩ pertenece a
HALT𝑐 ⟺ 𝑓(#(𝑀 ), 𝜔) ∈ EQ.
~~~~

## Página 25

[Ver página en el PDF](lf-p09-slides.pdf#page=25)

~~~~text
Propiedades



● 𝐴 es computable ⟺ 𝐴 ≤ {𝜆}
  ⇒) Tomar la función partida:
                       𝜆    𝜔∉𝐴
               𝑓(𝜔) = {
                       𝑎    si no

  ⇐) Para ver si 𝜔 ∈ 𝐴, veo si 𝑓(𝜔) = 𝜆
● Sea 𝑍 computable, no trivial (𝑍 ≠ ⌀, 𝑍 ≠ Σ∗ ),
  entonces ∀𝐴, 𝐴 es computable ⟺ 𝐴 ≤ 𝑍
~~~~

## Página 26

[Ver página en el PDF](lf-p09-slides.pdf#page=26)

~~~~text
Propiedades

● La computabilidad es cerrada por complemento. Es
  decir, si un lenguaje es computable, también lo es
  su complemento.

  𝐴 computable ⟺ 𝐴𝑐 computable

  ¡Ojo! La condición de ser computablemente
  enumerable no es cerrada por complemento.
  Por ejemplo, HALT es computablemente
  enumerable, pero HALT𝑐 no lo es.
  ¿Por qué?
~~~~

## Página 27

[Ver página en el PDF](lf-p09-slides.pdf#page=27)

~~~~text
Más propiedades




● 𝐴 computable ⟺ 𝐴 es c.e. y 𝐴𝑐 es c.e.
  ⇒) Podemos usar la función característica y su
  negación.
  ⇐) Construyendo un programa que ejecute los
  programas de las funciones características
  intercalando instrucciones de 𝐴 y 𝐴𝑐 .
~~~~
