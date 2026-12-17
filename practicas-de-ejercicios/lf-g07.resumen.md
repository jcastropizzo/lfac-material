# Funciones primitivas recursivas — resumen

[PDF original](lf-g07.pdf) · [Transcripción](lf-g07.transcripcion.md) · [Desarrollo de estudio](lf-g07_resuelto.md)

Explicitá el caso base y el paso. Para búsqueda acotada, justificá una cota primitiva recursiva y elegí valores convencionales para ausencia de testigo.

## Por página

| Páginas | Ejercicios | Contenido |
| --- | --- | --- |
| [1](lf-g07.transcripcion.md#página-1) | 1–6 | Iniciales, recursión primitiva, aritmética, lógica y definición por casos |
| [2](lf-g07.transcripcion.md#página-2) | 7–10 | Paridad, búsqueda acotada, números primos y pares |
| [3](lf-g07.transcripcion.md#página-3) | 11–13 | Fibonacci, secuencias y palabras codificadas |
| [4](lf-g07.transcripcion.md#página-4) | 14–15 | Simulación de AFD y búsqueda acotada de derivaciones |

## Ideas y criterios de resolución

- Para justificar una función PR no basta que exista una implementación con while. Hay que exhibir composición, recursión primitiva o un esquema acotado ya justificado.
- Mínimo, máximo y cuantificación sobre un intervalo salen de productos o sumas finitas. Comprobá qué se devuelve cuando no hay testigo.
- Las codificaciones de listas por exponentes confunden ceros finales. La codificación recursiva por pares conserva la longitud exacta.
