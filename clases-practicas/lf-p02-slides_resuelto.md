# Clase práctica 02 — Ejercicios de autómatas finitos

[Enunciado en PDF](lf-p02-slides.pdf) · [Transcripción](lf-p02-slides.transcripcion.md) · [Resumen](lf-p02-slides.resumen.md)

## Ejercicios 1–3

**1 (pp. 3–12).** AFD con estados P inicial y final, e I no final. 0 cambia de estado y 1 lo conserva. Por inducción sobre el prefijo, P significa que se leyó una cantidad par de ceros. Después de leer 010 se llega a P.

**2 (pp. 13–14).** Desde el inicio, el único camino que evita trampa durante las primeras dos letras es 0 y luego 1. Al completarlo se entra a un estado final absorbente. λ y 0 no alcanzan el final.

**3 (pp. 15–25).** En la versión AFD, recordar el sufijo más largo que sea prefijo de 01.

| Estado | 0 | 1 |
| --- | --- | --- |
| λ, inicial | 0 | λ |
| 0 | 0 | 01 |
| 01, final | 0 | λ |

El AFND alternativo permite consumir cualquier prefijo en un bucle y adivinar el último 0 seguido de 1. Solo la rama que consume toda la entrada y termina en final acepta.

## Ejercicios 4–6

**4 (pp. 26–27).** Unión con inicio nuevo y λ hacia cada máquina. Se conservan ambos conjuntos de finales. Alternativamente el producto AFD tiene como finales los pares donde el primer estado es P o el segundo es 01.

**5 (pp. 28–32).** Para negar que una palabra empiece con 01, en la máquina de 2 quedan finales el inicio, el estado después de 0 y la trampa. Para negar que termine en 01, en el AFD de 3 quedan finales λ y 0. Intercambiar finales directamente en el AFND de 3 haría aceptante la rama que se quedó en el bucle aun cuando exista otra rama que reconozca 01.

**6 (pp. 33–35).** La reversa de la unión se puede reconocer uniendo los dos autómatas revertidos. La cantidad par de ceros se conserva al revertir. El otro componente pasa a reconocer las palabras que empiezan con 10. Un producto como en 4 también funciona usando estas dos propiedades.
