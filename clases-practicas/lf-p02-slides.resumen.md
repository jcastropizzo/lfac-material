# Autómatas finitos — resumen

[PDF original](lf-p02-slides.pdf) · [Transcripción](lf-p02-slides.transcripcion.md) · [Desarrollo de estudio](lf-p02-slides_resuelto.md)

En un AFND basta una corrida aceptante. Invertir finales preserva complemento solo después de determinizar y completar.

## Por página

| Páginas | Contenido |
| --- | --- |
| [3–14](lf-p02-slides.transcripcion.md#página-3) | Seguimientos, definición formal, configuraciones y estado trampa |
| [15–25](lf-p02-slides.transcripcion.md#página-15) | No determinismo y transiciones λ con ejemplos |
| [26–35](lf-p02-slides.transcripcion.md#página-26) | Construcciones para unión, complemento y reversa |

## Ideas y criterios de resolución

- El AFD tiene una corrida única por entrada. Un AFND puede tener varias y una rama válida que consuma todo es suficiente.
- Un estado trampa explícito completa un diagrama parcial y evita errores al dar vuelta el conjunto de finales.
- La reversa cambia el sentido de las aristas y los papeles de iniciales y finales, con una transición λ cuando hace falta un único inicial.
