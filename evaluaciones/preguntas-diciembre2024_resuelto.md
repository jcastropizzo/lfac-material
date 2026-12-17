# Preguntas de examen final — diciembre de 2024 — desarrollo

[Enunciado en PDF](preguntas-diciembre2024.pdf) · [Transcripción](preguntas-diciembre2024.transcripcion.md) · [Resumen](preguntas-diciembre2024.resumen.md)

Las respuestas breves impresas en el original se justifican acá. Los casos que dependen de una convención se explicitan junto al ejercicio.

## 1. Equivalencia de expresiones regulares

Convertir ambas ER a AFD completos sobre el mismo alfabeto. Construir su producto con finales exclusivos: acepta si exactamente un componente acepta. Buscar por BFS un final alcanzable. Si no existe, los lenguajes son iguales. Si existe, el camino a ese final da una palabra de la diferencia simétrica.

## 2. Universalidad de un AF

**Algoritmo 1.** Determinizar, completar y complementar. Comprobar que el complemento esté vacío por alcanzabilidad. **Algoritmo 2.** Con n estados en el AF, probar todas las palabras de longitud menor que 2ⁿ, incluida λ, simulando el AF original para cada una. Si existe una palabra rechazada, una de longitud mínima atraviesa subconjuntos distintos en cada prefijo: ante una repetición se podría quitar el segmento entre ambas visitas y mantener el rechazo. Como hay a lo sumo 2ⁿ subconjuntos, la búsqueda acotada detecta cualquier contraejemplo. Este algoritmo no materializa un AFD ni usa un test de vacuidad.

## 3. Infinitud de un regular

Con un AFD, conservar solo los estados que sean alcanzables desde el inicial y desde los que se alcance un final. Hay infinitas palabras si y solo si ese subgrafo tiene un ciclo. Un ciclo consume al menos un símbolo y se puede recorrer arbitrariamente antes de seguir a un final. Sin ciclo hay una cota sobre la longitud aceptada.

## 4. Cantidad de AFD de dos estados

Con Q={q₀,q₁} etiquetado y AFD completo, hay 2⁴=16 tablas, porque hay cuatro pares estado–símbolo y dos destinos por par. Hay 4 conjuntos finales. Si el estado inicial está fijado, son 64. Si también se elige, hay 128. Si se cuentan hasta renombrado y se elige el inicial, son 64 porque el intercambio de nombres no fija el inicial.

## 5. Producto cartesiano

Sobre el alfabeto producto, usar estado (p,q) y δ((p,q),(a,b))=(δ₁(p,a),δ₂(q,b)). Aceptar F₁×F₂. Así se reconocen las parejas de igual longitud en representación sincronizada. Si se quieren todas las parejas, permitir un relleno ⊥ al final de cada componente. El estado guarda un bit por componente que indica si empezó su relleno y desde entonces su AFD queda congelado. Se rechaza una letra real después de ⊥ y se excluyen columnas (⊥,⊥) para una codificación canónica. La pareja (λ,λ) se codifica con λ. El producto usual sobre un alfabeto común que aplica el mismo símbolo a ambos componentes reconoce intersección.

## 6. Verdadero o falso sobre autómatas

1. **Verdadero** si se admiten estados inaccesibles: añadir tantos como se quiera a un AFD equivalente. Con la restricción de AFD mínimo, hay uno salvo renombres.
2. **Falso.** a*b*c* es regular y contiene el subconjunto {aⁿbⁿcⁿ}, que no es CFL.
3. **Falso.** El bombeo es necesario. Por ejemplo, la guía 03 exhibe una condición análoga para regulares que puede cumplirse sin regularidad, y en CFL también hay lenguajes bombeables no CFL. Un contraejemplo CFL explícito se da debajo.
4. **Verdadero.** Cada transición del AFD consume exactamente un símbolo.
5. **Falso.** Un APD puede tener pasos λ forzados. Por ejemplo, puede consumir a, pasar mediante λ a un final y aceptar en dos pasos.
6. **Verdadero** al entender Mᴿ como autómata para la reversa. Se invierten aristas, se inicia desde los finales viejos y el inicio viejo pasa a final. El AFND resultante sigue siendo regular, así como la intersección.

