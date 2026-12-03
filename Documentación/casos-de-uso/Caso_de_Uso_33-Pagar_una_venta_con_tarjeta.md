**Caso de uso:** Pagar una venta con tarjeta

_Actor_: Usuario (actor primario)  
_Actor secundario_: Mercado Pago

_Precondiciones_:

- El usuario inició sesión.
- El usuario creó una venta que se encuentra en estado `ABIERTA` (CU-32).

_Camino básico_

1. El usuario solicita la clave pública de Mercado Pago de la tienda (`GET /tiendas/:idTienda/mp-public-key`).
2. El sistema responde con código 200 y la clave pública.
3. El usuario ingresa los datos de su tarjeta en Mercado Pago, que le devuelve un token que la representa.
4. El usuario envía la venta, el token de la tarjeta, el medio de pago, la cantidad de cuotas y su email (`POST /pagos/procesar-pago` con método `TARJETA`).
5. El sistema verifica que la venta pertenezca al usuario y esté `ABIERTA`, y que la tienda tenga vinculada su cuenta de Mercado Pago.
6. El sistema calcula la comisión y solicita a Mercado Pago la creación de la orden de pago por el precio final de la venta, con las credenciales del emprendedor.
7. Mercado Pago procesa el cobro y devuelve el estado de la orden.
8. El sistema responde con código 201, el estado del pago y su identificador.

_Caminos alternativos_

- 2.a La tienda no tiene Mercado Pago vinculado.
    - 2.a.1 El sistema responde con código 404.
- 5.a La venta no existe o pertenece a otro usuario.
    - 5.a.1 El sistema responde con código 404.
- 5.b La venta ya no está `ABIERTA` o la tienda no vinculó su cuenta de Mercado Pago.
    - 5.b.1 El sistema responde con código 409 e indica el motivo.
- 6.a A las credenciales del emprendedor les quedan menos de 24 horas de vigencia.
    - 6.a.1 El sistema solicita a Mercado Pago su renovación y registra las nuevas credenciales.
    - 6.a.2 Continúa en el paso 6.
- 7.a Mercado Pago rechaza los datos del pago.
    - 7.a.1 El sistema responde con código 400 e indica que los datos del pago no son válidos.
    - 7.a.2 Vuelve al paso 3.
- 7.b Mercado Pago rechaza la tarjeta.
    - 7.b.1 El sistema responde con código 201 e informa el estado de rechazo y su detalle.
    - 7.b.2 Vuelve al paso 3.

_Escenario de éxito_

El cobro es aceptado por Mercado Pago. La venta se cierra cuando el sistema recibe la notificación del pago (CU-35).

_Escenario alternativo_

La tarjeta es rechazada y el usuario reintenta con otra.

_Escenario de fracaso_

La tienda no puede cobrar con tarjeta o el usuario abandona el pago; la venta permanece `ABIERTA`.
