# Lema de pumping para lenguajes regulares — transcripción

[PDF original](lf-g03.pdf) · [Resumen](lf-g03.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g03.pdf#page=1)

~~~~text
                  Lenguajes Formales, Autómatas y Computabilidad

        Práctica 3: Lema de pumping para lenguajes regulares
                                Versión del 11 de septiembre de 2024



Ejercicio 1. Determinar si los siguientes lenguajes son regulares o no. Para los que sean
regulares, dar un autómata ﬁnito que los deﬁna (o explicar cómo puede construirse dicho
autómata). Para los que no lo sean, demostrarlo.
  a. {𝑎2𝑛 | 𝑛 ≥ 1}.
  b. {𝑎𝑛 𝑏𝑛 | 𝑛 ≥ 0}.
  c. {𝑎𝑚 𝑏𝑛 𝑎𝑚+𝑛 | 𝑚, 𝑛 ≥ 1}.
  d. {𝜔 ∈ {𝑎, 𝑏}∗ | 𝜔 no contiene tres 𝑎es consecutivas}.
  e. {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 = |𝜔|𝑏 }.
  f. {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 ≠ |𝜔|𝑏 }.
  g. {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 < |𝜔|𝑏 }.
  h. {𝜔 ∈ {𝑎, 𝑏}∗ | 𝜔 = 𝜔r }.
  i. {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 es par}.
  j. {𝜔 ∈ {𝑎, 𝑏}∗ | ||𝜔|𝑎 − |𝜔|𝑏 | ≤ 1}.
  k. {𝜔 ∈ {𝑎, 𝑏}∗ | para todo prefijo 𝛾 de 𝜔, ||𝛾|𝑎 − |𝛾|𝑏 | ≤ 1}.
  l. {𝜔 ∈ {𝑎, 𝑏}∗ | para todo prefijo 𝛾 de 𝜔, ||𝛾|𝑎 − |𝛾|𝑏 | ≤ 1, y |𝜔|𝑎 = |𝜔|𝑏 }.
 m. {𝜔 ∈ {𝑎, 𝑏}∗ | para todo prefijo 𝛾 de 𝜔, |𝛾|𝑎 ≥ |𝛾|𝑏 }.
  n. Sea 𝑘 un natural ﬁjo. ℒ𝑘 = {𝜔 ∈ {𝑎, 𝑏}∗ | |𝜔|𝑎 es divisible por 𝑘}.
  ñ. {𝜔𝜔 | 𝜔 ∈ {𝑎, 𝑏}∗ }.
  o. {𝜔#𝛾 | 𝜔, 𝛾 ∈ {𝑎, 𝑏}∗ y 𝛾 no es una subcadena de 𝜔} (# es un símbolo del alfabeto).
        𝑛
  p. {𝑎2 | 𝑛 ≥ 0}.
  q. {(𝑏𝑎)𝑛 (𝑎𝑏)𝑚 | 𝑛 ≤ 𝑚}.
  r. {𝑎𝑛 𝑏𝑚 | 𝑛, 𝑚 ≥ 0 ∧ 𝑛 ≠ 𝑚}.
  s. Σ = {𝑎, 𝑏, 𝑐}. ℒ = {𝑎𝑛 𝑏𝑚 | 𝑛, 𝑚 ≥ 0 ∧ 𝑛 ≠ 𝑚} ∪ {𝑐3𝑠 | 𝑠 ≥ 0}.
  t. Sea 𝑘 un entero no negativo ﬁjo. ℒ𝑘 = {𝑎𝑛 𝑏𝑛+𝑘 | 𝑛 ≥ 0} ∪ {𝑏𝑠 | 𝑠 ≥ 0}.
  u. Σ = {𝑎, 𝑏, 𝑐}. ℒ = {𝑎𝑚 𝑏𝑛 𝑐𝑠 | 𝑚 ≠ 𝑛 ∨ 𝑚 ≠ 𝑠}.
  v. El lenguaje de las cadenas sobre Σ = {(, )} cuyos paréntesis están balanceados.
     Por ejemplo, (), ()(), (()) y ((()())()) pertenecen al lenguaje, pero )(, (( y ()) no.
  w. {(𝑎𝑏)𝑛 𝑎𝑚 | 𝑛 es múltiplo de 𝑚}.
  x. {𝑎𝑛 𝛾 | 𝑛 ≥ 1, 𝛾 ∈ {𝑎, 𝑏}∗ , |𝛾| ≤ 𝑛} ∪ {𝑏𝑛 𝑎𝑚 | 𝑛 ≡ 1 mód 3, 𝑚 ≥ 1}.




                                                 1
~~~~

## Página 2

[Ver página en el PDF](lf-g03.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                    Práctica 3: Lema de pumping


Ejercicio 2. Dado ℒ = {𝑎𝑖 𝑏𝑗 | 𝑖 > 𝑗 ∨ 𝑖 es par}.
 a. Demostrar que ℒ cumple
    ∀𝛼, 𝛼 ∈ ℒ ∧ |𝛼| ≥ 2 ⟹ ∃(𝑥, 𝑦, 𝑧) tales que (𝛼 = 𝑥𝑦𝑧 ∧ |𝑥𝑦| ≤ 2 ∧ |𝑦| ≥ 1 ∧ ∀𝑖, 𝑥𝑦𝑖 𝑧 ∈ ℒ).
 b. Demostrar que ℒ no es regular.




                                              2
~~~~
