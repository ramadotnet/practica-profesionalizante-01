**Caso de uso:** Procesar la notificación de un pago

_Actor_: Mercado Pago (actor primario)  
_Actores secundarios_: Resend, Servicio de Feed

_Precondición_: Se creó una orden de pago para una venta (CU-33 o CU-34).

_Camino básico_

1. Mercado Pago envía la notificación del cambio de estado de una orden, con su firma (`POST /pagos/webhook`).
2. El sistema valida la firma con el secreto de la aplicación que originó la notificación (tarjeta o QR).
3. El sistema identifica al emprendedor al que corresponde la cuenta de Mercado Pago informada.
4. El sistema solicita a Mercado Pago el detalle de la orden con las credenciales del emprendedor.
5. El sistema registra el pago con su identificador de transacción, estado, medio de pago y monto.
6. El sistema cierra la venta: la pasa a `CERRADA`, le asocia el pago, descuenta del stock la cantidad vendida de cada producto físico e incrementa el uso del cupón aplicado.
7. El sistema informa una interacción de compra por cada producto al Servicio de Feed.
8. El sistema solicita a Resend el envío al comprador de la confirmación de la compra, con el detalle, los enlaces de descarga y las claves de licencia.
9. El sistema responde con código 200.

_Caminos alternativos_

- 2.a La firma no es válida.
    - 2.a.1 El sistema no procesa la notificación y responde con código 401.
- 3.a La notificación no corresponde a una orden o ningún emprendedor tiene vinculada esa cuenta.
    - 3.a.1 El sistema no procesa la notificación.
    - 3.a.2 Continúa en el paso 9.
- 5.a Ya existe un pago registrado con ese identificador de transacción.
    - 5.a.1 El sistema actualiza el pago existente.
    - 5.a.2 Continúa en el paso 6.
- 6.a La orden no está aprobada.
    - 6.a.1 El sistema no cierra la venta.
    - 6.a.2 Continúa en el paso 9.
- 6.b La venta ya estaba cerrada.
    - 6.b.1 El sistema no repite el cierre.
    - 6.b.2 Continúa en el paso 9.
- 8.a El envío del correo falla.
    - 8.a.1 El sistema reintenta el envío hasta tres veces.
- 9.a Ocurre un error interno al procesar la notificación.
    - 9.a.1 El sistema registra el error y responde con código 200.

_Escenario de éxito_

El pago queda registrado, la venta queda `CERRADA`, el stock actualizado y el comprador recibe la confirmación.

_Escenario alternativo_

El pago queda registrado con un estado no aprobado y la venta permanece `ABIERTA`.

_Escenario de fracaso_

La notificación no es auténtica y se descarta.
