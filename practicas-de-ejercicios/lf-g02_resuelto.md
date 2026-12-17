# Guía 02 resuelta — Autómatas finitos

[Enunciado en PDF](lf-g02.pdf) · [Transcripción](lf-g02.transcripcion.md) · [Resumen](lf-g02.resumen.md)

Los conjuntos de estados que se dan por comprensión son finitos. Cualquier transición no especificada de un AFD va a un sumidero no final.

## Ejercicio 1

- **a.** Dos estados P e I. Se comienza y acepta en P. Cada 0 alterna el estado.
- **b.** El mismo control con bucle de 1 en ambos estados.
- **c.** Se comienza en P y se acepta en I. Cada 1 alterna el estado y cada 0 lo conserva.
- **d.** Producto de (b) y (c), con inicio (P,P) y único final (P,I). Cada símbolo cambia su paridad.
- **e.** Cinco residuos, inicio y final 0, y transición δ(r,d)=(2r+d) mod 5. Agregar un bit a la derecha duplica el valor y suma el bit. Si se exige una representación no vacía, se agrega un inicio no final que despacha el primer bit.

## Ejercicio 2

Para un conjunto de patrones, llamemos memoria al sufijo más largo de lo leído que sea un prefijo de algún patrón. Para actualizarla, se agrega el símbolo leído y se busca el nuevo sufijo. Si se completa un patrón se da aviso antes de reducir la memoria a un prefijo propio.

- **a.** Una cadena de transiciones 0, 1, 0 desde el inicio hasta un final absorbente. Toda divergencia temprana va a la trampa.
- **b.** Memorias λ, 0, 01, 010, con 010 final. Se conserva la memoria completa al cerrar el patrón.
- **c.** Contar ceros consecutivos hasta 3. Un 1 reinicia desde 0, excepto en 3, que es final absorbente.
- **d.** Complementar (c), que ya es completo.
- **e.** Guardar la racha de ceros, truncada en 2, y la cantidad de ocurrencias, truncada en 2. Cada 0 leído con racha 2 incrementa el contador de ocurrencias. El 1 corta la racha. Aceptar con exactamente una ocurrencia. En 0000 hay dos avisos.
- **f.** Usar los prefijos propios de 000 y 010 como memoria. Cualquier aviso va a una única trampa. Los demás estados aceptan.

## Ejercicio 3

Sea L la clase de letras, D la de dígitos y s un signo de + o −. Cada expresión describe caminos de un AFND-λ: concatenar fragmentos, ramificar con λ en una unión y volver al inicio con λ en un cierre. La construcción por subconjuntos da un AFD si se lo necesita.

| Inciso | Caminos aceptantes |
| --- | --- |
| a | (L o guión), seguido de (L o D o guión)* |
| b | s D+ |
| c | (λ o s) D+ |
| d | s D+ punto D+ |
| e | (λ o s) (D+ punto D* o punto D+) |
| f | Como e, seguido opcionalmente por E (λ o s) D+ |

Se exige al menos un dígito en la mantisa y otro en el exponente si este aparece.

## Ejercicio 4

- **a.** Completar el AFD y cambiar finales por no finales. Si la entrada es no determinista, determinizar primero. El resultado es AFD.
- **b.** Añadir un inicio final, una arista λ al inicio viejo y aristas λ desde cada final viejo al inicio viejo. Resultado AFND-λ con entrada de cualquier tipo.
- **c.** Invertir todas las aristas, poner un inicio nuevo con λ hacia los finales viejos y marcar como final al inicio viejo. Resultado AFND-λ.
- **d.** Conservar la función de transición y reemplazar los finales por todos los estados desde los que se alcanza un final viejo. Se conserva el tipo de determinismo de la entrada.
- **e.** Agregar un inicio nuevo con aristas λ a todos los estados alcanzables desde el inicio viejo. Se conservan los finales. Resultado AFND-λ.
- **f.** Combinar (e) y (d) sobre los conjuntos de alcanzables y coaccesibles del original. El prefijo descartado justifica el comienzo y el sufijo descartado justifica el final.
- **g.** En un AFD, marcar los finales desde los que no sale un camino no vacío hacia un final. Si la entrada es un AFND, se determiniza para que la existencia de una extensión se juzgue sobre todo el conjunto alcanzado.
- **h.** En un AFD, redirigir a trampa toda transición saliente de un final. Un camino que llega por primera vez a un final acepta si consumió toda la entrada. Si se parte de AFND, se determiniza.
- **i.** Concatenar con el AFD de Σ* mediante transiciones λ desde cada final. Alternativamente, en un AFD se vuelve absorbente cada final.

## Ejercicio 5

- **a.** AFND-λ con nuevo inicio que bifurca hacia las máquinas. También sirve el producto AFD con final de cualquiera de los componentes.
- **b.** Producto de AFDs completos con finales F₁×F₂. Un producto de AFNDs también funciona si se normalizan las λ o se agregan pasos λ independientes por componente.
- **c.** Desde cada final del primero, agregar λ al inicio del segundo. Inicial del primero y finales del segundo. Resultado AFND-λ.
- **d.** Intersecar con el complemento del segundo. Para el producto AFD, finales F₁×(Q₂∖F₂). Se necesita determinismo y completitud para complementar el segundo, y se pueden obtener de su AFND.

## Ejercicio 6

Cada paso consume un símbolo y el siguiente estado está determinado por ese símbolo y el estado actual.

- **a.** Inducción sobre la longitud. En λ el estado se conserva. Con entrada ax, el primer paso es único y aplica la hipótesis a x.
- **b.** Los pasos sobre α se pueden hacer dejando β al fondo de la entrada. Luego se encadenan los pasos sobre β.
- **c.** Elegir como q₁ el estado justo después de |α| pasos. Los restantes consumen β.
- **d.** La formulación impresa necesita una condición sobre r. En un AFD completo, existe un único r tal que se llega a (r,λ) en n pasos si y solo si n=|α|. Para un r arbitrario puede fallar la llegada aunque n sea correcto.
- **e.** Usar (b) por inducción en i. Para i=0 se usa reflexividad.

## Ejercicio 7

Guardar (paridad de b, pendiente de b después de a, último símbolo fue c), con inicio (par, no, no). Si hay b pendiente y se lee un símbolo distinto de b, ir a trampa. Al leer un símbolo válido, se alterna la paridad solo con b y se actualizan los demás componentes según el símbolo. Aceptar (par, no, no), incluido λ.

## Ejercicio 8

Inicio final sin grupo. Después de una primera letra, guardar (símbolo actual, paridad de longitud actual, paridad del grupo previo o ninguna). Repetir símbolo alterna la paridad actual. Cuando cambia el símbolo, comprobar si el grupo que se acaba de cerrar alterna con el previo y, si pasa, registrar su paridad e iniciar el nuevo grupo con longitud impar. Si no pasa, ir a trampa. Marcar como final todo estado donde el grupo actual alterna con el previo o donde todavía no hay previo. Así también se comprueba la última meseta.
