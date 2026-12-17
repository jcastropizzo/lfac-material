# Autómatas de pila — resumen

[PDF original](lf-g05.pdf) · [Transcripción](lf-g05.transcripcion.md) · [Desarrollo de estudio](lf-g05_resuelto.md)

Definí qué representa la pila, dónde cambia de fase y qué se comprueba al consumir la última letra. Por pila vacía, un APD solo acepta lenguajes libres de prefijos.

## Por página

| Páginas | Ejercicios | Contenido |
| --- | --- | --- |
| [1](lf-g05.transcripcion.md#página-1) | 1–3 | Igualdades y desigualdades, palíndromos, lectura de un AP y subsecuencias |
| [2](lf-g05.transcripcion.md#página-2) | 4–6 | Contador con signo y aceptación por pila vacía |

## Ideas y criterios de resolución

- La pila guarda una secuencia para comparación en reversa o una magnitud para comparaciones numéricas. La posición del separador puede permitir una fase determinística.
- La diferencia de cardinalidades se implementa con un contador con signo, que cambia de signo solo al cruzar cero.
- Si la aceptación por pila vacía debe ser determinística, un prefijo propio aceptado impediría seguir procesando una extensión.
