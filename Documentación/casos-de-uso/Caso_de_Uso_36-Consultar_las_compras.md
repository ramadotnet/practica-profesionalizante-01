**Caso de uso:** Consultar las compras

_Actor_: Usuario (actor primario)

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario solicita sus compras (`GET /ventas/mis-compras`).
2. El sistema responde con código 200 y las ventas en las que el usuario es comprador, con su tienda, fecha, precio final y estado, de la más reciente a la más antigua.
3. El usuario solicita el detalle de una venta (`GET /ventas/:idVenta`).
4. El sistema verifica que el usuario sea el comprador de la venta o que la venta pertenezca a su tienda.
5. El sistema responde con código 200 y la venta con sus ítems y las licencias asociadas.

_Caminos alternativos_

- 3.a El usuario solicita solo el estado de la venta (`GET /ventas/:idVenta/estado`).
    - 3.a.1 El sistema realiza la verificación del paso 4 y responde con código 200 y el estado.
- 4.a La venta no existe o el usuario no es su comprador ni su vendedor.
    - 4.a.1 El sistema responde con código 404.

_Escenario de éxito_

El usuario obtiene sus compras y el detalle de la que le interesa.

_Escenario de fracaso_

El usuario intenta consultar una venta ajena.
