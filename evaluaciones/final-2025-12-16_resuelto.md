# Final de LFAC · 2025-12-16 · desarrollo de estudio

[Enunciado reformulado](final-2025-12-16.enunciado.md) · [Foto original](https://www.cubawiki.com.ar/images/0/0a/Final_del_21-12-25_%28LFAC%29.jpeg)

Resoluciones de estudio, no oficiales.

## 1. Minimización y sincronización

Primero descartar estados inalcanzables. Si w sincronizaba todos los estados, en particular sincroniza a los alcanzables, y el resultado de aplicar w a cualquiera de ellos sigue siendo alcanzable. En el cociente por equivalencia de futuros, δ̂ₘᵢₙ([q],w)=[δ̂(q,w)]. El segundo miembro es la misma clase para todo q, porque δ̂(q,w) ya era el mismo estado antes de minimizar.

Ejemplo: sobre {a,b}, inicial s y finales {p,q}, sea a:(s,p,q)↦(p,p,p) y b:(s,p,q)↦(s,q,q). Los tres estados son alcanzables (λ,a,ab). Desde p y q toda continuación acepta, por lo que se fusionan en P; desde s no se acepta λ, por lo que s queda separado. En el mínimo, a lleva ambos estados a P, y b deja fijo cada estado. Ambos autómatas se sincronizan con a.

## 2. Semidecidir que una palabra tiene más de una factorización

Recibir w. Si es no vacía, enumerar las elecciones de cortes internos, aplicar el decisor de A a cada bloque y contar las elecciones en las que todos pertenecen a A. Regresar 1 apenas se detecten dos elecciones válidas; si luego de examinarlas todas no aparecieron dos, entrar en un ciclo infinito. Para λ, entrar directamente en el ciclo infinito: como λ∉A, su única factorización es la vacía, con cero factores. No se cuentan dos veces cortes idénticos. El procedimiento es parcial computable y su dominio consiste en los testigos de ambigüedad. Si no hay testigos, se indefinirá para toda entrada. Interpretar literalmente n>0 para todas las palabras de A* haría fallar incluso el ejemplo de código del enunciado, pues λ∈A* para todo A; por eso se explicita la convención n=0 para λ.
