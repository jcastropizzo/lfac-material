# Guía 09 resuelta — Indecidibilidad

[Enunciado en PDF](lf-g09.pdf) · [Transcripción](lf-g09.transcripcion.md) · [Resumen](lf-g09.resumen.md)

Escribimos Φₑ(x) para la función unaria del programa de código e. Las reducciones que construyen programas usan un compilador efectivo de plantillas: se inserta un número en un programa fijo, se simula y se devuelve su código. El teorema del parámetro formaliza esta operación.

## Ejercicio 1

En cada caso se supone que el predicado dado es total computable. Se construye un programa D con código d y se evalúa en d.

- **a.** D(x) diverge si f₁(x,x)=1 y devuelve 0 si f₁(x,x)=0. En d, termina si y solo si su supuesto decisor dice que no termina.
- **b.** D(x) devuelve f₂(x,x), que es 0 o 1. Entonces D(d)=0 si y solo si f₂(d,d)=0. La definición de f₂ fuerza en ese caso 1, y viceversa.
- **c.** D(x)=1−f₃(x,x,0). En d, su salida es positiva si y solo si f₃(d,d,0)=0.
- **d.** Si f₄(x)=1, D(x) devuelve x. Si f₄(x)=0, devuelve x+1. Luego Φ_d(d)≠d exactamente cuando f₄(d)=0.

## Ejercicio 2

- **a.** f₁(x,y)=1−g₁(x,y).
- **b.** Sea c₀ código de la función constante 0. f₃(x,y,0)=g₂(x,c₀,y,0).
- **c.** f₄(x)=[g₃(x,x,x)>0].
- **d.** Sea c₁ código de la función constante 1. f₁(x,y)=g₄(c₁,x,y). Si x(y) termina, la composición da 1. Si diverge, la función hipotética da 0.

## Ejercicio 3

El argumento ingenuo g₃′(x,x,x) pierde el caso x=0. Dado x, construir efectivamente un programa Qₓ que en su entrada simule Φₓ(x). Si termina con valor distinto de x, devuelve 0. Si termina con valor igual a x, devuelve 1. Si diverge, Qₓ diverge. Entonces f₄(x)=g₃′(#Qₓ,0,1) para todo x, incluido cero.

## Ejercicio 4

Sea F(x)=Φₓ(x)+1 donde la simulación termina y diverja en otro caso. F es parcialmente computable. Si una extensión total computable G tuviera código g, Φ_g(g)=G(g) terminaría y F(g)=G(g)+1. La condición de extensión obliga G(g)=F(g), contradicción.

## Ejercicio 5

Es computable. La paridad de esa cantidad histórica, tal como se plantea en el ejercicio, es una proposición fija. Si es verdadera, la función es sucesor; si es falsa, es cero constante. La prueba existencial por casos no necesita identificar qué programa de los dos corresponde al mundo real.

## Ejercicio 6

**a. Verdadero.** Ejecutar el decisor; devolver 1 en caso positivo y divergir en caso negativo. Esto tiene S como dominio.

**b. Falso.** K={x:Φₓ(x)↓} es c.e. e indecidible. Si el complemento fuera computable, negarlo decidiría K.

**c. Falso.** Si K y su complemento fueran c.e., entrelazar sus dos reconocedores decidiría K, porque necesariamente termina uno.

## Ejercicio 7

| Inciso | PR | Computable | c.e. | co-c.e. |
| --- | --- | --- | --- | --- |
| a | No | No | Sí | No |
| b | No | No | Sí | No |
| c | No | No | No | Sí |
| d | No | No | No | Sí |
| e | Sí | Sí | Sí | Sí |
| f | No | No | Sí | No |

- **a.** Simular Φₓ(x) y comprobar la igualdad si termina. Dada una instancia HALT(e,u), generar el código j del programa que para entrada z simula Φₑ(u) y, si termina, devuelve 2z. Entonces j pertenece al conjunto exactamente cuando termina esa simulación.
- **b.** Simular Φₓ(1). Para reducir HALT(e,u), generar un programa que ignora su entrada, simula Φₑ(u) y termina solo si esta termina.
- **c.** El complemento tiene un testigo z>x donde el programa termina. Entrelazar las ejecuciones para todos esos z. Un programa construido desde (e,u) que primero simula Φₑ(u) y luego retorna 0 en cualquier entrada tiene dominio ℕ si la simulación termina y ∅ si no. Su código pertenece al conjunto exactamente en el caso negativo de HALT.
- **d.** El complemento se reconoce buscando z donde terminen ambas corridas y el primer resultado sea ≥ al segundo. Para indecidibilidad, tomar x como el código del programa constante 0 y construir y para que simule la instancia HALT y luego devuelva 0. Si termina hay un contraejemplo en cualquier entrada. Si diverge no hay dominio común.
- **e.** Computar Snap¹(x,y,t), aplicar el observador del contador de instrucciones y comparar con i. Ambas operaciones son PR.
- **f.** Enumerar t mediante el predicado PR de (e). El contador final, según la convención de la numeración de configuraciones, permite reconocer HALT: si el final se codifica con i=0, consultar f(x,y,0). Si el final se indica con el contador posterior a la última instrucción, computar ese i desde x. También se puede compilar un programa que ejecute una instrucción marcada si y solo si termina la simulación de la instancia HALT. La posibilidad de llegar a esa instrucción sigue siendo indecidible.

En los incisos a, b y f, ser también co-c.e. implicaría decidibilidad, y en c y d sucede lo mismo si fueran c.e.
