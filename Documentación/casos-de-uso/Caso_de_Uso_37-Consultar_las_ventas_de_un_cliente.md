**Caso de uso:** Consultar las ventas de un cliente

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita las ventas de un cliente por su identificador (`GET /ventas/cliente/:idCliente`).
2. El sistema verifica que el cliente pertenezca a la tienda del emprendedor o que corresponda a la persona que consulta.
3. El sistema responde con código 200 y las ventas del cliente, de la más reciente a la más antigua.

_Caminos alternativos_

- 2.a El cliente no existe o no pertenece a la tienda del emprendedor.
    - 2.a.1 El sistema responde con código 404.

_Escenario de éxito_

El emprendedor obtiene el historial de compras del cliente en su tienda.
