# Guía 03 resuelta — Lema de pumping para regulares

[Enunciado en PDF](lf-g03.pdf) · [Transcripción](lf-g03.transcripcion.md) · [Resumen](lf-g03.resumen.md)

Sea Δ(w)=|w|ₐ−|w|ᵦ. Para demostrar no regularidad por prefijos distinguibles, se exhiben infinitos prefijos tales que, para cada par distinto, algún mismo sufijo hace aceptar a uno y rechazar al otro. Dos prefijos así no pueden llegar al mismo estado de un AFD.

## Ejercicio 1

| Inciso | ¿Regular? | Construcción o demostración |
| --- | --- | --- |
| a | Sí | AFD con estado inicial separado y dos estados para paridad, aceptando solo una cantidad par positiva. ER (aa)+. |
| b | No | Con longitud de bombeo p, aᵖbᵖ obliga a bombear solo a. Reducir ese bloque quiebra la igualdad. |
| c | No | Elegir aᵖbaᵖ⁺¹. Bombear hacia abajo en el primer bloque rompe la suma respecto del último bloque. |
| d | Sí | Contar a consecutivas hasta 2, reiniciar con b y enviar una tercera a a trampa. |
| e | No | Intersecar con a*b* para obtener (b). |
| f | No | Su complemento en {a,b}* es (e). |
| g | No | aⁱ y aʲ con i<j se distinguen agregando bʲ. |
| h | No | aⁱb y aʲb se distinguen con aⁱ. |
| i | Sí | Dos estados de paridad, b no cambia nada, a alterna. |
| j | No | Para 1≤i<j, aⁱ y aʲ se distinguen con bⁱ⁻¹. Solo el primero acaba con diferencia dentro de [−1,1]. |
| k | Sí | Estados −1, 0, 1 y trampa. Sumar 1 con a y restar 1 con b. Todos salvo trampa aceptan. |
| l | Sí | Igual a (k), con solo 0 final. |
| m | No | aⁱ y aʲ con i<j se distinguen con bʲ. Esta vez acepta el segundo. |
| n | Sí | Para k>0, residuos módulo k. Si k=0 se interpreta divisibilidad como ∃t, n=0·t, de modo que el lenguaje es b*. |
| ñ | No | Intersecar con a*ba*b da exactamente {aⁿbaⁿb}. Una mitad tiene un b y termina en b. Los prefijos aⁱb se distinguen con aⁱb. |
| o | No | Intersecar con a*#a* da aⁱ#aʲ con j>i. Los prefijos aⁱ# y aʲ# con i<j se distinguen con aʲ. |
| p | No | Elegir 2ⁿ>p. Bombear una repetición extra suma entre 1 y p, quedando estrictamente entre 2ⁿ y 2ⁿ⁺¹. |
| q | No | Preimagen por x↦ba, y↦ab, restringida a x*y*, da {xⁱyʲ : i≤j}. Los bloques de dos letras determinan su origen. xⁱ y xʲ con i<j se distinguen con yⁱ. |
| r | No | Si fuera regular, su diferencia respecto del universo regular a*b* dejaría (b) regular. |
| s | No | Intersecar con a*b* da (r) ∪ {λ}. Quitar λ preserva regularidad. |
| t | No | Intersecar con a+b* elimina b*. Los prefijos aⁱ para i≥1 se distinguen con bⁱ⁺ᵏ. |
| u | No | El complemento relativo a a*b*c* es {aⁿbⁿcⁿ}. Los prefijos aⁱ se distinguen con bⁱcⁱ. |
| v | No | Intersecar con el regular de todas las aperturas seguidas por todos los cierres da el análogo de (b). |
| w | No | Preimagen por x↦ab, y↦a, restringida a x*y+, da xⁿyᵐ con m≥1 y m divisor de n. En (ab)ⁿaᵐ, el número de b fija n. Para 1≤i<j, yʲ distingue xⁱ de xʲ. |
| x | No | Intersecar con a+b* da aⁱbʲ con i≥1 y j≤i. Los prefijos aⁱ y aʲ con i<j se distinguen con bʲ. |

## Ejercicio 2

**a.** Si i es par y positivo, tomar y=aa al comienzo. Todo bombeo deja cantidad par de a. Si i=0, tomar y=b, que existe por la longitud mínima. Si i es impar, se tiene i>j y se toma y=a. Al bombear con cero copias la nueva cantidad i−1 es par. Con al menos una copia la cantidad sigue siendo mayor que j. En los tres casos se puede tomar x=λ y |xy|≤2.

**b.** Intersecar con el regular de cadenas aⁱbʲ donde i es impar. Queda la condición i>j. Para dos cantidades impares i<k, el sufijo bⁱ rechaza aⁱ y acepta aᵏ. Hay infinitos prefijos distinguibles. La condición de bombeo por sí sola no alcanza para demostrar regularidad.
