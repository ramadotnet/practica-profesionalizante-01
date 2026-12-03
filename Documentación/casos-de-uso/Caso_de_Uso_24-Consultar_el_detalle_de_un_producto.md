**Caso de uso:** Consultar el detalle de un producto

_Actor_: Visitante (actor primario)

_Precondición_: Ninguna.

_Camino básico_

1. El visitante solicita un producto por su identificador (`GET /productos/:idProducto`).
2. El sistema verifica que el producto y su tienda estén activos.
3. El sistema responde con código 200 y los datos del producto: tienda, categoría, tipo, nombre, imagen, descripción, precio y, según el tipo, stock o uso de licencia.

_Caminos alternativos_

- 2.a El producto no existe, está dado de baja o su tienda está dada de baja.
    - 2.a.1 El sistema responde con código 404.

_Escenario de éxito_

El visitante obtiene el detalle del producto.

_Escenario de fracaso_

El producto buscado no está disponible.
