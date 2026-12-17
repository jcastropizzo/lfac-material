# Funciones computables — resumen

[PDF original](lf-g08.pdf) · [Transcripción](lf-g08.transcripcion.md) · [Desarrollo de estudio](lf-g08_resuelto.md)

Usá simulación entrelazada cuando se buscan testigos y alguna corrida podría divergir. Separá el cómputo del programa de su inspección como dato.

## Por página

| Páginas | Ejercicios | Contenido |
| --- | --- | --- |
| [1](lf-g08.transcripcion.md#página-1) | 1–3 | Macros, variables frescas y computabilidad de funciones PR |
| [2](lf-g08.transcripcion.md#página-2) | 4–9 | Decisores, minimización no acotada, inspección sintáctica y simulación acotada |
| [3](lf-g08.transcripcion.md#página-3) | 10 | Cotas de tiempo y recursividad primitiva |

## Ideas y criterios de resolución

- Las macros de asignación y llamada preservan los argumentos cuando corresponde y deben inicializar temporales si se invocan en un ciclo.
- La minimización no acotada encuentra el primer testigo y puede divergir. Una simulación entrelazada evita que una primera entrada divergente bloquee la búsqueda de otras.
- Una cota PR de tiempo permite simular mediante Snap y construir una función total PR si el programa termina siempre.
