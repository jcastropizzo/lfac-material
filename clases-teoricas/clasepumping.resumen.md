# Pumping, clausura y decisión de regulares — resumen

[PDF original](clasepumping.pdf) · [Transcripción](clasepumping.transcripcion.md)

La vacuidad se reduce a alcanzabilidad de un final. La infinitud exige un ciclo que esté en un camino entre el inicio y algún final.

## Por página

| Páginas | Contenido |
| --- | --- |
| [2–13](clasepumping.transcripcion.md#página-2) | Lema, prueba por estados repetidos y finitud |
| [14–24](clasepumping.transcripcion.md#página-14) | Clausura con construcciones sobre AFD |
| [25–31](clasepumping.transcripcion.md#página-25) | Pertenencia, finitud, vacuidad, equivalencia y ejercicios |

## Ideas y criterios de resolución

- La repetición de un estado dentro del prefijo acotado permite repetir o quitar un ciclo sin cambiar el estado alcanzado antes del resto.
- Un producto de AFD controla dos corridas en paralelo. Cambiar el criterio de finales cambia la operación de lenguajes.
- Para equivalencia, buscar una palabra aceptada por exactamente un componente. Para finitud, buscar un ciclo alcanzable y útil.
