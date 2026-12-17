# Guía 06 resuelta — Gramáticas

[Enunciado en PDF](lf-g06.pdf) · [Transcripción](lf-g06.transcripcion.md) · [Resumen](lf-g06.resumen.md)

En una producción, λ es la palabra vacía. Para la jerarquía se usa tipo 1 no contractiva, con la excepción usual S→λ cuando S no aparece a la derecha.

## Ejercicio 1

| Inciso | Tipo de gramática | Lenguaje | Una derivación |
| --- | --- | --- | --- |
| a | 3 lineal a derecha | a*(a o b)(λ o a) | S⇒aS⇒aT⇒abU⇒aba |
| b | 2, combina linealidad a izquierda y a derecha | {bⁿa²ᵐb : n,m≥0} | S⇒bS⇒bTb⇒baaTb⇒baab |
| c | 2 | {aⁿbaⁿ : n≥0} | S⇒aSa⇒aba |
| d | 1 | {aⁿbⁿ : n≥1} | S⇒aTS⇒aTab⇒aaTb⇒aabb |
| e | 0, S→λ contrae y S aparece a la derecha | {w : |w|ₐ=|w|ᵦ} | S⇒SAB⇒AB⇒BA⇒bA⇒ba |
| f | 0, aaT→Tc contrae | (a*b c*)*c | S⇒TS⇒aTS⇒aaTS⇒TcS⇒bcS⇒bcc |

En (d), cada T cruza las a hacia la derecha y se convierte en b ante una b. Cada aplicación de aTS agrega una a y una futura b. En (e) se puede permutar A y B antes de terminalizar. En (f), las a se originan a la izquierda de su T. Por cada pareja de a que se contrae aparece una c detrás de ese T. Cuando T pasa a b, separa las partes de cada bloque. Para obtener aʳbcˢ alcanza con emitir r+2s letras a y contraer s parejas.

## Ejercicio 2

Una notación compacta para dar ambas gramáticas es especificar el grafo finito. Para la lineal a derecha convertir cada arista p —x→ q en P→xQ, marcar el inicio como símbolo inicial y agregar F→λ por cada final. Para la lineal a izquierda usar Q→Px por cada arista, agregar I→λ y un símbolo inicial nuevo S→F por cada final. Las producciones unitarias se pueden eliminar sustituyendo las alternativas de cada F.

- **a.** Estados 0 inicial, 1 y 2 final. Por a: 0→1, 1→2, 2→2. Por b: 0→0, 1→0, 2→2.
- **b.** 0 inicial y final, 1 pendiente de una letra, 2 final. 0 —a→ 0, 0 —b→ 1, 2 —b→ 1, 1 —a→ 2, 1 —b→ 2. Así se permiten a iniciales y luego pares que arrancan con b.
- **c.** Empezar en un estado final I. Para cada bloque interior (ab|ba)*bb, usar un estado B con bucles de dos letras ab y ba, y un estado auxiliar para ir por bb desde B a C. Desde I entrar en C con λ. Desde C entrar en B con λ o leer aa y volver a I. Eliminar aristas λ por clausura antes de aplicar las reglas anteriores. Así un bloque externo admite cero o más bloques interiores terminados en bb antes de aa.

## Ejercicio 3

Cada árbol se escribe como N(hijos). Un terminal aparece como hoja y λ señala una producción vacía. Las flechas en L y R desarrollan respectivamente el no terminal más a izquierda y más a derecha. En a–g y m solo hay un no terminal en cada paso, por lo que las dos secuencias coinciden.

| Inciso | Producciones | Palabra y derivación L=R | Árbol |
| --- | --- | --- | --- |
| a | S→aSb o λ | aabb, S⇒aSb⇒aaSbb⇒aabb | S(a,S(a,S(λ),b),b) |
| b | S→aSb o B, B→bB o b | abbb, S⇒aSb⇒aBb⇒abBb⇒abbb | S(a,S(B(b,B(b))),b) |
| c | S→aSb o A o B, A→aA o a, B→bB o b | aaab, S⇒aSb⇒aAb⇒aaAb⇒aaab | S(a,S(A(a,A(a))),b) |
| d | S→aSa o bSb o # | ab#ba, S⇒aSa⇒abSba⇒ab#ba | S(a,S(b,S(#),b),a) |
| e | S→aSa o bSb o λ | abba, S⇒aSa⇒abSba⇒abba | S(a,S(b,S(λ),b),a) |
| f | S→aSa o bSb o a o b o λ | ababa, S⇒aSa⇒abSba⇒ababa | S(a,S(b,S(a),b),a) |
| g | S→xSy para cada x,y∈{a,b}, o aTb o bTa, T→aT o bT o λ | aabb, S⇒aTb⇒aaTb⇒aabTb⇒aabb | S(a,T(a,T(b,T(λ))),b) |
| m | S→P o Q, P→aPbb o λ, Q→aaQc o λ | aabbbb, S⇒P⇒aPbb⇒aaPbbbb⇒aabbbb | S(P(a,P(a,P(λ),b,b),b,b)) |

