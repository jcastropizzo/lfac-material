# Expresiones regulares — resumen

[PDF original](lf-g04.pdf) · [Transcripción](lf-g04.transcripcion.md) · [Desarrollo de estudio](lf-g04_resuelto.md)

Una derivada consume un símbolo al comienzo y es final si contiene λ. En Arden, comprobá que el coeficiente recursivo no contenga λ.

## Por página

| Páginas | Ejercicios | Contenido |
| --- | --- | --- |
| [1](lf-g04.transcripcion.md#página-1) | 1–4 | Construcción de ER, derivadas, conversión a AFD y ecuaciones de lenguajes |
| [2](lf-g04.transcripcion.md#página-2) | 5–10 | Identidades, contraejemplos, prefijos y complemento |

## Ideas y criterios de resolución

- Para ∂ₐ(RS), hay dos términos si R es anulable: ∂ₐ(R)S y ∂ₐ(S). Si no, solo el primero.
- En un sistema de Arden, Xᵢ es el lenguaje que lleva desde el estado i hasta algún final. La presencia de λ depende de si i es final.
- La construcción inductiva de prefijos para concatenación necesita que el segundo lenguaje tenga al menos un elemento para conservar prefijos del primero.