Para 6.3, un ejemplo es L={aⁱbʲcᵏdˡ : i=0 o j=k=l}. Si i>0 y la palabra tiene longitud al menos 2, bombear una a, permitiendo que i pase a cero. Si i=0 y la palabra tiene longitud al menos 2, bombear una letra de uno de los bloques presentes. En ambos casos sirve v de longitud 1, y=λ, en la notación uvxyz. La condición CFL se cumple con p=2. Sin embargo, intersectando con a b*c*d* y quitando la a inicial se obtiene {bⁿcⁿdⁿ}, que no es CFL. Quitar la a inicial es un cociente por una palabra fija, o equivale aquí al homomorfismo que borra a.

## 7. Universalidad de un APD

Aplicar la construcción de complemento para lenguajes determinísticos de la [teórica de APD](../clases-teoricas/teorica-APD.resumen.md), que trata transiciones λ y obliga a decidir tras consumir la entrada. Convertir el APD del complemento a GLC y comprobar vacuidad por marcado de no terminales generadores. L(P)=Σ* si y solo si el complemento es vacío.

## 8. Afirmaciones sobre computabilidad

1. **Verdadero.** Entrelazar reconocedores y aceptar cuando ambos aceptaron.
2. **Verdadero.** Fijada la convención de entrada de Ψ, usar el supuesto Halting computable para recorrer programas en orden creciente. Por cada programa que termina, ejecutarlo y cotejar su salida con s. Existe uno que imprime s, así que la búsqueda termina en el menor código.
3. **Verdadero.** Es la definición de lenguaje computable.
4. **Verdadero.** Para una palabra no vacía, hay finitas factorizaciones en piezas no vacías. Entrelazar el reconocimiento de las piezas de todas las factorizaciones. Aceptar si una se confirma entera. Aceptar λ de inmediato.
5. **Verdadero.** Mismo conjunto finito de factorizaciones usando decisores que terminan. Si ninguna sirve, rechazar.
6. **Verdadero.** Revertir la entrada y ejecutar el decisor de L.
7. **Verdadero.** Igual que 6 con un reconocedor. La reversa es una involución computable.
8. **Verdadero.** Dado un enumerador de un conjunto infinito, tomar un primer elemento y luego esperar uno estrictamente mayor que el anterior. Los seleccionados forman una sucesión estrictamente creciente no acotada. Dado x, iterar hasta obtener un valor ≥x y aceptar si es x.

## 9. Funciones parciales

1. **Falso.** Hay solo numerablemente muchos programas y no numerablemente muchas funciones totales ℕ→ℕ. Alternativamente, diagonalizar sobre la familia de programas que calculan funciones totales como argumento de existencia.
2. En el sentido de **enumeración efectiva por índices, verdadero**: recorrer los códigos de programas unarios da una numeración de todas las funciones parcialmente computables, con repeticiones y divergencia permitida. El término c.e. se aplica directamente a conjuntos de códigos. Una enumeración de programas no decide igualdad extensional ni garantiza que cada función aparezca solo una vez.

## 10. Clausura, árboles y decisión

