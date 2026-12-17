# Clase práctica 06 — Ejercicios de gramáticas

[Enunciado en PDF](Clase_Gramatica.pdf) · [Transcripción](Clase_Gramatica.transcripcion.md) · [Resumen](Clase_Gramatica.resumen.md)

## Ejercicios 1–3 (pp. 31–57)

1. S→aSb o λ. Cada expansión agrega una a a la izquierda y una b a la derecha. Hacer n expansiones produce aⁿbⁿ antes de cerrar.
2. S→AB, A→aA o a, B→aBb o λ. A genera un excedente positivo de a y B iguala los restantes bloques.
3. S→AC, A→aAb o λ, C→cCd o λ. Para abccdd, derivación izquierda S⇒AC⇒aAbC⇒abC⇒abcCd⇒abccCdd⇒abccdd. Derivación derecha S⇒AC⇒AcCd⇒AccCdd⇒Accdd⇒aAbccdd⇒abccdd. Árbol S(A(a,A(λ),b),C(c,C(c,C(λ),d),d)).

## Ejercicio 4 (pp. 58–77)

La gramática E→E+E o E×E o (E) o id genera el fragmento, pero id+id×id tiene dos árboles. Para respetar precedencia y asociatividad izquierda: E→E+T o T, T→T×F o F, F→(E) o id. Ahora la raíz operativa de id+id×id es +, con un producto a su derecha.

## Ejercicio 5 (pp. 78–90)

S→SS o (S) o λ genera paréntesis balanceados y tiene múltiples árboles, incluso para (). Usar S→(S)S o λ para obtener un árbol único. Para palabra no vacía, el cierre que empareja la primera apertura determina de forma única el bloque interno y el resto.

## Primer parcial 2018, ejercicio 4 (pp. 92–97)

Para {0ⁿ1²ᵐ : n≠m}, sea B→0B11 o λ, Z→0Z o 0, U→11U o 11 y S→ZB o BU. ZB fuerza más ceros y BU fuerza más pares de unos. Para 00001111: S⇒ZB⇒0ZB⇒00B⇒000B11⇒0000B1111⇒00001111.

## Ejemplo sensible al contexto (pp. 99–109)

S→aSBc o abc, cB→Bc, bB→bb. Las expansiones iniciales generan aⁿb(cB)ⁿ⁻¹c. Mover todas las B antes de las c y terminalizarlas ante b produce aⁿbⁿcⁿ. El orden de las terminales nunca se invierte, y para terminalizar una B tiene que llegar adyacente a una b. La gramática es no contractiva y usa lados izquierdos de más de un símbolo.
