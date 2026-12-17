# Autómatas de pila determinísticos y gramáticas LR — resumen

[PDF original](teorica-APD.pdf) · [Transcripción](teorica-APD.transcripcion.md)

Complementar un APD exige tratar ciclos λ y entradas sin consumir antes de intercambiar el resultado. LR(k) exige una decisión local sobre la reducción.

## Por página

| Páginas | Contenido |
| --- | --- |
| [2–17](teorica-APD.transcripcion.md#página-2) | Determinismo, pila vacía y normalización para complementar |
| [18–26](teorica-APD.transcripcion.md#página-18) | Propiedades de clausura y decisión de DCFL |
| [27–37](teorica-APD.transcripcion.md#página-27) | LR(k), ambigüedad, lookahead y autómatas enriquecidos |

## Ideas y criterios de resolución

- Un ciclo λ puede impedir que el APD lea lo que queda. La construcción del complemento trata ese problema y el de las transiciones faltantes.
- Los DCFL se cierran por complemento y por intersección con un regular. Las páginas 20–24 dan contraejemplos de otras clausuras.
- La noción LR(k) usa k símbolos de anticipación para determinar la reducción de una derivación derecha leída hacia atrás.
