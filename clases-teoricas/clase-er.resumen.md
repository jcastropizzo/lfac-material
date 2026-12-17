# Expresiones regulares y equivalencia con AF — resumen

[PDF original](clase-er.pdf) · [Transcripción](clase-er.transcripcion.md)

Un camino permitido en el paso k o evita el intermediario k o entra, lo recorre repetidamente y sale. La recurrencia de expresiones refleja esa descomposición.

## Por página

| Páginas | Contenido |
| --- | --- |
| [3–5](clase-er.transcripcion.md#página-3) | Sintaxis, lenguaje asociado y AFND-λ |
| [6–12](clase-er.transcripcion.md#página-6) | Construcción de Thompson y preguntas de control |
| [13–15](clase-er.transcripcion.md#página-13) | Conversión de AF a ER por caminos con estados intermedios acotados |

## Ideas y criterios de resolución

- Thompson construye fragmentos con inicio y final. Unión, concatenación y cierres se conectan mediante aristas λ.
- El camino que representa una concatenación pasa de un fragmento al siguiente en orden. En estrella, la ruta vacía y el reinicio están permitidos.
- La conversión inversa usa la recurrencia sobre el conjunto de intermediarios permitidos.
