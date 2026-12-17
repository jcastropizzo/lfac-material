# Guía 08 resuelta — Funciones computables

[Enunciado en PDF](lf-g08.pdf) · [Transcripción](lf-g08.transcripcion.md) · [Resumen](lf-g08.resumen.md)

En pseudocódigo, cada temporal introducido por una macro es fresco para ella y para los programas que contiene. En S++, los decrementos saturan en cero. Una macro que se ejecute varias veces reinicializa las variables privadas que usa.

## Ejercicio 1

- **a.** while V≠0 do { V-- }.
- **b.** Expandir k instrucciones V++, o pass si k=0.
- **c.** Componer (a) y (b).
- **d.** Copiar V₂ preservándolo. Si V₁ y V₂ son la misma variable, usar pass. Si son distintas, inicializar V₁ y T a 0. Mientras V₂≠0, decrementar V₂ e incrementar V₁ y T. Después, mientras T≠0, decrementar T e incrementar V₂.
- **e.** Para variables distintas, repetir el esquema de (d) manteniendo el valor inicial de V₁. Con aliasing V₁=V₂, copiar primero el operando a un temporal fresco y usarlo como fuente.
- **f.** A=V. Mientras A≠0, hacer A=0 y ejecutar P. Solo se entra una vez. A queda fresca respecto de P.
- **g.** Guardar A=V y B=1. En while A≠0 hacer A=0, B=0 y P₁. Después, en while B≠0 hacer B=0 y P₂. La rama depende del valor original de V.
- **h.** Inicializar T=1 y hacer while T≠0 do {pass}.
- **i.** Renombrar todas las variables de P a temporales frescos. Inicializar las que no son argumentos a 0. Copiar los valores V₁,…,Vₙ a las nuevas entradas antes de cambiar V. Ejecutar el cuerpo renombrado y copiar su salida a V. Si diverge, no se llega a la copia final.

## Ejercicio 2

**a.** Y=X₁, luego Y=Y+X₂, con macros de la sección anterior.

**b.** Una expansión que restaura ambas entradas y funciona aunque el mismo bloque se ejecute de nuevo:

```text
while Y != 0 do { Y-- }
while Z1 != 0 do { Z1-- }
while X1 != 0 do { X1--; Y++; Z1++ }
while Z1 != 0 do { Z1--; X1++ }
while X2 != 0 do { X2--; Y++; Z1++ }
while Z1 != 0 do { Z1--; X2++ }
```

Cada instrucción dentro de llaves puede ir en una línea separada. Z₁ ya volvió a 0 antes de reutilizarlo.

**c.** Ψ¹(x)=x porque X₂ empieza en cero. Ψ²(x₁,x₂)=x₁+x₂. Ψ³(x₁,x₂,x₃)=x₁+x₂ porque X₃ nunca se usa.

## Ejercicio 3

**a.** Cero, sucesor y proyección se implementan directamente. La composición ejecuta programas renombrados y pasa resultados a la función externa. Para recursión primitiva h(x̄,0)=f(x̄), h(x̄,t+1)=g(x̄,t,h(x̄,t)), copiar el argumento n a un contador restante, calcular el caso base, y aplicar el paso con índice t creciente mientras queden iteraciones. El invariante antes de cada paso es acumulador=h(x̄,t) y restante=n−t. Todos esos programas terminan por inducción en la construcción PR.

**b.** La potencia de la [guía 07](lf-g07_resuelto.md) es PR, luego computable por (a).

## Ejercicio 4

**a.** Evaluar el predicado en un temporal C usando la macro de llamada. Ejecutar while C≠0 do { P; C = r(x̄) }. El resultado se recalcula sobre el estado nuevo.

**b.** Evaluar en un temporal C y usar el if/else de 1g. Una rama puede alterar x̄ sin alterar la decisión ya tomada.

## Ejercicio 5

Recorrer las palabras con cabeza, cola y longitud. La guía remite al ejercicio 11 de la guía anterior, pero la codificación de palabras está en el ejercicio 13 de la versión provista.

