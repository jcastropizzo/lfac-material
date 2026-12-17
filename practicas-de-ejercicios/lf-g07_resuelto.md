# Guía 07 resuelta — Funciones primitivas recursivas

[Enunciado en PDF](lf-g07.pdf) · [Transcripción](lf-g07.transcripcion.md) · [Resumen](lf-g07.resumen.md)

Escribimos S para sucesor, Z para cero, π para proyección y x∸y para resta truncada. Usamos PR para «primitiva recursiva».

## Ejercicios 1–3

**1.** La constante k es S compuesta k veces con Z. Para k=0 se usa Z.

**2.** En cada fila la primera ecuación da el caso base y la segunda el paso:

| Inciso | Base | Paso o composición |
| --- | --- | --- |
| a | suma(x,0)=x | suma(x,y+1)=S(suma(x,y)) |
| b | prod(x,0)=0 | prod(x,y+1)=suma(prod(x,y),x) |
| c | pot(x,0)=1 | pot(x,y+1)=prod(pot(x,y),x) |
| d | torre(x,0)=1 | torre(x,y+1)=pot(x,torre(x,y)) |
| e | pred(0)=0 | pred(y+1)=y |
| f | dif(x,0)=x | dif(x,y+1)=pred(dif(x,y)) |
| g | — | max(x,y)=y+(x∸y) |
| h | — | min(x,y)=x∸(x∸y) |

**3.** La suma y el producto acotados tienen base f(0,x̄). El paso, de y a y+1, combina el acumulador con f(y+1,x̄) mediante suma o producto. Por tanto se obtienen por recursión primitiva.

## Ejercicios 4–6

**4.** Definir isZero(0)=1, isZero(n+1)=0. x≤y equivale a isZero(x∸y), x≥y a isZero(y∸x), y la igualdad al producto de ambas. La desigualdad es 1∸eq. Para x<y usar S(x)≤y y para x>y, S(y)≤x.

**5.** ¬p=1∸p, p∧q=pq, p∨q=1∸((1∸p)(1∸q)). Cada ecuación evalúa correctamente los cuatro casos booleanos.

**6.** h=Σᵢ pᵢfᵢ + g∏ᵢ(1∸pᵢ). Por disjunción a lo sumo un sumando de la izquierda sobrevive. Cuando ninguno se activa, el producto vale 1.

## Ejercicios 7–8

**7a.** par(0)=1 y par(n+1)=1∸par(n). **7b.** mitad(0)=0 y mitad(n+1)=mitad(n)+(1∸par(n)). **7c.** En el paso de s a s+1, con acumulador v=h(x̄,s), si s es par se usa g₁(x̄,mitad(s),v). En el caso impar se usa g₂(x̄,mitad(s),v). Es una definición por casos con base f.

**8.** Sea R(t)=[y≤t]p(x̄,t). Sea C(a,b)=Σ desde t=0 hasta b de [a≤t]p(x̄,t), con C(a,b)=0 cuando a>b ya implícito en el indicador.

- **a.** cantidad=C(y,z).
- **b.** todos=[C(y,z)=Σₜ₌₀ᶻ[y≤t]], verdadero si el intervalo está vacío.
- **c.** alguno=[C(y,z)>0].
- **d.** mínimo=Σₜ₌₀ᶻ t R(t) [t=0 o C(y,t∸1)=0]. Para t>0 se exigen cero testigos previos.
- **e.** máximo=Σₜ₌₀ᶻ t R(t) [C(t+1,z)=0].
- **f.** Si C(y,z)=1, retornar Σₜ₌₀ᶻ tR(t), que es el testigo único, aunque sea 0. En otro caso retornar z+1.

## Ejercicio 9

- **a.** Con y>0, buscar el mayor q≤x con qy≤x. Con y=0 devolver 0.
- **b.** resto=x∸(y·cociente(x,y)). También respeta la convención para y=0.
- **c.** Para x>0, divide(x,y)=[resto(y,x)=0]. Para x=0, usando ∃k, xk=y, solo divide a 0.
- **d.** x≥2 y no hay divisor d con 2≤d<x. Se comprueba con un producto o una búsqueda acotada.
- **e.** Para x≥1 buscar el mayor r≤y con rˣ≤y. Si x=0 devolver 0.
- **f.** Con índices x≥1, elegir el primo p dentro de una cota PR para el cual exactamente x primos positivos son ≤p. Una cota es B(1)=2, B(n+1)=B(n)!+1. Un divisor primo de B(n)!+1 es mayor que B(n), así que por inducción hay al menos n primos hasta B(n). La función se totaliza con un valor convencional en x=0.

## Ejercicios 10–11

**10.** Sea z el código y N=z+1. l(z) es el mayor k≤N tal que 2ᵏ divide N. Entonces r(z)=⌊(N/2ˡ⁽ᶻ⁾∸1)/2⌋. El cociente interior es exacto porque se quitó toda potencia de 2.