1. **Verdadero.** El APD también es AP. Los CFL son cerrados por unión.
2. **Falso.** Intersecar {aⁿbⁿcᵐ} y {aᵐbⁿcⁿ}. Ambos son DCFL, la intersección no es CFL.
3. **Verdadero** con altura medida en aristas. En un camino raíz–hoja, cada tramo de |Vₙ|+1 no terminales repite uno. Si entre ambas apariciones no quedara ningún terminal a la izquierda aportado por hermanos del camino, esos hermanos podrían derivar λ y se obtendría recursión a izquierda. Al dividir el camino en tramos disjuntos, los aportes terminales de distintos tramos son disjuntos. Por lo tanto no puede haber |w|+1 tramos completos. Esto da altura < (|w|+1)(|Vₙ|+1).
4. **Falso.** Los palíndromos sobre dos símbolos sin separador forman un CFL no determinístico.
5. **Verdadero.** Construcción con un nuevo inicial final y aristas λ de reinicio.
6. **Falso.** Los DCFL no son cerrados por estrella. La [teórica, p. 24](../clases-teoricas/teorica-APD.pdf#page=24) da el DCFL L={aⁱbⁱaʲ : i,j≥1} ∪ {caⁱbʲaʲ : i,j≥1} ∪ {c}. Un APD elige qué rachas comparar según haya una c inicial. Al intersectar L* con cc a+b+a+, las dos c se pueden repartir entre los factores de dos maneras, dejando la unión de las dos comparaciones después de cc. Ese lenguaje residual no es DCFL, y los DCFL se preservan al intersectar con un regular y quitar un prefijo fijo.
7. **Verdadero.** Añadir un inicio S′→SS′ o λ.
8. **Verdadero.** Usar la diferencia simétrica y la prueba de vacuidad de 1.

## 11. Codeterminización

Para obtener un AF con a lo sumo una arista entrante por estado y símbolo, y un único final, reconocer primero Lᴿ invirtiendo el AF y determinizarlo. Invertir este último AFD: su único inicial se vuelve final, y sus finales se vuelven iniciales. Las aristas entrantes de la nueva máquina provienen de las aristas salientes deterministas del AFD. Se permiten varios iniciales o se añade un nuevo inicio con aristas λ a los iniciales obtenidos. La reversión doble preserva L.

## 12. Finitud de la intersección AFD–APD

Producto que guarda el estado del AFD y el del APD. Cada transición del APD que consume una letra también actualiza el AFD, mientras que un paso λ deja intacto ese componente. Se copia la operación de pila y se exigen ambos estados finales. Convertir el AP resultante a GLC y usar forma normal de Chomsky, descartando símbolos inútiles. La parte no vacía es infinita si y solo si el grafo de dependencias de la gramática útil tiene un ciclo: cada ciclo repite un no terminal y deja al menos un hermano que genera una palabra no vacía. Sin ciclos, la altura y la longitud quedan acotadas. La posible inclusión de λ no modifica la finitud.

## 13. Pertenencia por árboles acotados

Calcular H=(|w|+1)(|Vₙ|+1)−1. Enumerar todos los árboles de derivación de altura ≤H mediante expansión de producciones. Los lados derechos tienen longitud máxima finita y hay un número finito de reglas, así que la búsqueda es finita. Aceptar si un árbol completo tiene frente w, omitiendo hojas λ. Si w pertenece a L, la cota de 10.3 garantiza un árbol dentro de lo examinado.

## 14. Clausura de autómatas contadores

**a. Falso** para contadores no deterministas. En a*b*c*, aceptar n≠m o m≠k por una elección inicial. Cada rama compara dos rachas con un contador que guarda el excedente y que puede comprobar cero. Si el complemento fuera reconocible por contador, su intersección con a*b*c* también lo sería por producto con AFD, y sería {aⁿbⁿcⁿ}. Esto contradice que todo lenguaje de contador es CFL.

**b. Verdadero.** Una bifurcación λ inicial, con contador en cero, elige la máquina. El conjunto de estados es la unión disjunta de los dos controles.

**c. Falso.** Cada uno de {aⁿbⁿcᵐ} y {aᵐbⁿcⁿ} se reconoce comparando dos bloques. La intersección exige tres tamaños iguales y no es CFL.

## 15–16. Comparar un regular con un DCFL

Para **16**, R⊆L equivale a R∩Lᶜ=∅. Construir el APD para Lᶜ, combinarlo con un AFD para R y decidir vacuidad.

Para **15**, además decidir L⊆R con L∩Rᶜ=∅. El complemento de R se obtiene por AFD completo y se usa el mismo producto y test de vacuidad. La igualdad vale si se cumplen ambas inclusiones.

## 17. Autómatas de cola

Para reconocer aⁿbⁿcⁿ (n≥1), apilar en la cola una ficha A al leer cada a. En la fase b, retirar una A por cada b y encolar una B. En la fase c, retirar una B por cada c. Para implementar el centinela, colocarlo al final de las A al entrar en la fase b y rotarlo al fondo cuando ya se cambiaron todas las A por B. La primera c solo puede pasar si ya no queda una A en el frente. Aceptar tras consumir la entrada y agotar las fichas, comprobando el final con un centinela. Un control de fases valida el orden. Este lenguaje no es CFL.

La inclusión de los AP en el modelo de cola se obtiene simulando una pila. Guardar el tope al frente y un centinela al final. Para simular push(x), encolar x, rotar las fichas que preceden al centinela y por último mover el centinela al fondo. Esto deja x en el frente y preserva el resto. Pop retira el frente y se detecta el fondo con el centinela. El control finito guarda la fase de rotación y la operación de AP que está simulando.

## 18. Contadores y lenguajes regulares

**a.** Simular el AFD conservando el contador en cero. **b.** Reconocer aⁿbⁿ: incrementar por a, decrementar por b, prohibir un decremento con cero y una a después de la fase b, y aceptar con contador cero. El lenguaje no es regular por pumping.
