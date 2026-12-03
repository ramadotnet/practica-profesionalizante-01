**Caso de uso:** Consultar las tiendas seguidas

_Actor_: Usuario (actor primario)

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario solicita las tiendas que sigue (`GET /tiendas/seguidas`).
2. El sistema responde con código 200 y las tiendas activas en las que el usuario tiene la suscripción activa, ordenadas por nombre.

_Escenario de éxito_

El usuario obtiene la lista de tiendas que sigue.
