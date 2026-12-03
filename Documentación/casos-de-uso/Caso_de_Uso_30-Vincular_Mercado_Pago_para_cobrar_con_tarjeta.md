**Caso de uso:** Vincular Mercado Pago para cobrar con tarjeta

_Actor_: Emprendedor (actor primario)  
_Actor secundario_: Mercado Pago

_Precondiciones_:

- El emprendedor inició sesión.
- El emprendedor tiene una cuenta en Mercado Pago.

_Camino básico_

1. El emprendedor solicita vincular su cuenta (`GET /mercadopago/conectar`).
2. El sistema responde con código 200 y la dirección de autorización de Mercado Pago, que incluye un dato firmado que identifica al emprendedor.
3. El emprendedor autoriza la vinculación en Mercado Pago.
4. Mercado Pago redirige al emprendedor hacia el sistema con un código de autorización (`GET /mercadopago/callback`).
5. El sistema verifica el dato firmado, intercambia el código con Mercado Pago por las credenciales y las registra en el emprendedor.
6. El sistema redirige al emprendedor a la página de retorno.

_Caminos alternativos_

- 3.a El emprendedor cancela la autorización.
    - 3.a.1 El sistema redirige a la página de retorno indicando que la vinculación fue cancelada.
- 5.a El dato firmado está vencido o no es válido.
    - 5.a.1 El sistema redirige a la página de retorno indicando que la solicitud venció.
    - 5.a.2 Vuelve al paso 1.
- 5.b Mercado Pago rechaza el intercambio del código.
    - 5.b.1 El sistema redirige a la página de retorno indicando que la vinculación falló.

_Escenario de éxito_

La tienda queda habilitada para cobrar con tarjeta en la cuenta de Mercado Pago del emprendedor.

_Escenario de fracaso_

El emprendedor no autoriza la vinculación y la tienda no puede cobrar con tarjeta.
