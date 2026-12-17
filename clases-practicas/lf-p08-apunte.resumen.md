# Funciones computables y S++ — apunte — resumen

[PDF original](lf-p08-apunte.pdf) · [Transcripción](lf-p08-apunte.transcripcion.md)

Al expandir macros, elegí temporales frescos. En una simulación, fijá aridad, posiciones de las variables y convención de terminación.

## Por página

| Páginas | Contenido |
| --- | --- |
| [1–5](lf-p08-apunte.transcripcion.md#página-1) | Lenguaje S++, semántica y macros |
| [6–9](lf-p08-apunte.transcripcion.md#página-6) | Funciones computables, minimización y numeración de programas |
| [10–13](lf-p08-apunte.transcripcion.md#página-10) | Configuraciones, Step, Snap y simulación |

## Ideas y criterios de resolución

- La semántica de S++ inicializa variables de entrada según aridad, temporales y salida en cero, y devuelve Y al terminar.
- Codificar instrucciones como datos habilita un simulador universal. Step decide la terminación dentro de una cantidad de pasos y Snap describe la configuración.
- Un programa puede representar funciones distintas a distintas aridades. Las modificaciones a variables de entrada durante una macro deben respetar la semántica declarada.
