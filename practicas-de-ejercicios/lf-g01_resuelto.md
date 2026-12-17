# Guía 01 resuelta — Lenguajes

[Enunciado en PDF](lf-g01.pdf) · [Transcripción](lf-g01.transcripcion.md) · [Resumen](lf-g01.resumen.md)

Usamos λ para la palabra vacía, Λ={λ} y ∅ para el lenguaje sin ninguna palabra.

## Ejercicios 1–4

1. Σ⁰=Λ, Σ¹={a,b}, Σ²={aa,ab,ba,bb}, Σ*=⋃ₙ≥₀Σⁿ, Σ+=Σ*∖Λ, |Σ|=2, |Σ⁰|=1.
2. En el orden impreso: falso, expresión mal tipada (⊆ compara conjuntos), falso, verdadero, falso, verdadero.
3. λ, abb, abbabb, abbabbabb, (abb)⁶, bba.
4. abb acb = abbacb, bca bba = bcabba, bca, bcabba, abb, acb, abbacb, abbabbacbacb.

## Ejercicio 5

**a.** |x(yα)|=|x|+|y|+|α|=2+|α|. **b.** La reversa permuta las posiciones y preserva su cantidad. **c.** Ambas longitudes suman |α|+1+|β|. **d.** Aplicar aditividad a αα. **e.** Al leer αβ desde el final se recorre primero β al revés y después α al revés. **f.** El índice i se transforma en n+1−i dos veces. **g.** Aplicar (e) a n factores iguales, incluido el caso n=0.

## Ejercicio 6

a. λ, ab, aabb.  
b. ab, aabb.  
c. ab, abb.  
d. a, aa, abb.  
e. ac(bab)³, tomando n=0, p=1, q=3.  
f. ∅, ninguna palabra tiene longitud 3 y longitud 0 a la vez.  
g. aa, abba.  
h. a, aba, abba.

## Ejercicio 7

a. {aⁿbⁿ : n≥1}.  
b. {a²ⁿbⁿ : n≥1}.  
c. {aⁿbcⁿ : n≥3}.

## Ejercicio 8

Sea C={aaaa,abc,bcaaa,bcbc} el producto ℒ₁ℒ₂.

| Inciso | Resultado |
| --- | --- |
| a | {a,aaa,bc} |
| b | {bc} |
| c | C |
| d | {a,bc} |
| e | {aaaaaaa,aaaabc,abcaaa,abcbc,bcaaaaaa,bcaaabc,bcbcaaa,bcbcbc} |
| f | {xy₁…yₖ : x∈{a,bc}, k≥1, yᵢ∈{aaa,bc}} |
| g | {x₁…xₖ : k≥1, xᵢ∈C} |
| h | {λ} ∪ resultado de g |
| i | C |
| j | ∅, por el carácter absorbente del lenguaje vacío en la concatenación |
| k | {a,cb} |
| l | {aaaa,cba,aaacb,cbcb} |

## Ejercicio 9

**a.** Σ+. **b.** Para Σ={a}, {aⁿ : n≥2}. Para Σ={a,b}, todas las de longitud al menos 2 y b. **c.** {λ}∪aΣ*. **d.** Para {a}, las potencias impares de a. Para {a,b}, agregar todas las palabras con alguna b. **e.** Para longitud N, una b en posición j cumple j−1>N−j si y solo si j>(N+1)/2. El complemento son las cadenas cuyas posiciones estrictamente posteriores a (N+1)/2 contienen exclusivamente a. Incluye λ.

## Ejercicio 10

- **a. Verdadero.** Inclusión reflexiva, literalmente L+⊆L+.
- **b. Falso.** Con L={λ}, L+=L*.
- **c. Verdadero.** Partir o juntar una lista de n+m factores tras el factor n.
- **d. Falso.** L={a}, n=0. λ∈L⁰ y λ∉L¹.
- **e–f. Verdadero.** Toda lista de n factores de L₁ es una lista de factores de L₂. La unión en n da (f).
- **g. Verdadero.** Aplanar listas finitas de concatenaciones. La inclusión inversa toma un elemento de L* como único factor.
- **h. Falso.** Para L={a}, λ está en L* pero no en (L+)+.
- **i. Verdadero.** Aplanar. La inclusión inversa usa L⊆L+ y monotonía de *.
- **j. Falso.** L₁={a}, L₂={b}. La izquierda contiene ab y la derecha no.
- **k. Falso.** L₁={a}, L₂={aa}. aa pertenece a ambos cierres, mientras que L₁∩L₂=∅.
- **l. Falso.** L={a}. a∈L*, a∉(L²)*.
- **m. Falso.** L={a}, L₂={b}. b está solo a la izquierda.
- **n. Verdadero.** La reversa invierte el orden de los n factores y cada factor se revierte. Para la inclusión inversa, aplicar nuevamente la reversa.
- **ñ. Verdadero.** Aplicar (n) a la unión en n.

## Ejercicio 11

**a–b.** Un sufijo de un sufijo es sufijo de la original. Una subcadena de una subcadena también es subcadena de la original. En sentido inverso, toda palabra es sufijo y subcadena de sí misma.

**c.** Si L₁≠∅, un sufijo de xy cae íntegramente dentro de y, o empieza en x y conserva y completo. Ambas construcciones producen sufijos de L₁L₂. Si L₁=∅ y L₂={a}, el lado izquierdo es ∅ y el derecho contiene a y λ. En general, el término Fin(L₂) solo se incluye cuando L₁≠∅.

**d–e.** Todo testigo de pertenencia a una unión pertenece al menos a uno de los operandos. Al tomar el prefijo o sufijo basta ese mismo testigo.

**f.** Las cuatro operaciones producen subcadenas de palabras de L. En sentido inverso, sea xyz una palabra de L con subcadena y. y es prefijo del sufijo yz, y sufijo del prefijo xy. También es subcadena de xy y de yz. Como y es prefijo y sufijo de sí misma, se obtiene la igualdad de los cuatro conjuntos.
