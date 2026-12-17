# Expresiones regulares y conversiones — clase práctica — resumen

[PDF original](Clase_ERs%20%286%29%20%281%29.pdf) · [Transcripción](Clase_ERs%20%286%29%20%281%29.transcripcion.md)

En el ejercicio integrador se pasa de ER a AFD, se complementa, y se vuelve a ER. En cada paso se conserva o transforma el lenguaje de forma explícita.

## Por página

| Páginas | Contenido |
| --- | --- |
| [4–14](Clase_ERs%20%286%29%20%281%29.transcripcion.md#página-4) | Sintaxis, semántica, precedencia y extensiones |
| [16–28](Clase_ERs%20%286%29%20%281%29.transcripcion.md#página-16) | AF a ER mediante lenguajes por estado y lema de Arden |
| [30–40](Clase_ERs%20%286%29%20%281%29.transcripcion.md#página-30) | ER a AFD por derivadas |
| [42–55](Clase_ERs%20%286%29%20%281%29.transcripcion.md#página-42) | Ejemplo integrador de complemento y ejemplo adicional |

## Ideas y criterios de resolución

- La precedencia usual aplica cierres a la subexpresión anterior, después concatenación y después unión.
- Las ecuaciones por estado leen hacia los finales. La expresión del inicial es el resultado buscado.
- La derivada de un lenguaje por a describe los sufijos w tales que aw pertenecía al original. Derivar sucesivamente materializa la función de transición.
