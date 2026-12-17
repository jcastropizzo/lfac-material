# Autómatas finitos — resumen

[PDF original](lf-g02.pdf) · [Transcripción](lf-g02.transcripcion.md) · [Desarrollo de estudio](lf-g02_resuelto.md)

Justificá cada estado con una propiedad del prefijo leído. Al complementar, asegurá determinismo y completitud. Contá las ocurrencias superpuestas.

## Por página

| Páginas | Ejercicios | Contenido |
| --- | --- | --- |
| [1](lf-g02.transcripcion.md#página-1) | 1–3 | Paridad, módulo 5, detección de patrones e identificadores y números |
| [2](lf-g02.transcripcion.md#página-2) | 4–8 | Transformaciones de AF, configuraciones y diseño de memoria finita |

## Ideas y criterios de resolución

- Distinguí el estado que guarda una paridad, el que guarda el resto numérico y el que recuerda un sufijo de un patrón. Son tres invariantes de prefijo diferentes.
- Para reconocer exactamente una aparición de un patrón, conservá un sufijo que permita coincidencias superpuestas.
- En los incisos de clausura por prefijos y sufijos importan la coaccesibilidad a un final y la accesibilidad desde el inicial.
