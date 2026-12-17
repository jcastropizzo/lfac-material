# Lema de pumping para lenguajes regulares — resumen

[PDF original](lf-g03.pdf) · [Transcripción](lf-g03.transcripcion.md) · [Desarrollo de estudio](lf-g03_resuelto.md)

Elegís la palabra después de recibir la cota. La prueba debe romper todas las descomposiciones válidas. Una familia infinita de prefijos distinguibles también demuestra no regularidad.

## Por página

| Páginas | Ejercicios | Contenido |
| --- | --- | --- |
| [1](lf-g03.transcripcion.md#página-1) | 1 | Clasificación de lenguajes por construcción, clausura o no regularidad |
| [2](lf-g03.transcripcion.md#página-2) | 2 | Lenguaje que satisface la condición de bombeo y aun así no es regular |

## Ideas y criterios de resolución

- Para un AFD con p estados, una palabra aceptada de longitud al menos p repite un estado dentro de sus primeros p símbolos. La porción intermedia es lo que se bombea.
- Los incisos con límites sobre cada prefijo admiten almacenar un saldo acotado. Los límites solo sobre el resultado final pueden requerir contar sin cota.
- La situación de 2 muestra que satisfacer los cuantificadores de bombeo no alcanza para construir un AFD.
