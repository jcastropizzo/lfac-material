# Gramáticas — transcripción

[PDF original](lf-g06.pdf) · [Resumen](lf-g06.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g06.pdf#page=1)

~~~~text
                     Lenguajes Formales, Autómatas y Computabilidad

                                 Práctica 6: Gramáticas
                                  Versión del 16 de octubre de 2024



Ejercicio 1. Para cada una de las siguientes gramáticas, determinar su tipo según la jerarquía
de Chomsky, describir el lenguaje generado y dar una derivación para una cadena perteneciente
al mismo.
 a. 𝐺1 = ⟨{𝑆, 𝑇 , 𝑈 }, {𝑎, 𝑏}, 𝑃1 , 𝑆⟩, con 𝑃1 :       b. 𝐺2 = ⟨{𝑆, 𝑇 }, {𝑎, 𝑏}, 𝑃2 , 𝑆⟩, con 𝑃2 :
    S → 𝑎S | T                                            S → 𝑏S | T𝑏
    T → 𝑎U | 𝑏U                                           T → 𝑎𝑎T | 𝜆
    U → 𝑎 | 𝜆

 c. 𝐺3 = ⟨{𝑆}, {𝑎, 𝑏}, 𝑃3 , 𝑆⟩, con 𝑃3 :               d. 𝐺4 = ⟨{𝑆, 𝑇 }, {𝑎, 𝑏}, 𝑃4 , 𝑆⟩, con 𝑃4 :
    S → 𝑎S𝑎 | 𝑏                                           S → 𝑎TS | 𝑎𝑏
                                                          T𝑎 → 𝑎T
                                                          T𝑏 → 𝑏𝑏

 e. 𝐺5 = ⟨{𝑆, 𝐴, 𝐵}, {𝑎, 𝑏}, 𝑃5 , 𝑆⟩, con 𝑃5 :         f. 𝐺6 = ⟨{𝑆, 𝑇 }, {𝑎, 𝑏, 𝑐}, 𝑃6 , 𝑆⟩, con 𝑃6 :
    S     →    SAB | 𝜆                                   S   → TS | 𝑐
    AB    →    BA                                        T   → 𝑎T | 𝑏
    BA    →    AB                                        𝑎𝑎T → T𝑐
    A     →    𝑎
    B     →    𝑏

Ejercicio 2. Dar una gramática regular que sea lineal a izquierda y una que sea lineal a
derecha para los lenguajes denotados por las siguientes expresiones regulares:
 a. (𝑎|𝑏)∗ 𝑎𝑎(𝑎|𝑏)∗ .
 b. 𝑎∗ (𝑏(𝑎|𝑏))∗ .
                     ∗   ∗
 c. (((𝑎𝑏|𝑏𝑎)∗ 𝑏𝑏) 𝑎𝑎) .

Ejercicio 3. Para cada uno de los lenguajes del ejercicio 1 de la práctica 5:
 a. Dar una gramática independiente del contexto que lo genere.
 b. Elegir una cadena del lenguaje de longitud mayor o igual a 4, y exhibir una derivación
    más a la izquierda, una derivación más a la derecha y un árbol de derivación según la
    gramática dada.




                                                   1
~~~~

## Página 2

[Ver página en el PDF](lf-g06.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                            Práctica 6: Gramáticas


Ejercicio 4. Demostrar que:
 a. ℒ es independiente del contexto ⟹ ℒ2 es independiente del contexto.
  b. ℒ es independiente del contexto ⟹ ∀𝑛 ∈ ℕ, ℒ𝑛 es independiente del contexto.
  c. ℒ es independiente del contexto ⟹ ℒ∗ es independiente del contexto.
 d. ℒ es independiente del contexto ⟹ ℒr es independiente del contexto.
  e. ℒ1 y ℒ2 son independientes del contexto ⟹ ℒ1 ∪ ℒ2 es independiente del contexto.

Ejercicio 5. Dar una gramática independiente del contexto para cada uno de los siguientes
lenguajes:
 a. Cadenas sobre {𝑎, 𝑏} cuya longitud es impar y cuyo símbolo central es 𝑎.
  b. Cadenas sobre {𝑎, 𝑏} que no son de la forma 𝜔𝜔 para ningún 𝜔 ∈ {𝑎, 𝑏}∗ .¹
  c. {𝑎𝑛 𝑏2𝑚 | 𝑛 ≠ 𝑚}.
                            ∗
 d. {𝜔#1𝑛 | 𝜔 ∈ {𝑎, 𝑏} ∧ 𝑛 = (cantidad de apariciones de 𝑎𝑏 en 𝜔)}.

Ejercicio 6. Dado el alfabeto {𝑎,𝑏,1,[,],,,:}, sea ℒ el lenguaje de las cadenas que poseen las
siguientes características:
 • consisten en listas de elementos separados por comas y rodeados por corchetes;
 • los elementos de las listas pueden ser cadenas no vacías compuestas de los caracteres 𝑎 y
   𝑏, en cuyo caso se desea que la cantidad de ambos símbolos sea la misma;
 • los elementos de las listas también pueden ser otras listas, es decir, se puede tener listas
   anidadas;
 • al ﬁnal de cada lista (pero dentro de los corchetes) aparece su cantidad de elementos,
   expresada en base unaria y precedida por el símbolo : (dos puntos);
 • una lista puede estar vacía, en cuyo caso se omite el símbolo : y se escribe [].
Por ejemplo, la siguiente cadena pertenece a ℒ: [𝑎𝑏𝑏𝑎,[𝑎𝑏,𝑏𝑎𝑏𝑎:11],𝑏𝑎,[]:1111].
 a. Dar una gramática independiente del contexto para ℒ.
  b. Exhibir un árbol de derivación para la cadena dada como ejemplo. ¿Es único?

Ejercicio 7. Dar una gramática independiente del contexto que genere el lenguaje de las
fórmulas bien formadas de la lógica de predicados de primer orden, utilizando:
 • las variables 𝑥, 𝑦.
 • las constantes 𝑐, 𝑑.
 • los símbolos de predicado 𝑝, 𝑞, 𝑟, 𝑠 (con cualquier aridad no nula).
 • los conectivos lógicos ¬, ∧, ∨, ⇒.
 • los cuantiﬁcadores ∀, ∃.
Por ejemplo: ∀𝑥 (∃𝑦 (𝑝(𝑥, 𝑦))) ⇒ ∃𝑥 ((𝑞(𝑥, 𝑐) ∧ 𝑟(𝑑, 𝑥)) ∨ ¬𝑠(𝑥)).




  ¹Pista: Usar el inciso anterior.

                                               2
~~~~

## Página 3

[Ver página en el PDF](lf-g06.pdf#page=3)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                          Práctica 6: Gramáticas


Ejercicio 8.

 a. Dar una gramática independiente del contexto para expresiones aritméticas sobre iden-
    tiﬁcadores con suma, resta, producto, división y paréntesis. El símbolo del producto se
    puede omitir.
 b. Si es necesario, modiﬁcar la gramática dada de manera que no sea ambigua y respete las
    reglas usuales de asociatividad (todas las operaciones son asociativas a izquierda) y pre-
    cedencia (la precedencia de la suma y la resta es menor que la del producto y la división).
 c. Dar el árbol de derivación de la expresión id-id id/id*id+id.

Ejercicio 9. La siguiente gramática independiente del contexto representa un fragmento de
las expresiones válidas en el lenguaje de programacion C:
                             𝐺 = ⟨{𝐸}, {id, ?, :, +, (, )}, 𝑃 , 𝐸⟩,

                                            E   →   E?E:E
                                            E   →   E+E
                                con 𝑃 :
                                            E   →   id
                                            E   →   (E)
 a. Para las cadenas 𝛼1 = id ? id : id + id ? id : id y 𝛼2 = id ? id ? id + id : id : id, dar
    todos sus árboles de derivación.
 b. Teniendo en cuenta que el operador ternario condicional • ? • : • es asociativo a derecha,
    y tiene menor precedencia que el operador +, que es asociativo a izquierda, dar una gra-
    mática no ambigua para ℒ(𝐺). Dar los árboles de derivación resultantes para 𝛼1 y 𝛼2 .




                                                3
~~~~

## Página 4

[Ver página en el PDF](lf-g06.pdf#page=4)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                        Práctica 6: Gramáticas


Ejercicio 10. Determinar cuál es el lenguaje generado por cada una de las siguientes gramá-
ticas sin restricciones.
 a. 𝐺1 = ⟨{𝑆, 𝐵}, {𝑎, 𝑏, 𝑐}, 𝑃1 , 𝑆⟩, con 𝑃1 :
    S     →    𝑎BS𝑐 | 𝜆
    B𝑎    →    𝑎B
    B𝑐    →    𝑏𝑐
    B𝑏    →    𝑏𝑏

 b. 𝐺2 = ⟨{S, A, B, C}, {𝑎, 𝑏, 𝑐}, 𝑃2 , 𝑆⟩, con 𝑃2 :
    S     →    ABCS | 𝜆
    AB    →    BA
    AC    →    CA
    BA    →    AB
    BC    →    CB
    CA    →    AC
    A     →    𝑎
    B     →    𝑏
    C     →    𝑐

 c. 𝐺3 = ⟨{S, S′ , T, U, #}, {𝑎, 𝑏}, 𝑃3 , 𝑆⟩, con 𝑃3 :
    S      →    𝑆′#
    𝑆′     →    𝑎T𝑎 | 𝑏T𝑏 | T
    T      →    TU
    U𝑎𝑎    →    𝑎U𝑎
    U𝑎𝑏    →    𝑏U𝑎
    U𝑏𝑎    →    𝑎U𝑏
    U𝑏𝑏    →    𝑏U𝑏
    U𝑎#    →    #𝑎
    U𝑏#    →    #𝑏
    T#     →    𝜆




                                                   4
~~~~
