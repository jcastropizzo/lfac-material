# Autómatas de pila y gramáticas libres de contexto — resumen

[PDF original](clase-AP-GLC.pdf) · [Transcripción](clase-AP-GLC.transcripcion.md)

La equivalencia de los modos permite construir un AP no determinista. No preserva automáticamente el determinismo.

## Por página

| Páginas | Contenido |
| --- | --- |
| [2–11](clase-AP-GLC.transcripcion.md#página-2) | Definición de AP, APD y configuraciones |
| [12–19](clase-AP-GLC.transcripcion.md#página-12) | Equivalencia entre modos de aceptación para AP y ejercicios |
| [20–32](clase-AP-GLC.transcripcion.md#página-20) | Conversión entre AP y GLC según la noción de aceptación |

## Ideas y criterios de resolución

- El AP puede elegir entre varias transiciones. Para ser APD, un paso λ posible para un estado y tope excluye una transición que consuma entrada en esa misma situación.
- De GLC a AP se simula una derivación almacenando símbolos pendientes en la pila.
- De AP a GLC se usan variables asociadas al efecto de consumir una parte de entrada y retirar una marca entre dos estados.
