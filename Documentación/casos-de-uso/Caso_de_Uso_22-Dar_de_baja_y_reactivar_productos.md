**Caso de uso:** Dar de baja y reactivar productos

_Actor_: Emprendedor (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía la lista de productos que desea dar de baja (`DELETE /productos`).
2. El sistema verifica que todos los productos existan y pertenezcan a la tienda del emprendedor.
3. El sistema marca cada producto como inactivo e informa el cambio al Servicio de Feed.
4. El sistema responde con código 200.

_Caminos alternativos_

- 1.a El emprendedor desea reactivar los productos.
    - 1.a.1 El emprendedor envía la lista de productos que desea reactivar (`PATCH /productos`).
    - 1.a.2 El sistema realiza la verificación del paso 2, marca cada producto como activo e informa el cambio al Servicio de Feed.
    - 1.a.3 Continúa en el paso 4.
- 2.a Algún producto no existe o pertenece a otra tienda.
    - 2.a.1 El sistema no modifica ningún producto y responde con código 404.

_Escenario de éxito_

Los productos indicados dejan de mostrarse públicamente.

_Escenario alternativo_

Los productos indicados vuelven a mostrarse públicamente.
