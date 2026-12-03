**Caso de uso:** Consultar la tienda propia

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita los datos de su tienda (`GET /tiendas`).
2. El sistema responde con código 200, los datos de la tienda y la indicación de si tiene Mercado Pago vinculado.

_Caminos alternativos_

- 2.a La tienda no existe.
    - 2.a.1 El sistema responde con código 404.

_Escenario de éxito_

El emprendedor obtiene los datos de su tienda y conoce si puede cobrar con Mercado Pago.
