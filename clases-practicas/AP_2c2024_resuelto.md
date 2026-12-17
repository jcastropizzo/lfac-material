# Clase práctica 05 — Ejercicios de autómatas de pila

[Enunciado en PDF](AP_2c2024.pdf) · [Transcripción](AP_2c2024.transcripcion.md) · [Resumen](AP_2c2024.resumen.md)

## Ejercicio 1 (pp. 16–30)

Para ω#ωʳ, apilar cada letra hasta #, cambiar de fase y desapilar en coincidencia exacta. La fase después de # debe consumir todas las letras y llegar a la marca de fondo. # pertenece al lenguaje. Si se acepta por pila vacía, un paso λ final retira la marca de fondo una vez acabada la comparación.

## Ejercicio 2 (pp. 31–43)

Para ωωʳ, sustituir el cambio marcado por # por una elección λ en cualquier configuración de la fase de apilado. El resto debe coincidir con el contenido de pila en reversa y consumir toda la entrada. En aba ningún corte da dos mitades iguales en longitud. En abba el único corte posible, después de ab, coincide. La versión es no determinística porque en la fase inicial se puede apilar otro símbolo o empezar la comparación.

## Ejercicio 3 (pp. 45–52)

Para {aⁿbᵐ : 1≤n≤m}, no hay APD por pila vacía porque ab y abb pertenecen y el primero es prefijo del segundo. Un APD por estado final guarda una ficha por a, retira una por b y pasa a un estado final que permite más b al llegar a cero. Para un APND por pila vacía, después de agotar las fichas se pueden seguir leyendo b o quitar la marca de fondo por λ. Este último paso es la elección que impide el determinismo.

## Ejercicio 4 (pp. 53–58)

Guardar el saldo vertical menos 2 como contador con signo en la pila. ↑ suma uno, ↓ resta uno y las otras no afectan el saldo. En el estado, registrar si el último paso fue ↓. Una → con esa bandera activa rechaza. Aceptar por estado final si se consumió todo y el saldo es cero.
