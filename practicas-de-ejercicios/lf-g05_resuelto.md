# Guía 05 resuelta — Autómatas de pila

[Enunciado en PDF](lf-g05.pdf) · [Transcripción](lf-g05.transcripcion.md) · [Resumen](lf-g05.resumen.md)

Los autómatas se describen con estados y operaciones sobre la pila. Una operación imposible rechaza. El fondo Z₀ se conserva salvo cuando se pide aceptación por pila vacía. Para aceptar por estado final, se puede guardar si la magnitud es cero distinguiendo la primera marca de las demás y actualizando el estado al sacarla.

## Ejercicio 1

- **a.** APD. Apilar una marca por a. Al empezar las b, desapilar una por b y rechazar una a posterior. Aceptar con saldo cero, incluido λ.
- **b.** Igual a (a), pero al leer una b con pila en el fondo pasar a un estado final que consume exclusivamente más b. Tener cero marcas sin excedente todavía no alcanza.
- **c.** Aceptar cuando sobra alguna marca de a o se llegó al estado de excedente de b. Con saldo cero exacto se rechaza. Se guarda la forma a*b* en el control.
- **d.** APD. Antes de # apilar el símbolo leído. Después de # exigir que cada símbolo coincida con el tope y retirarlo. Aceptar si se consumió un único separador y todas las marcas.
- **e.** APND. Adivinar por un paso λ el punto entre las mitades y comparar desapilando. Aceptar si coinciden y la pila vuelve a su fondo. El lenguaje de palíndromos pares sobre dos letras no es libre de contexto determinístico, resultado citado en la [clase práctica, p. 43](../clases-practicas/AP_2c2024.pdf#page=43).
- **f.** APND. En la transición al modo de comparación, pasar sin consumir nada o descartar un símbolo central. Tampoco es DCFL: al intersecar con el regular de longitud par se obtendría (e), que no es DCFL.
- **g.** APND. Elegir paridad y centro como en (f), pero al comparar pares permitir cualquier pareja y recordar si alguna difiere. Aceptar con pila en el fondo y al menos una discrepancia. Si fuera DCFL, por complemento también lo serían los palíndromos de (f).
- **h–j.** APD con contador con signo de |w|ₐ−|w|ᵦ. Una letra que aumenta la magnitud apila. La de signo contrario desapila. Con saldo cero, el símbolo siguiente fija el signo. Finales para saldo cero (h), positivo (i), o no nulo (j).
- **k.** Mismo esquema con saldo |w|ₐ−2|w|ᵦ. Cada b realiza dos decrementos y puede cruzar cero. Tras consumir una b, el segundo decremento se ejecuta en estados intermedios con transiciones λ forzadas y sin transición de entrada. El APD acepta con saldo cero y fuera de un estado intermedio.
- **l.** APND. Bifurcar para comparar n con m, ignorando c*, o m con k, ignorando a*. Cada rama controla el orden a*b*c* y acepta si sus dos cuentas difieren. No hay APD: el complemento relativo a a*b*c* sería {aⁿbⁿcⁿ}, que no es CFL.
- **m.** APD. Apilar una marca por a. La primera b o c elige la rama. En la rama b, desapilar una marca por cada dos b y exigir paridad par. En la rama c, desapilar dos por c mediante un estado intermedio λ forzado. Aceptar al agotar la pila con la relación exacta. También acepta λ.
- **n.** APD. Apilar con cada apertura. Desapilar con cada cierre y rechazar si no hay marca disponible. Aceptar con fondo de pila. Las dos condiciones equivalen a saldo final cero y ningún prefijo negativo.

## Ejercicio 2

Con la tabla tal como está impresa, 𝓛=( {aⁿcⁿ : n≥1} ∪ {bc} )*. Al salir de q₀ con a, la forma de pila es A Cᵏ Z₀ y cada a suma una C. Los c retiran todas las marcas. En el bloque b solo se apila una B, ya que la regla δ(q₀,b,B) es inalcanzable: q₀ solo aparece con Z₀ arriba. Al llegar al fondo se vuelve a q₀, que es final. Si esa regla se cambiara explícitamente a δ(q₁,b,B), el resultado incluiría bⁿcⁿ para n≥1.

## Ejercicio 3

APD. Antes de # apilar α. Luego, si el símbolo leído coincide con el tope, retirarlo. Ante otro símbolo, ignorarlo, y cuando se vacía la parte útil de la pila, consumir libremente los símbolos restantes. Aceptar solo después de # y con pila en el fondo. La búsqueda codiciosa es correcta porque elegir la primera coincidencia deja al menos tantas posiciones para los símbolos que faltan como cualquier otra elección.

## Ejercicio 4

APD. Guardar en el control si el último paso fue ↓ y rechazar una → inmediata. Mantener contador con signo inicial −2 y sumar 1 por ↑, restar 1 por ↓, conservar saldo en las direcciones horizontales. Aceptar por estado final con contador cero. Una cadena aceptada tiene desplazamiento vertical +2 y ninguna subcadena ↓→. La inicialización a −2 se realiza con una λ forzada en un estado nuevo.

## Ejercicio 5

**a. Verdadero.** La ejecución es única. Si después de leer w vacía la pila, no puede seguir consumiendo símbolos de una extensión propia. Si hubo que tomar λ para vaciarla, el determinismo prohíbe consumir en vez de hacerlo en esa misma configuración.

**b. Falso.** Un APND para {a,aa} puede elegir en el primer a entre vaciar o preservar la pila y vaciarla en el segundo.

**c. Falso.** Simular un AFD para a+ sin tocar el fondo. a y aa se aceptan por final.

## Ejercicio 6

- **a.** APD por pila vacía. Por cada a apilar dos fichas. Por cada b retirar una. Cuando se acaban, vaciar Z₀ con una λ forzada. Se requiere una primera a y se rechaza volver a a después de una b.
- **b.** APD análogo, una ficha por a y dos retiros por b mediante un estado intermedio. La pila solo se vacía si se completó la pareja. Se requiere al menos una b.
- **c.** APND. Una ficha por a. Cada b consume dos fichas si quedan al menos dos, una si queda una, y ninguna si ya no quedan fichas. Una vez sin fichas, adivinar con λ que se acabó la entrada y vaciar Z₀. También se puede consumir cualquier b adicional antes de esa decisión. No hay APD por pila vacía porque ab es prefijo propio de abb y ambas palabras están en el lenguaje.
