**Caso de uso:** Crear una venta

_Actor_: Usuario (actor primario)

_Precondiciones_:

- El usuario inició sesión.
- El usuario armó su carrito con productos de una misma tienda.

_Camino básico_

1. El usuario envía la tienda, los ítems del carrito (producto y cantidad) y, opcionalmente, un código de cupón (`POST /ventas/crear`).
2. El sistema verifica que la tienda exista y esté activa.
3. El sistema verifica, para cada ítem, que el producto esté activo y pertenezca a la tienda, que la cantidad sea una unidad si es digital y que no supere el stock si es físico.
4. El sistema registra al usuario como cliente de la tienda, si aún no lo era.
5. El sistema crea la venta en estado `ABIERTA` y registra cada ítem con el precio vigente del producto y su subtotal.
6. El sistema calcula el precio final y lo registra en la venta.
7. El sistema responde con código 201, el identificador de la venta, el precio final y el descuento.

_Caminos alternativos_

- 2.a La tienda no existe.
    - 2.a.1 El sistema responde con código 404.
- 2.b La tienda está dada de baja.
    - 2.b.1 El sistema responde con código 409.
- 3.a Un producto no está disponible, o un producto digital tiene una cantidad distinta de uno.
    - 3.a.1 El sistema responde con código 400 e indica el motivo.
    - 3.a.2 Vuelve al paso 1.
- 3.b La cantidad de un producto físico supera su stock.
    - 3.b.1 El sistema responde con código 409 e indica que no hay stock suficiente.
    - 3.b.2 Vuelve al paso 1.
- 3.c El usuario envió un código de cupón.
    - 3.c.1 El sistema verifica que el cupón exista en la tienda, no esté vencido, tenga usos disponibles y aplique al menos a un producto de la compra.
    - 3.c.2 El sistema calcula el descuento y asocia el cupón a la venta.
    - 3.c.3 Continúa en el paso 4.
- 3.d El cupón no existe en la tienda o no aplica a ningún producto de la compra.
    - 3.d.1 El sistema responde con código 400.
    - 3.d.2 Vuelve al paso 1.
- 3.e El cupón está vencido o alcanzó su cantidad máxima de usos.
    - 3.e.1 El sistema responde con código 409.
    - 3.e.2 Vuelve al paso 1.
- 5.a Un producto digital utiliza licencia.
    - 5.a.1 El sistema genera una clave de licencia y la asocia al ítem.
    - 5.a.2 Continúa en el paso 6.
- 6.a El precio final es cero.
    - 6.a.1 El sistema cierra la venta sin requerir pago, con los efectos descriptos en los pasos 6 a 8 de CU-35.
    - 6.a.2 Continúa en el paso 7.

_Escenario de éxito_

La venta queda creada en estado `ABIERTA`, lista para ser pagada (CU-33 o CU-34).

_Escenario alternativo_

La venta queda `CERRADA` por tener precio final cero.

_Escenario de fracaso_

No hay stock suficiente, la tienda no está disponible o el cupón no puede aplicarse.