En (g), los símbolos externos se retiran por parejas hasta exhibir una pareja discrepante. Entre esos dos símbolos puede quedar cualquier cadena.

Para **h**, E→aEbE o bEaE o λ. Un retorno del saldo a cero permite cortar luego del símbolo que neutraliza el primero. Palabra aabb. L: E⇒aEbE⇒aaEbEbE⇒aabEbE⇒aabbE⇒aabb. R: E⇒aEbE⇒aEb⇒aaEbEb⇒aaEbb⇒aabb. Árbol E(a,E(a,E(λ),b,E(λ)),b,E(λ)).

Para **i**, P→EaP o EaE, con E de h. Para **j**, J→P o N, con N→EbN o EbE. Una palabra de saldo positivo admite una factorización en bloques equilibrados separados por tantas a como el saldo final. Tomar las primeras llegadas a los niveles 1, 2, … hasta el saldo final prueba la factorización. Para i y j elegir aaaa. En i, L: P⇒EaP⇒aP⇒aEaP⇒aaP⇒aaEaP⇒aaaP⇒aaaEaE⇒aaaaE⇒aaaa. R: P⇒EaP⇒EaEaP⇒EaEaEaP⇒EaEaEaEaE⇒EaEaEaEa⇒EaEaEaa⇒EaEaaa⇒Eaaaa⇒aaaa. Árbol P(E(λ),a,P(E(λ),a,P(E(λ),a,P(E(λ),a,E(λ))))). Para j se antepone J⇒P y se envuelve el árbol en J.

Para **k**, F→aFaFbF o aFbFaF o bFaFaF o λ. Cada producción consume dos a y una b. Para una palabra de saldo cero con pesos +1 y −2, si empieza con b, las primeras llegadas a −1 y 0 separan dos a y tres bloques de saldo cero. Si empieza con a y el primer regreso a cero es por b desde +2, separar la primera a, la primera subida de +1 a +2, y ese b. Si cae a −1 antes de regresar a cero, separar la primera a, ese b y la primera a que devuelve el saldo a 0. Esto justifica la recursión. Para aaaabb:
- L: F⇒aFaFbF⇒aaFaFbFaFbF⇒aaaFbFaFbF⇒aaabFaFbF⇒aaabaFbF⇒aaababF⇒aaabab no corresponde a la palabra elegida. Un árbol directo para aaaabb usa el segundo F dentro de aFaFbF: F(a,F(λ),a,F(a,F(λ),a,F(λ),b,F(λ)),b,F(λ)).
- L según ese árbol: F⇒aFaFbF⇒aaFbF⇒aaaFaFbFbF⇒aaaaFbFbF⇒aaaabFbF⇒aaaabbF⇒aaaabb.
- R: F⇒aFaFbF⇒aFaFb⇒aFaaFaFbFb⇒aFaaFaFbb⇒aFaaFabb⇒aFaaabb⇒aaaabb.

Para **l**, Dₓᵧ→xDₓᵧy o X o Y, con X→xX o x, Y→yY o y. D genera exactamente los dos bloques de tamaños distintos. S→Dₐᵦ C o A Dᵦ𝑐, con A→aA o λ y C→cC o λ. Para aaab: L S⇒Dₐᵦ C⇒aDₐᵦbC⇒aXbC⇒aaXbC⇒aaabC⇒aaab. R S⇒Dₐᵦ C⇒Dₐᵦ⇒aDₐᵦb⇒aXb⇒aaXb⇒aaab. Árbol S(Dₐᵦ(a,Dₐᵦ(X(a,X(a))),b),C(λ)).

Para **n**, S→(S)S o λ. Palabra (()). L: S⇒(S)S⇒((S)S)S⇒(()S)S⇒(())S⇒(()). R: S⇒(S)S⇒(S)⇒((S)S)⇒((S))⇒(()). Árbol S('(',S('(',S(λ),')',S(λ)),')',S(λ)).

## Ejercicio 4

Renombrar los no terminales de los operandos para que queden disjuntos. Para **a–b**, un inicio nuevo produce n copias del inicio original, con λ si n=0. Para **c**, T→ST o λ. Para **d**, revertir el lado derecho de cada producción. Por inducción sobre árboles, el árbol reflejado produce la reversa. Para **e**, el nuevo inicio elige S₁ o S₂. Cada gramática construida sigue teniendo un único no terminal a la izquierda.

## Ejercicio 5

