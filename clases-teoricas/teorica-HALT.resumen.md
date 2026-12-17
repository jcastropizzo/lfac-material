# Computabilidad parcial y problema de la detención — resumen

[PDF original](teorica-HALT.pdf) · [Transcripción](teorica-HALT.transcripcion.md)

La universalidad permite simular un programa dado por su código. Un simulador universal parcial no convierte la terminación en un predicado computable.

## Por página

| Páginas | Contenido |
| --- | --- |
| [2–15](teorica-HALT.transcripcion.md#página-2) | Funciones parciales, PR y Ackermann |
| [16–34](teorica-HALT.transcripcion.md#página-16) | Herramientas PR para predicados y codificación |
| [35–54](teorica-HALT.transcripcion.md#página-35) | Minimización, S++, semántica y numeración |
| [55–59](teorica-HALT.transcripcion.md#página-55) | Cardinalidad, HALT y diagonalización |

## Ideas y criterios de resolución

- Ackermann separa la clase PR de funciones computables totales aun cuando toda función PR es total.
- La minimización no acotada permite buscar testigos cuyo tamaño no tiene una cota PR previa, con la posibilidad de divergencia.
- Diagonalizar usando el código del supuesto decisor lleva a un programa cuyo comportamiento contradice la predicción al aplicarlo a sí mismo.
