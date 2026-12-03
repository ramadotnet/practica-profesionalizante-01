**Caso de uso:** Consultar las estadísticas de la tienda

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita las estadísticas de su tienda y, opcionalmente, indica el período (`GET /tiendas/:idTienda/estadisticas`).
2. El sistema verifica que la tienda solicitada sea la del emprendedor.
3. El sistema calcula, sobre las ventas cerradas del período, los ingresos totales, la cantidad de órdenes, los clientes nuevos, los ingresos por día, las ventas por día de la semana, las ventas por categoría y los productos más vendidos, y obtiene las órdenes recientes.
4. El sistema responde con código 200 y las estadísticas.

_Caminos alternativos_

- 1.a El emprendedor no indica el período.
    - 1.a.1 El sistema considera los últimos 30 días.
    - 1.a.2 Continúa en el paso 2.
- 1.b El emprendedor solicita las estadísticas en un archivo (`GET /tiendas/:idTienda/estadisticas/csv`).
    - 1.b.1 El sistema realiza los pasos 2 y 3 y responde con código 200 y un archivo CSV.
- 2.a La tienda solicitada no es la del emprendedor.
    - 2.a.1 El sistema responde con código 403.

_Escenario de éxito_

El emprendedor obtiene los indicadores de su tienda.

_Escenario de fracaso_

El emprendedor intenta consultar las estadísticas de otra tienda.
