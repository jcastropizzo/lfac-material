# Autómatas finitos con transiciones λ — resumen

[PDF original](clase-AFNDlambda.pdf) · [Transcripción](clase-AFNDlambda.transcripcion.md)

Al quitar las transiciones instantáneas hay que preservar también la aceptación de la palabra vacía.

## Por página

| Páginas | Contenido |
| --- | --- |
| [3–6](clase-AFNDlambda.transcripcion.md#página-3) | Clausura λ y transiciones extendidas |
| [7–12](clase-AFNDlambda.transcripcion.md#página-7) | Eliminación de pasos λ, aceptación de λ y ejercicios |

## Ideas y criterios de resolución

- La clausura λ incluye el estado propio y todos los alcanzables sin leer entrada.
- Para una letra, tomar sucesores de los estados en la clausura y volver a cerrar por λ.
- La equivalencia con AFND sin λ se prueba por longitud de la entrada. El caso λ se comprueba por separado.
