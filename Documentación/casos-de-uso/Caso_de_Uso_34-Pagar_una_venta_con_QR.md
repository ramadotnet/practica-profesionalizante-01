**Caso de uso:** Pagar una venta con QR

_Actor_: Usuario (actor primario)  
_Actor secundario_: Mercado Pago

_Precondiciones_:

- El usuario inició sesión.
- El usuario creó una venta que se encuentra en estado `ABIERTA` (CU-32).

_Camino básico_

1. El usuario envía la venta (`POST /pagos/procesar-pago` con método `QR`).
2. El sistema verifica que la venta pertenezca al usuario y esté `ABIERTA`, y que la tienda tenga vinculado el cobro por QR con su caja.
3. El sistema calcula la comisión y solicita a Mercado Pago la creación de una orden de pago por QR en la caja del emprendedor, por el precio final de la venta.
4. Mercado Pago devuelve los datos del código QR.
5. El sistema responde con código 201, el estado de la orden y los datos del código QR.
6. El usuario paga escaneando el código con la aplicación de Mercado Pago.
7. El usuario consulta el estado de la venta (`GET /ventas/:idVenta/estado`).
8. El sistema responde con código 200 y el estado de la venta.

_Caminos alternativos_

- 2.a La venta no existe o pertenece a otro usuario.
    - 2.a.1 El sistema responde con código 404.
- 2.b La venta ya no está `ABIERTA` o la tienda no vinculó el cobro por QR.
    - 2.b.1 El sistema responde con código 409 e indica el motivo.
- 3.a A las credenciales del emprendedor les quedan menos de 24 horas de vigencia.
    - 3.a.1 El sistema solicita a Mercado Pago su renovación y registra las nuevas credenciales.
    - 3.a.2 Continúa en el paso 3.
- 8.a La venta aún está `ABIERTA`.
    - 8.a.1 Vuelve al paso 7.

_Escenario de éxito_

El usuario paga con el código QR y la venta pasa a `CERRADA` al recibirse la notificación del pago (CU-35).

_Escenario de fracaso_

La tienda no puede cobrar por QR o el usuario no completa el pago; la venta permanece `ABIERTA`.
