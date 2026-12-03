**Caso de uso:** Consultar países y categorías

_Actor_: Visitante (actor primario)

_Precondición_: Ninguna.

_Camino básico_

1. El visitante solicita el listado de países (`GET /ubicaciones/paises`).
2. El sistema responde con código 200 y los países con su código y prefijo telefónico.
3. El visitante solicita el listado de categorías (`GET /categorias`).
4. El sistema responde con código 200 y las categorías de productos ordenadas por nombre.

_Escenario de éxito_

El visitante obtiene los datos necesarios para completar el registro y explorar productos.
