**Caso de uso:** Consultar una tienda y sus productos

_Actor_: Visitante (actor primario)

_Precondición_: Ninguna.

_Camino básico_

1. El visitante solicita una tienda por su identificador (`GET /tiendas/:idTienda` o `GET /productos/tienda/:idTienda`).
2. El sistema verifica que la tienda exista y esté activa.
3. El sistema responde con código 200, los datos públicos de la tienda y sus productos activos ordenados por nombre.

_Caminos alternativos_

- 2.a La tienda no existe o está dada de baja.
    - 2.a.1 El sistema responde con código 404.

_Escenario de éxito_

El visitante obtiene la tienda y su catálogo.

_Escenario de fracaso_

La tienda buscada no está disponible.
