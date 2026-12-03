**Caso de uso:** Consultar los cupones

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita los cupones de su tienda (`GET /cupones`).
2. El sistema responde con código 200 y los cupones con su tipo, valor, fecha de expiración, usos máximos y usos realizados.

_Escenario de éxito_

El emprendedor obtiene sus cupones y conoce cuánto se utilizó cada uno.