- **a.** Contar ambas letras y comparar.
- **b.** Contar a iniciales y b posteriores, exigir que se agotó la palabra, n≥1 y n≤m.
- **c.** Igual con tres rachas consecutivas y n=m=k≥1.
- **d.** Comparar el código con su reversa.
- **e.** Rechazar longitud impar. Con h la mitad, comparar la letra i con la i+h para todo i<h. Incluye λ.
- **f.** Verificar que todos los símbolos son a y consultar el predicado PR primo(longitud).

En todos los casos se devuelve 1 si se cumplen las condiciones y 0 en otro caso. Se recorren cantidades acotadas por la longitud y todos los tests terminan.

## Ejercicios 6–7

**6.** Si x=3 devolver 1. Si x≥5 ejecutar loop. Para x∈{0,1,2,4} devolver 2x. Esto coincide con la rama parcial de h.

**7a.** Iniciar t=y e incrementar mientras r(x̄,t)=0. Si hay testigo alcanza al menor y lo devuelve, porque cada test individual termina. Si no lo hay, la búsqueda diverge. **7b.** Usar el predicado computable r(z,t)=[f(t)=z] y comenzar en 0. Sobreyectividad garantiza terminación e inyectividad garantiza que el resultado es la inversa.

## Ejercicio 8

Decodificar el árbol del programa. En cada nodo while, comprobar que el código de la variable de condición esté en la categoría de temporales Zᵢ y visitar el cuerpo. En las otras instrucciones se continúa. Con la codificación de la clase, cada nodo del código es observable por operaciones PR y los códigos de partes propias son menores que el de la instrucción compuesta. Se puede recorrer con una lista de trabajo o usar recursión por valores previos sobre códigos ≤x. El chequeo local de tags y la conjunción acotada son PR. Para códigos inválidos se conserva la convención de decodificación de la materia, o se devuelve 0 si aquella no les asigna programa.

## Ejercicio 9

En etapa t, usar Snap para simular hasta t pasos. Si se alcanzó una configuración final, leer su resultado. Cada etapa efectúa una cantidad finita de simulaciones.

- **a.** Simular x aplicado a y con cotas crecientes. Devolver 1 cuando termina.
- **b.** En etapa t, considerar entradas u≤t, cada una con cota t de pasos. Devolver 1 al primer caso que termine.
- **c.** Igual que b, exigiendo que el resultado sea y.
- **d.** En etapa t buscar un u≤t tal que y(u) termine en ≤t pasos, con resultado v, y x(v) termine también en ≤t pasos. No hace falta que v≤t: la cota limita los pasos y la enumeración de u.
  
Cualquier testigo finito se detecta en una etapa suficientemente grande. Si no hay testigo, el procedimiento diverge.

## Ejercicio 10

**a.** Si P termina para toda entrada en una cota polinomial de la longitud binaria, calcular una cota natural B(x) con operaciones PR y leer la salida de Snap después de B(x) pasos, reteniendo la primera configuración final. Admitir una convención de longitud en x=0 o usar una cota mayor PR, por ejemplo un polinomio de x+1 con coeficientes naturales que domine la cota original. Así f es PR.

Si «parcialmente computable en tiempo polinomial» significa que la cota se cumple solo cuando P termina, la conclusión de que f es PR no se sigue: una función PR es total. Un programa que devuelve 0 para x>0 y diverge en x=0 es un contraejemplo. Bajo esa lectura, la pertenencia al dominio sí es PR y también se puede construir una extensión PR total con valor convencional fuera del dominio.

**b.** Vale para cualquier cota PR computable a partir de x, incluidos exponenciales y torres de altura fija. Con totalización, vale el mismo matiz de (a).

**c.** En cualquier implementación de una función total computable que no sea PR, el tiempo carece de una cota superior PR en x. Si existiera tal cota, la simulación acotada anterior convertiría f en PR.