**11.** Mantener el par codificado P(0)=⟨0,1⟩. P(n+1)=⟨r(P(n)),l(P(n))+r(P(n))⟩. Por inducción P(n)=⟨fib(n),fib(n+1)⟩ y fib=l∘P.

## Ejercicio 12

**a.** Por factorización única, los exponentes de primos son únicos. La longitud canónica es el último índice con exponente positivo. Incluir la secuencia vacía da el código 1.

**b.** Para N≥1, el exponente de pᵢ se calcula como el mayor k≤N con pᵢᵏ∣N. La longitud es el mayor i≤N con exponente positivo, o 0 si no hay. El observador retorna ese exponente para i≥1. La creación es 2ˣ, con [0]=1, que coincide con la lista vacía bajo esta codificación. Concat se obtiene multiplicando el primer código por el producto de p elevado a los exponentes del segundo, desplazando sus índices por la longitud del primero. Sub toma el mismo producto con los índices trasladados para que comiencen en 1. Si el último exponente es cero, la forma canónica pierde esos ceros finales. En el código inválido 0 se pueden definir longitud y observador como 0.

**c.** Definir código([])=0 y código(x::xs)=1+⟨x,código(xs)⟩. Para todo código positivo, la cola decodificada es estrictamente menor que el código, por lo que el desarmado termina y es inverso a la codificación. Los observadores usan iteración acotada del operador cola, extendido con cola(0)=0. La longitud es el menor t≤N con colaᵗ(N)=0. El constructor [x] da 1+⟨x,0⟩. Para concatenar, plegar el primer código desde el último índice hacia el primero, usando como acumulador el segundo código. Para subsecuencia, plegar solo el intervalo pedido, con acumulador cero. La cantidad de pasos está acotada por los códigos o longitudes de entrada.

## Ejercicio 13

**a.** Para b=|Σ|≥1, usar ρ(λ)=0 y ρ(xw)=#Σ(x)+bρ(w). Para n>0 la división de n−1 entre b da cola(n)=⌊(n−1)/b⌋ y cabeza(n)=1+((n−1) mod b). Para n=0 ambas valen 0. Cada cola reduce estrictamente n, incluso para b=1. Esto prueba la biyección. La longitud es la primera iteración acotada que llega a cero. Concatenar iterando sobre los símbolos del primer operando desde el final y anteponiéndolos al segundo. Revertir recorriendo desde la cabeza y anteponiendo a un acumulador inicialmente vacío. Son recursiones acotadas con composición de constructores y observadores PR. Si se admite Σ=∅, su conjunto de palabras solo tiene λ y no hay biyección con ℕ.

**b.** Recorrer el código con cabeza y cola. Alternar el bit de paridad al ver a. El acumulador inicial indica «par». Después de a lo sumo n iteraciones la entrada se agotó, y los pasos posteriores con código 0 conservan el resultado.

## Ejercicio 14

**a.** Σ y Q son finitos. Definir δ̃ por casos sobre (x,y) en cada par válido, devolviendo el código #Q(δ(q,s)). Fuera de la tabla vale 0. Igualdad, conjunción y selección finita son PR.

**b.** En un acumulador, guardar el estado y el código del sufijo restante. Repetir tantas veces como indique la longitud codificada. En cada paso, actualizar con δ̃ y quitar la cabeza. El resultado es final si su código aparece en la tabla finita F.

## Ejercicio 15

Usar la codificación de listas que distingue ceros finales.

**a.** Localizar por búsqueda acotada la primera posición con un símbolo de Vₙ. Por cada producción con ese lado izquierdo, construir prefijo + lado derecho + sufijo. La tabla de producciones es finita, los trozos se extraen con observadores PR y, si no hay variable, se devuelve la lista vacía.

**b.** sent(0) contiene solo el código de S. Para el paso, recorrer la lista representada, aplicar step a cada elemento y concatenar. Si se quieren formas sin repeticiones, eliminarlas por comparación y recorridos acotados. Las operaciones son PR.

**c.** De hecho, se puede decidir PR para cualquier GLC fija. Convertirla una vez en forma normal de Chomsky y tratar λ por separado. Para w de largo n, construir la tabla de CYK de los triples (A,i,j), con 0≤i<j≤n. Para tramos unitarios consultar A→a. Para cada tramo mayor enumerar los cortes internos k y las producciones A→BC y consultar las dos entradas ya computadas de longitudes inferiores. Cada bucle está acotado por n o por el tamaño fijo de la gramática. La entrada (S,0,n) decide pertenencia. La sugerencia de contar terminales tras k|Vₙ| pasos, sin hipótesis adicional, falla por reglas anulables. Por ejemplo S→AAAAa, A→λ permite dos pasos sin dejar un terminal al comienzo.
