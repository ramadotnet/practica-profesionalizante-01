**Caso de uso:** Dar de baja la tienda

_Actor_: Emprendedor (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita la baja de su tienda (`DELETE /tiendas`).
2. El sistema marca la tienda como inactiva.
3. El sistema informa al Servicio de Feed que los productos de la tienda dejan de estar disponibles.
4. El sistema responde con código 200 y un nuevo token de sesión con rol Usuario.

_Escenario de éxito_

La tienda queda inactiva, sus productos dejan de mostrarse y el emprendedor pasa a actuar como Usuario.
