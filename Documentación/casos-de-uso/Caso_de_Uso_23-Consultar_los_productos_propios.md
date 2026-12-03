**Caso de uso:** Consultar los productos propios

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita los productos de su tienda (`GET /productos/mios`).
2. El sistema responde con código 200 y todos los productos de la tienda, activos e inactivos, ordenados por nombre.

_Escenario de éxito_

El emprendedor obtiene el catálogo completo de su tienda.
