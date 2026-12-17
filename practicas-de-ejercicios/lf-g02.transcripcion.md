# Autómatas finitos — transcripción

[PDF original](lf-g02.pdf) · [Resumen](lf-g02.resumen.md)

La numeración corresponde a las páginas físicas del PDF. Se conserva la disposición del texto extraído. Para fórmulas, flechas, diagramas y anotaciones gráficas, consultá la página enlazada.

## Página 1

[Ver página en el PDF](lf-g02.pdf#page=1)

~~~~text
                    Lenguajes Formales, Autómatas y Computabilidad

                              Práctica 2: Autómatas ﬁnitos
                                    Versión del 10 de octubre de 2024



Ejercicio 1. Construir autómatas ﬁnitos para los siguientes lenguajes:
  a. Cadenas sobre Σ = {0} de longitud par.
  b. Cadenas sobre Σ = {0, 1} con cantidad par de ceros.
  c. Cadenas sobre Σ = {0, 1} con cantidad impar de unos.
  d. Cadenas sobre Σ = {0, 1} con cantidad par de ceros y cantidad impar de unos.
  e. Cadenas sobre Σ = {0, 1} que, interpretadas como un número binario, sean congruentes
     a cero módulo 5.¹

Ejercicio 2. Construir autómatas ﬁnitos para los siguientes lenguajes sobre Σ = {0, 1}:
  a. Cadenas que comiencen con 010.
  b. Cadenas que terminen con 010.
  c. Cadenas que contengan la subcadena 000.
  d. Cadenas que no contengan la subcadena 000.
  e. Cadenas que contengan la subcadena 000 exactamente una vez
     (la cadena 0000 no pertenece a este lenguaje).
  f. Cadenas que no contengan la subcadena 000 ni la 010.

Ejercicio 3. Construir autómatas ﬁnitos para los siguientes lenguajes:
  a. Identiﬁcadores de cualquier longitud que comiencen con una letra o guión y contengan
     letras, dígitos o guiones.
  b. Constantes enteras con signo.
  c. Constantes enteras con signo opcional.
  d. Constantes reales con signo. Ejemplos: +123.456, -55.0, +00.430.
  e. Constantes reales con signo opcional y partes enteras y fraccionarias opcionales. Ejem-
     plos: los anteriores más 123.456, -55., +.43.
  f. Constantes reales con notación exponencial opcional. Ejemplos: los anteriores más
     -55.E5, +.43E-6.




  ¹Pista: Pensar qué signiﬁca en términos aritméticos agregar un dígito al ﬁnal de un número binario, y cómo
afecta esto a la congruencia módulo 5.

                                                     1
~~~~

## Página 2

[Ver página en el PDF](lf-g02.pdf#page=2)

~~~~text
Lenguajes Formales, Autómatas y Computabilidad                          Práctica 2: Autómatas ﬁnitos


Ejercicio 4. Dado un autómata ﬁnito para ℒ, indicar cómo construir autómatas ﬁnitos para
los siguientes lenguajes. Indicar en cada caso si es necesario que el autómata de entrada sea
determinístico o no, y de qué tipo es el autómata resultante.
 a. ℒc , el complemento de ℒ.
 b. ℒ∗ , la clausura de Kleene de ℒ.
 c. ℒr , la reversa de ℒ.
 d. Ini(ℒ) = {𝛼 | ∃𝛽 tal que 𝛼𝛽 ∈ ℒ}, los preﬁjos de ℒ.
 e. Fin(ℒ) = {𝛼 | ∃𝛾 tal que 𝛾𝛼 ∈ ℒ}, los suﬁjos de ℒ.
  f. Sub(ℒ) = {𝛼 | ∃(𝛽, 𝛾) tales que 𝛾𝛼𝛽 ∈ ℒ}, las subcadenas de ℒ.
 g. Máx(ℒ) = {𝛼 ∈ ℒ | ∀𝜔 ∈ Σ+ , 𝛼𝜔 ∉ ℒ}, las cadenas maximales de ℒ.
 h. Mín(ℒ) = {𝛼 ∈ ℒ | ningún prefijo propio de 𝛼 pertenece a ℒ}, las cadenas minimales de
    ℒ. Es decir, Mín(ℒ) = {𝛼 ∈ ℒ | ∄(𝜔1 , 𝜔2 ) tales que 𝛼 = 𝜔1 𝜔2 ∧ 𝜔1 ∈ ℒ ∧ 𝜔2 ≠ 𝜆}.
  i. ℒ𝑇 = {𝛼 ∈ Σ∗ | ∃(𝜔1 ∈ ℒ, 𝜔2 ∈ Σ∗ ) tales que 𝛼 = 𝜔1 𝜔2 } = ℒ.Σ∗ .

Ejercicio 5. Dados autómatas ﬁnitos para ℒ1 y ℒ2 indicar cómo construir autómatas ﬁnitos
para los siguientes lenguajes, con las mismas consideraciones que en el ejercicio anterior:
 a. ℒ1 ∪ ℒ2                    b. ℒ1 ∩ ℒ2               c. ℒ1 .ℒ2                d. ℒ1 \ ℒ2

Ejercicio 6. Demostrar que para todo autómata ﬁnito determínistico su relación de transición
⊢ cumple:
                                ∗               ∗
 a. Determinismo: ((𝑞, 𝛼) ⊢ (𝑟, 𝜆) ∧ (𝑞, 𝛼) ⊢ (𝑠, 𝜆)) ⟹ 𝑟 = 𝑠
                                 ∗                  ∗                   ∗
 b. Concatenación: ((𝑞, 𝛼) ⊢ (𝑞1 , 𝜆) ∧ (𝑞1 , 𝛽) ⊢ (𝑟, 𝜆)) ⟹ (𝑞, 𝛼𝛽) ⊢ (𝑟, 𝜆)
                                            ∗                       ∗               ∗
 c. Siempre toma un estado: (𝑞, 𝛼𝛽) ⊢ (𝑟, 𝜆) ⟹ ∃𝑞1 ((𝑞, 𝛼) ⊢ (𝑞1 , 𝜆) ∧ (𝑞1 , 𝛽) ⊢ (𝑟, 𝜆))
                       𝑛
 d. Linealidad: (𝑞, 𝛼) ⊢ (𝑟, 𝜆) ⟺ |𝛼| = 𝑛
                           ∗                            ∗
 e. Invariancia: (𝑞, 𝛼) ⊢ (𝑞, 𝜆) ⟹ ∀𝑖 ∈ ℕ((𝑞, 𝛼𝑖 ) ⊢ (𝑞, 𝜆))

Ejercicio 7. Dar un autómata ﬁnito determinístico que acepte todas las cadenas sobre el
alfabeto {𝑎, 𝑏, 𝑐} que cumplan simultáneamente las siguientes reglas:
 a. Cada 𝑎 debe estar seguida inmediatamente de una 𝑏.
 b. La cantidad de 𝑏 debe ser par.
 c. La cadena no debe terminar en 𝑐.

Ejercicio 8. Decimos que una subcadena de otra cadena es un grupo de repetición (o meseta)
si todos sus símbolos son iguales y ninguno de los símbolos adyacentes a ella coincide con los
que la forman. Por ejemplo, en la palabra 𝑎𝑎𝑎𝑏𝑏𝑏𝑏𝑎𝑎𝑎 hay tres grupos de repetición (𝑎𝑎𝑎, 𝑏𝑏𝑏
𝑏 y 𝑎𝑎𝑎).
Se considera el lenguaje ℒ sobre el alfabeto {𝑎, 𝑏} formado por las cadenas en las que, si
existen grupos de repetición, su longitud es alternativamente par e impar. Es decir, la palabra
𝑎𝑎𝑏𝑏𝑏𝑎𝑎𝑎𝑎𝑏 pertenece al lenguaje ℒ, ya que esta formada por cuatro grupos de repetición de
longitudes 2, 3, 4 y 1, mientras que la palabra 𝑏𝑏𝑎𝑎 no pertenece, al estar formada por dos
grupos de repetición de longitudes 2 y 2.
Dar un autómata ﬁnito que acepte ℒ.



                                                    2
~~~~
