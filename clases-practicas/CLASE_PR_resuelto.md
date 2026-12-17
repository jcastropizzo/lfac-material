# Clase práctica 07 — Ejercicios de recursión primitiva

[Enunciado en PDF](CLASE_PR.pdf) · [Transcripción](CLASE_PR.transcripcion.md) · [Resumen](CLASE_PR.resumen.md)

## Ejercicio 1 (pp. 6–12)

**a.** uno(x)=S(Z(x)). **b.** id=π₁¹. **c.** f₁=f∘(π₂²,π₁²), pues el primer argumento de f debe ser y y el segundo, x. Las tres construcciones usan solo iniciales y composición, considerando la hipótesis sobre f en c.

## Ejercicio 2 (pp. 15–18)

**a.** h(0)=0 y h(t+1)=t. Para todos los naturales h(x)=x∸1. **b.** h(x,0)=x+1 y el paso de t a t+1 suma t al acumulado. Aplicando inducción, h(x,y)=x+1+Σ desde i=0 hasta y−1 de i. La sumatoria vacía vale 0.

## Ejercicio 3 (pp. 26–41)

Conservar el par (fib(n),fib(n+1)). En la base es (0,1) y el paso es (u,v)↦(v,u+v). El constructor y ambos observadores de pares son PR. Definir por recursión primitiva la sucesión de códigos de pares y aplicar el primer observador.

## Ejercicio rotulado 488 (pp. 53–56)

Si pᵢ es el i-ésimo primo, el código de map_f(l) es el producto para 1≤i≤|l| de pᵢ elevado a f(l[i]). El exponente es PR por composición de f con la proyección de lista. La productoria acotada es PR. Con codificación por exponentes, si el resultado termina en cero esos ceros no se pueden recuperar como posiciones. Para conservar longitud exacta se puede usar la codificación alternativa de la [guía 07](../practicas-de-ejercicios/lf-g07_resuelto.md#ejercicio-12).
