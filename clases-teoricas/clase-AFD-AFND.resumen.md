# Autómatas finitos y gramáticas regulares — resumen

[PDF original](clase-AFD-AFND.pdf) · [Transcripción](clase-AFD-AFND.transcripcion.md)

El invariante de la determinización es el conjunto de estados accesibles después de consumir el mismo prefijo.

## Por página

| Páginas | Contenido |
| --- | --- |
| [3–7](clase-AFD-AFND.transcripcion.md#página-3) | AFD, AFND y sus transiciones extendidas |
| [8–12](clase-AFD-AFND.transcripcion.md#página-8) | Determinización y demostración por inducción |
| [13–21](clase-AFD-AFND.transcripcion.md#página-13) | Equivalencia con gramáticas regulares y ejercicios |

## Ideas y criterios de resolución

- La δ extendida procesa palabras completas en el AFD y conjuntos de estados en el AFND.
- Determinizar preserva el lenguaje porque la transición por símbolo une los destinos de todos los estados alcanzados.
- Una gramática regular se convierte en máquina mediante estados para no terminales, aristas para producciones y finales para terminaciones.
