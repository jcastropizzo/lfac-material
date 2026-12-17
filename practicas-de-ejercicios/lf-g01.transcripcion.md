# Lenguajes — transcripción

[PDF original](lf-g01.pdf) · [Resumen](lf-g01.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g01.pdf#page=1)

~~~~text
                   Lenguajes Formales, Autómatas y Computabilidad

                                      Práctica 1: Lenguajes
                                      Versión del 28 de agosto de 2024



Ejercicio 1. Sea Σ = {𝑎, 𝑏} un alfabeto. Hallar:
                               Σ0 ,     Σ1 ,    Σ2 ,     Σ∗ , Σ+ , |Σ|, |Σ0 |

(|𝐴| indica la cantidad de elementos de 𝐴).

Ejercicio 2. Decidir si, dado Σ = {𝑎, 𝑏}, vale:
                    𝜆 ∈ Σ,     𝜆 ⊆ Σ,      𝜆 ∈ Σ+ ,          𝜆 ∈ Σ∗ , Σ0 = 𝜆, Σ0 = {𝜆}

Ejercicio 3. Sea 𝛼 = 𝑎𝑏𝑏 una cadena. Calcular:
                        𝛼0 , 𝛼1 , 𝛼2 ,     𝛼3 ,     ∏𝑘=0,…,3 𝛼𝑘 = 𝛼0 .𝛼1 .𝛼2 .𝛼3 ,   𝛼r

Ejercicio 4. Sean las cadenas 𝛼 = 𝑎𝑏𝑏 y 𝛽 = 𝑎𝑐𝑏. Calcular:
                        𝛼𝛽,   (𝛼𝛽)r ,    𝛽r ,     𝛽 r 𝛼r ,   𝜆𝛼,   𝜆𝛽, 𝛼𝜆𝛽,   𝛼2 𝜆3 𝛽 2

Ejercicio 5. Dado un alfabeto Σ, sean 𝑥, 𝑦 ∈ Σ y 𝛼, 𝛽 ∈ Σ∗ . Demostrar que:
 a. |𝑥.(𝑦.𝛼)| = 2 + |𝛼|
  b. |𝛼𝑟 | = |𝛼|
  c. |𝛼𝑥𝛽| = |𝑥𝛼𝛽|
 d. |𝛼.𝛼| = 2|𝛼|
  e. (𝛼.𝛽)r = 𝛽 r .𝛼r
  f. (𝛼r )r = 𝛼
  g. (𝛼𝑟 )𝑛 = (𝛼𝑛 )r
(|𝛼| indica la longitud de la cadena 𝛼).

Ejercicio 6. Dar ejemplos de cadenas que pertenezcan a los siguientes lenguajes:
 a. ℒ = {𝑎𝑛 𝑏𝑛 | 𝑛 ≥ 0}
  b. ℒ = {𝑎𝑛 𝑏𝑛 | 𝑛 ≥ 1}
  c. ℒ = {𝑎𝑛 𝑏𝑚 | 𝑛 ≥ 1 ∧ 𝑚 ≥ 1}
 d. ℒ = {𝑎𝑛 𝑏𝑚 | 𝑛 ≥ 1 ∧ 𝑚 ≥ 0}
  e. ℒ = {𝑎𝑛 (𝑎𝑐)𝑝 (𝑏𝑎𝑏)𝑞 | 𝑛 ≥ 0 ∧ 𝑞 = 𝑝 + 2 ∧ 𝑝 ≥ 1}
  f. ℒ = {𝑎, 𝑏}3 ∩ Λ
  g. ℒ = {𝛼𝛼r | 𝛼 ∈ {𝑎, 𝑏}+ }
 h. ℒ = {𝛼 ∈ {𝑎, 𝑏}+ | 𝛼 = 𝛼𝑟 }



                                                             1
~~~~

## Página 2

[Ver página en el PDF](lf-g01.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                               Práctica 1: Lenguajes


Ejercicio 7. Deﬁnir por comprensión los siguientes lenguajes:
 a. ℒ1 = {𝑎𝑏, 𝑎𝑎𝑏𝑏, 𝑎𝑎𝑎𝑏𝑏𝑏, …}
 b. ℒ2 = {𝑎𝑎𝑏, 𝑎𝑎𝑎𝑎𝑏𝑏, 𝑎𝑎𝑎𝑎𝑎𝑎𝑏𝑏𝑏, …}
 c. ℒ3 = {𝑎𝑎𝑎𝑏𝑐𝑐𝑐, 𝑎𝑎𝑎𝑎𝑏𝑐𝑐𝑐𝑐, 𝑎𝑎𝑎𝑎𝑎𝑏𝑐𝑐𝑐𝑐𝑐, …}
(donde el «crecimiento» en la cantidad de cada símbolo es lineal en cada caso).

Ejercicio 8. Dados ℒ1 = {𝑎, 𝑏𝑐}, ℒ2 = {𝑎𝑎𝑎, 𝑏𝑐}, y siendo Λ = {𝜆}, calcular:
 a. ℒ1 ∪ ℒ2                d. ℒ1 .(ℒ2 )0             g. (ℒ1 .ℒ2 )+             j. ℒ1 ⌀ℒ2
                                       2                          ∗
 b. ℒ1 ∩ ℒ2                e. ℒ1 .(ℒ2 )              h. (ℒ1 .ℒ2 )              k. (ℒ1 )r
 c. ℒ1 .ℒ2                 f. ℒ1 .(ℒ2 )+             i. ℒ1 .Λ.ℒ2               l. (ℒ1 .ℒ2 )r

Ejercicio 9. Determinar el complemento de los siguientes lenguajes, considerando los alfabe-
tos indicados en cada caso.
 a. ℒ = Λ para Σ = {𝑎, 𝑏}
 b. ℒ = {𝜆, 𝑎} para Σ = {𝑎} y Σ = {𝑎, 𝑏}
 c. ℒ = {𝑏𝛼 | 𝛼 ∈ {𝑎, 𝑏}∗ } para Σ = {𝑎, 𝑏}
 d. ℒ = {𝑎2𝑛 | 𝑛 ≥ 0} para Σ = {𝑎} y Σ = {𝑎, 𝑏}
 e. ℒ = {𝛼1 𝑏𝛼2 | 𝛼1 , 𝛼2 ∈ {𝑎, 𝑏}∗ ∧ |𝛼1 | > |𝛼2 |} para Σ = {𝑎, 𝑏}

Ejercicio 10. Sea ℒ, ℒ1 , ℒ2 lenguajes cualesquiera. Determinar si las siguientes aﬁrmaciones
son verdaderas o falsas. Si son verdaderas, demostrarlas. Si no, dar un contraejemplo.
                                                              ∗
  a. ℒ+ ⊆ ℒ+ .                                        i. (ℒ+ ) = ℒ∗
  b. ℒ+ ⊊ ℒ∗                                          j. (ℒ1 ∪ ℒ2 )∗ = (ℒ1 )∗ ∪ (ℒ2 )∗
  c. ℒ𝑛 ℒ𝑚 = ℒ𝑛+𝑚 para todo 𝑛, 𝑚 ≥ 0                  k. (ℒ1 ∩ ℒ2 )∗ = (ℒ1 )∗ ∩ (ℒ2 )∗
                                                              ∗
  d. ℒ𝑛 ⊆ ℒ𝑛+1 para todo 𝑛 ≥ 0                        l. (ℒ2 ) = ℒ∗
  e. ℒ1 ⊆ ℒ2 , 𝑛 ≥ 0 ⟹ (ℒ1 )𝑛 ⊆ (ℒ2 )𝑛               m. (ℒ ∪ ℒ2 )∗ = ℒ∗
  f. ℒ1 ⊆ ℒ2 ⟹ (ℒ1 )∗ ⊆ (ℒ2 )∗                       n. (ℒ𝑛 )r = (ℒr )𝑛 para todo 𝑛 ≥ 0
  g. (ℒ∗ )∗ = ℒ∗                                     ñ. (ℒ∗ )r = (ℒr )∗
          +
  h. (ℒ+ ) = ℒ∗

Ejercicio 11. Siendo:
 • Sub(ℒ): subcadenas del lenguaje ℒ.
 • Ini(ℒ): subcadenas iniciales (preﬁjos) del lenguaje ℒ.
 • Fin(ℒ): subcadenas ﬁnales (suﬁjos) del lenguaje ℒ.
Demostrar que, si ℒ1 y ℒ2 son lenguajes:
 a. Fin(Fin(ℒ1 )) = Fin(ℒ1 )
 b. Sub(Sub(ℒ1 )) = Sub(ℒ1 )
 c. Fin(ℒ1 ℒ2 ) = Fin(ℒ2 ) ∪ Fin(ℒ1 )ℒ2
 d. Ini(ℒ1 ∪ ℒ2 ) = Ini(ℒ1 ) ∪ Ini(ℒ2 )
 e. Fin(ℒ1 ∪ ℒ2 ) = Fin(ℒ1 ) ∪ Fin(ℒ2 )
  f. Ini(Sub(ℒ1 )) = Sub(Ini(ℒ1 )) = Fin(Sub(ℒ1 )) = Sub(Fin(ℒ1 )) = Sub(ℒ1 )

                                                2
~~~~