- **a.** A→a o xAy para cada x,y∈{a,b}. Para un centro b usar B con base b.
- **b.** S→AB o BA o O, con O→a o b o xOy para cada x,y. Un par de cadenas impares de longitudes 2i+1 y 2j+1 tiene sus centros a distancia i+j+1, que es la mitad del total. Si difieren, la palabra no es un cuadrado. Recíprocamente, cortá la palabra par justo después del primer factor impar centrado en un símbolo que difiera de su correspondiente en la segunda mitad.
- **c.** S→aSbb o A o D, A→aA o a, D→bbD o bb. El último bloque residual es positivo en exactamente uno de los lados.
- **d.** N→aA o bN o #. A→aA o bN1 o #. El inicio es N. A significa que la letra previa fue a. Cada transición A→bN1 agrega exactamente un 1 al final.

## Ejercicio 6

L→'[' ']' o '[' R ']'. R→E ':' '1' o E ',' R '1'. E→L o aPbB o bNaB. Para palabras planas, B→λ o aPbB o bNaB, P→λ o aPbP, N→λ o bNaN. Los tres no terminales de balance expresan respectivamente cualquier saldo final cero, saldo nunca negativo y saldo nunca positivo. En E solo se admiten palabras no vacías.

Árbol del ejemplo, en notación funcional y dejando los árboles de palabras balanceadas indicados por su descomposición en primeros retornos:

```text
L('[', R(E(abba = ab · ba), ',',
  R(E(L('[', R(E(ab), ',',
    R(E(baba = ba · ba), ':', '1'), '1'), ']')), ',',
    R(E(ba), ',', R(E(L('[', ']')), ':', '1'), '1'), '1'), '1'), ']')
```

Es único con esta gramática. En cada nivel de corchetes, las comas propias fijan la separación de elementos y la regla de balance elige el primer retorno a cero, que es único. Dentro de un tramo de un solo signo se repite el mismo argumento.

## Ejercicio 7

Una sintaxis con precedencia creciente ⇒, ∨, ∧ y operadores prefijos:

```text
F → D '⇒' F | D
D → D '∨' C | C
C → C '∧' U | U
U → '¬' U | '∀' V U | '∃' V U | '(' F ')' | P '(' Args ')'
P → p | q | r | s
Args → T | T ',' Args
T → V | c | d
V → x | y
```

La aridad es positiva por Args. Si se fija una aridad diferente para cada predicado, hay que fijar la longitud correspondiente de Args para ese símbolo.

## Ejercicio 8

**a.** Una gramática inicial es E→E+E o E−E o E*E o E/E o EE o (E) o id.

**b.** Para evitar ambigüedad, E→E+T o E−T o T, T→T*F o T/F o TF o F, F→(E) o id. La recursión izquierda fija asociatividad y los niveles fijan precedencia.

**c.** El árbol distingue los productos explícito e implícito. Se omiten los nodos unitarios:

```text
+(−(id₁, *( /(juxt(id₂,id₃),id₄),id₅)), id₆)
```

## Ejercicio 9

Numerar los id por orden. Escribimos q(c,t,e) para el nodo condicional.

**a.** Para α₁, los cinco árboles son:

```text
q(1,2,+(3,q(4,5,6)))
q(1,2,q(+(3,4),5,6))
q(q(1,2,+(3,4)),5,6)
q(+(q(1,2,3),4),5,6)
+(q(1,2,3),q(4,5,6))
```

Para α₂ hay uno, q(1,q(2,+(3,4),5),6). La regla ternaria impone que el segundo signo ? se cierre con el primer signo : en α₂.

**b.** E→A?E:E o A, A→A+F o F, F→id o (E). Esto deja para α₁ el segundo árbol de la lista y para α₂ su único árbol.

## Ejercicio 10

**a.** {aⁿbⁿcⁿ : n≥0}. Antes de terminalizar hay n a, n B y n c. Cada B cruza a a la derecha y se convierte al encontrar b o c. Los n B se pueden reagrupar entre todas las a y c y terminalizar desde el de más a la derecha.

**b.** {w : |w|ₐ=|w|ᵦ=|w|𝑐 y para todo prefijo u, |u|ᵦ≤|u|𝑐+1}. Tras borrar las A, se inicia con (BC)ⁿ. La única permutación entre B y C mueve C a la izquierda. Por lo tanto, la k-ésima B debe ocupar posición ≥2k−1 en la proyección. Esta condición también alcanza: desplazar sucesivamente las C a izquierda para conseguir, de izquierda a derecha, la secuencia B/C pedida. Las A pueden moverse en ambas direcciones con respecto a B y C, así que su colocación es libre.

**c.** {λ,aa,bb}. Solo S′ puede introducir terminales y lo hace en pares iguales. Las reglas con U los reubican. Se alcanza λ por S′⇒T y T#⇒λ. Para x∈{a,b}: S⇒S′#⇒xTx#⇒xTUx#⇒xT#x⇒xx.
