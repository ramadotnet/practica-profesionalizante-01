**Caso de uso:** Vincular Mercado Pago para cobrar por QR

_Actor_: Emprendedor (actor primario)  
_Actores secundarios_: Mercado Pago, Google Maps

_Precondiciones_:

- El emprendedor inició sesión.
- El emprendedor tiene una cuenta en Mercado Pago.

_Camino básico_

1. El emprendedor envía la dirección, la ciudad y la provincia de su local (`GET /mercadopago/conectar-qr`).
2. El sistema solicita a Google Maps la validación de la dirección.
3. El sistema responde con código 200 y la dirección de autorización de Mercado Pago, que incluye un dato firmado con la identificación del emprendedor y la dirección validada.
4. El emprendedor autoriza la vinculación en Mercado Pago.
5. Mercado Pago redirige al emprendedor hacia el sistema con un código de autorización (`GET /mercadopago/callback-qr`).
6. El sistema intercambia el código por las credenciales y las registra en el emprendedor.
7. El sistema solicita a Mercado Pago la creación de una sucursal con la dirección del local y de una caja asociada, y registra sus identificadores.
8. El sistema redirige al emprendedor a la página de retorno indicando que el cobro por QR quedó vinculado.

_Caminos alternativos_

- 2.a Google Maps no puede determinar la dirección.
    - 2.a.1 El sistema responde con código 400.
    - 2.a.2 Vuelve al paso 1.
- 4.a El emprendedor cancela la autorización.
    - 4.a.1 El sistema redirige a la página de retorno indicando que la vinculación fue cancelada.
- 6.a El dato firmado está vencido o Mercado Pago rechaza el intercambio.
    - 6.a.1 El sistema redirige a la página de retorno indicando el error.
- 7.a Mercado Pago rechaza la creación de la sucursal o de la caja.
    - 7.a.1 El sistema conserva las credenciales ya registradas y redirige a la página de retorno indicando que la vinculación falló.

_Escenario de éxito_

La tienda queda habilitada para cobrar por QR, con su sucursal y su caja creadas en Mercado Pago.

_Escenario de fracaso_

La dirección del local no puede validarse o el emprendedor no autoriza la vinculación.
