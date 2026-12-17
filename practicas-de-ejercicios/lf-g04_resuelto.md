| 2f | 1*(λ⎮B(CB)*1*) con B=(0⎮00) y C=11 1* |# Guía 04 resuelta — Expresiones regulares

[Enunciado en PDF](lf-g04.pdf) · [Transcripción](lf-g04.transcripcion.md) · [Resumen](lf-g04.resumen.md)

Usamos λ para la cadena vacía, ∅ para el lenguaje vacío y | para la unión.

## Ejercicio 1

Resultado para los incisos pedidos de la [guía 02](lf-g02_resuelto.md). Sea U=(0|1), L la unión de todas las letras, D la de todos los dígitos, s=(+|−) como símbolos literales. El punto escrito en los reales es literal.

| Guía 02 | ER |
| --- | --- |
| 1a | (00)* |
| 1b | 1*(01*01*)* |
| 1c | 0*10*(10*10*)* |
| 2a | 010U* |
| 2b | U*010 |
| 2c | U*000U* |
| 2d | (1⎮01⎮001)*(λ⎮0⎮00) |
| 2e | (1⎮01⎮001)* 000 (λ⎮1(1⎮01⎮001)*(λ⎮0⎮00)) |
| 2f | (1⎮01(11*01)*11*⎮001(11*01)*11*)*(λ⎮0⎮00⎮(01⎮001)(11*01)*(λ⎮11*0⎮11*00)) |
| 3a | (L⎮guión)(L⎮D⎮guión)* |
| 3b | s D+ |
| 3c | (λ⎮s) D+ |
| 3d | s D+ punto D+ |
| 3e | (λ⎮s)(D+ punto D* ⎮ punto D+) |
| 3f | (λ⎮s)(D+ punto D* ⎮ punto D+)(λ⎮E(λ⎮s)D+) |

En 2e ningún cero puede tocar el bloque 000 marcado desde afuera. La expresión de 2f se obtiene separando las rachas de 0: cada racha es 0 o 00, y dos rachas consecutivas están separadas por al menos dos unos. Con B=(0|00), C=11 1*, la expresión es 1*(λ|B(CB)*1*). Si hubiera un solo 1 entre dos rachas aparecería 010.

## Ejercicio 2

| Inciso | Derivada simplificada |
| --- | --- |
| a | 0*1 |
| b | ∅ |
| c | b* ⎮ c |
| d | a*ba |
| e | a*ba |
| f | λ |

En f la primera derivada, por 0, es (1|λ). Derivar por 1 deja λ. En e, aunque a* sea anulable, el término adicional que deriva ba por a es vacío.

## Ejercicio 3

**a.** Sea R=(0|1)*01. Las derivadas alcanzables son R, R|1 y R|λ.

| Estado | 0 | 1 | ¿Final? |
| --- | --- | --- | --- |
| R (inicio) | R⎮1 | R | no |
| R⎮1 | R⎮1 | R⎮λ | no |
| R⎮λ | R⎮1 | R | sí |

**b.** El inicio deriva por a a b|λ y por b a b*. b|λ deriva por b a λ, b* deriva por b a sí mismo y toda transición no indicada va a ∅. Son finales b|λ, b* y λ. El estado ∅ es absorbente.

## Ejercicio 4

Sea Xᵢ el lenguaje aceptado empezando en i. Arden da la solución A*B de X=AX|B si λ∉A.

- **a.** X₀=(a|b)X₁, X₁=λ|aX₁|bX₀. Al sustituir, X₁=(a|b(a|b))* y X₀=(a|b)(a|b(a|b))*.
- **b.** X₁=aX₂|bX₃, X₂=λ|aX₁|bX₂, X₃=(a|b)X₂. Con C=a|b(a|b) resulta X₁=CX₂, X₂=(aC|b)* y X₁=C(aC|b)*.
- **c.** X₀=aX₁, X₁=aX₁|aX₂, X₂=λ|bX₂|aX₃, X₃=(a|b)X₃|bX₀. Entonces X₀=C b*(λ|a(a|b)*bX₀) con C=aa*a. La respuesta es (C b* a(a|b)*b)* C b*.

## Ejercicio 5

**a.** R⊆R* por la potencia 1. **b.** Ambos lados son la unión de las potencias positivas. **c.** Ambos lados son la unión de las potencias de exponente al menos 2. **d.** Aplanar cada concatenación de elementos de R*. La inclusión inversa toma un solo factor. **e.** Para cada n, R(SR)ⁿ=(RS)ⁿR por asociatividad. Tomar la unión en n.

## Ejercicio 6

**a.** R=a, λ solo pertenece a la izquierda. **b.** R=a, S=b, obtenemos ab y ba. **c.** R=a, aa≠a. **d.** R=a, S=b, T=c, la derecha contiene aa y la izquierda no.

## Ejercicio 7

Los cuatro estados visibles alcanzan algún final. Al reconocer prefijos pasan a ser todos finales. Desde el estado 1, los caminos que se pueden cortar en cualquier momento forman C=(cb)*(λ|c). Desde 3 el lenguaje es a*(λ|cC). Desde 0 se obtiene λ|aC|ba*(λ|cC). La expresión pedida es (aC|ba*(λ|cC))*.

## Ejercicio 8

(12|2)*(λ|1) describe las cadenas sin 11. Cada 1 no final obliga a un 2 y el último 1 se permite por separado. El complemento es (1|2)*11(1|2)*.

## Ejercicio 9

Dos rachas consecutivas de b deben estar separadas por al menos dos a. Una expresión es a*(λ|b+(aa a* b+)*a*).

## Ejercicio 10

Sea P(E) una ER para los prefijos. P(∅)=∅, P(λ)=λ y P(a)=λ|a. Para la unión, se unen los prefijos de cada rama. P(EF)=P(E)|E P(F) si F denota un lenguaje no vacío, y ∅ de lo contrario. El prefijo puede cortar antes o después de la frontera entre E y F. P(E*)=E*(λ|P(E)), ya que corta después de algunos factores completos o dentro de uno.

Para E=(aa|bb)* se obtiene (aa|bb)*(λ|a|b), porque los otros prefijos de aa o bb se pueden absorber como bloques completos.
